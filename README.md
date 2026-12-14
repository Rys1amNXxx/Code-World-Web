# 骰境登峰 · Web / TypeScript 存档版

> 本仓库是《骰境登峰》Web（React + TypeScript + Node WebSocket）版本的独立存档，截取自 [MGO-Card-Game/Code-World](https://github.com/MGO-Card-Game/Code-World) 的基线提交 `2e7dbcb`（标签 `archive-web-ts-2026-12-14`，2026-12-14 归档）。
>
> 后续开发已全部迁至主仓库的 Godot 桌面/联机版本，本仓库仅作历史留存与本地参考，不再继续更新。

## 本地运行

安装依赖：

```powershell
npm.cmd ci
```

本地 2–4 人同屏热座只需启动前端：

```powershell
npm.cmd run dev
```

联机对战另开一个终端启动房间服务器（默认端口 `8787`）：

```powershell
npm.cmd run dev:server
```

在菜单选择「联机对战」，房主选择 2–4 人房间上限并获得 5 位房间码；至少两人入座且全员在线后，房主可以开始游戏。本机自测可打开多个浏览器标签页。

## 构建、测试与生产运行

生产构建后，`npm start` 会同时提供静态页面与 WebSocket 房间服务：

```powershell
npm.cmd run build
npm.cmd test
npm.cmd start
```

容器部署配置文件保留在根目录：`Dockerfile`、`compose.yaml`、`deploy.ps1`。

## 已实现功能

- 全员投骰决定固定行动顺序、2–4 人轮流移动和三阶段 96 格循环棋盘
- 每个地区独立限制战斗、事件、宝箱、赐福与泉水的最小/最大数量
- 三张矩形环形棋盘采用阶段分页，页签显示各阶段玩家，并支持拖动、缩放与行动者定位
- 战斗、事件、一次性宝箱、赐福、泉水、守关门与三名阶段首领
- 先攻骰、攻防骰、0 点完全防御和战败退回休整点
- 共 52 种卷轴（其中 46 种进入常规抽取池，稀有度分为 N/R/SR/PR），开局每席发放 5 张 N/R 卷轴，从第 2 回合起按所在阶段补牌
- 装备分类槽位（武器 1、防具 1、鞋具 1、饰品 2）、槽满替换，以及攻击/防御/移动骰面的装备修正
- 9 种永久赐福，涵盖数值强化、骰点保底、移动、额外奖励、金币增益与 PvP 免罚
- PvE、宝箱和事件金币产出，安全营地旅商、每阶段随机商店格，以及点石成金收益倍率
- 同格相遇意向、战斗强制优先、金币/卷轴/装备双确认交易，以及战后生命回溯与惩罚
- 独立阶段条件、可点击的首领情报、山匪头目/霜牙巨兽过关，以及带龙鳞与暴怒的巨龙终战
- 带 seed 的确定性随机源与纯 TypeScript 规则引擎（`src/game`）

## 联机机制

- 服务器权威：客户端只发 `action`，服务器执行规则引擎并下发按座位裁剪后的 `RoomView`
- 卷轴为暗牌：对手手牌仅显示张数与牌背；战斗待结算选牌仅透出「已提交」
- 身份凭 `playerToken` 维持，断线后 30 秒内可回座，超时后由服务器自动推进

相关规则文档见 [docs/GameRule.md](docs/GameRule.md) 与 [docs/content-extension.md](docs/content-extension.md)。
