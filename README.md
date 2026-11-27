# 内桶更换与收运设备演练

接入地桩、桶盖测距、举升机和车厢秤。 站点、班次和观测均为合成资料，设备端只在本机回环地址监听。

## 本地运行

使用 Python 3.11 和标准库。运行资料检查、启动设备接口并核对接口行为的命令如下。

```text
python device_peer.py inspect
python device_peer.py serve
python -m unittest -v
```

换一套演练时，给 inspect 或 serve 指定 --case，目录里放 station.json 和 wire.ndjson。端口默认 8076，可通过 --port 指定。

## 站点资料

满溢限值按桶类与填充比例；容量按该车辆确认的车厢载重范围看。时限按站点合同，无实桶交割的站点要继续列为待清运。tile 为服务区，route_minutes 是车辆从现址到各站的距离折算，使用演练分钟。

at 与有效窗口为演练秒。填充用桶内深度及剩余距离定义，车厢容量和称重用 kg。

## 设备接口

- GET /station 返回当前站点资料。
- POST /advance 接收含 through 的 JSON 对象，公布截至该游标的观测。开始时未公布任何观测。
- GET /events 使用 after 和 limit 按到达顺序读取已经公布的观测，返回 events 与 next。after 为已读的最后游标，默认 0。limit 默认为 100，最大 500。at 表示到达时刻，fields 内单独给设备观察时刻，可以比先前收到的观测早。
- POST /commands 接收包含 target、operation、ref 的 JSON，可带 params。202 表示设备侧收件，返回收件序号和 ref。
- GET /commands 返回本次模拟会话收到的请求，可在设备台交叉核对。事先采集的观测须由 /advance 公布。

assign_stop、cancel_stop 面向车辆，params 带 station、bin 和 due_s。inspect_dock 面向指定地桩。

## 观测字段

- `dock`  station、bin、effective_s、present，是物料交接人在地桩观测到的占位。
- `depth`  bin、boot、seq、sample_s、distance_mm、lid。
- `lift`  truck、ref、station、bin、stage、at_s；stage 为 grabbed、dumped 或 released。
- `weight`  truck、refs、net_range_kg、at_s。refs 是这次车厢增重所对应的实际举升动作范围。
- `route`  ref、station、truck、due_s、state；state 为 requested、assigned 或 arrived。
- `category`  bin、allowed_types、ref，是地桩凭据记录的当时分类范围。
- `estimate`  bin、load_range_kg、measured_s，现场交接人对尚未称重内桶的可用估量区间。
