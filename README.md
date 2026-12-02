# 离网码头岸电互借

两处泊位、模拟换电柜和船载电源只在本地记录接电见证。

## 现场资料

- inputs/site.json 是设备能力、场地图和现场登记资料，字段按所在设备的单位读。
- inputs/telemetry.json 是设备观测来件。receivedAt 是网关收件时间，device 标识发送端，type 标识消息，payload 内的 at、readingAt、observedAt、sampleAt 或区间起止是设备观测时间。时间以场景起点起算的秒表示，各资料使用同一时间轴。原样保留补报与重送。

kW 表示供给功率，制式为 Hz。柜体可达由泊位的路径节点交集及当前物理位置决定，已有插头锁定到明确对应该接电编号 v 的断开为止。同一柜在移动途中不能供电。船方接管接受和 self-active 分开，后者据 at 开始算 canSelfS。换档、搬迁和短时重叠供电的许可范围见当时设备实测和现场资料。

## 本地检查

使用 Node.js 22。读取工具会显示资料段、设备和来件数，可传入另一份包含两种 JSON 的目录。

```sh
npm ci --offline --ignore-scripts --no-audit --no-fund
node inspect-inputs.mjs
npm test
```

现有测试检查载荷读取、备用目录及坏记录提示。设备动作由本地合成数据和仿真定义。
