# FBB | FGO 自动刷本工具

[![Latest Release](https://img.shields.io/github/v/release/QiYuOr2/FBB-release?style=flat-square&label=最新版本)](https://github.com/QiYuOr2/FBB-release/releases/latest)
[![Platform](https://img.shields.io/badge/平台-Windows%2010%2F11%20(x64)-0078D6?style=flat-square)](https://github.com/QiYuOr2/FBB-release/releases)

Windows 端 Fate/Grand Order（国服）自动刷本与日常辅助工具，基于 Go 与 [mygo](https://github.com/egoist/mygo) 编写（纯 Go 无 CGO），通过本地图像识别与模拟操作实现自动周回。本仓库用于安装包分发、官网（[bb.qiyuor2.me](https://bb.qiyuor2.me/)）展示与客户端增量自动更新。

---

## 界面预览

| 默认 · 自动战斗 | Chaldea 编队库 |
| :---: | :---: |
| ![默认 · 自动战斗](docs/screenshots/tactile-light.png) | ![Chaldea 编队库](docs/screenshots/chaldea-picker.png) |
| **Samurai Remnant（深 / 浅）** | **EXTRA Record（深 / 浅）** |
| ![Samurai Remnant 深浅主题](docs/screenshots/samurai-split.png) | ![EXTRA Record 深浅主题](docs/screenshots/extra-split.png) |

<details>
<summary>展开查看设置页</summary>
<br>

![设置页](docs/screenshots/settings.png)

</details>

---

## 核心特性

- **账号抓包导入与 Chaldea 编队库**：支持通过本地只读代理一键抓包导入账号 Box（同步已拥有从者与真实灵基阶段、概念礼装、御主礼装、游戏内现有编队及第 2 部终章「支柱七树战」击破战报，绝不修改通信或保存登录凭据）；内置 [chaldea.center](http://www.chaldea.center/zh/) 国/日服编队库，支持「仅可抄作业」筛选、缺卡对比与一键建方案（支持全球直连 / 国内镜像切换）。
- **自动编队与进本前校验**：支持按方案自动上阵并在进本前核验 6 槽位从者、礼装与御主装备；遇到识别异常可弹窗选择「强制开始」。
- **动态回合编排与智能选卡**：支持 1×6 编队与 1–N 动态回合编排，涵盖多次换人、宝具/技能退场推演、覆盖全 16 位从者的 2/3 选 1 分支与宝具变色技能（含 Chaldea 自动映射）、同回合切换敌方目标、自定义卡序与宝具混排、暴击率/弱点/同从者 EX 连携识别与每回合独立出卡策略。
- **线性任务编排与零 OCR 自动选关**：支持自由组合「启动并自动过冷启动弹窗直达主界面、前往指定副本（每日任务 / 冠位戴冠战 / 常驻章节 Free 本 / 幕间物语 / 自定义小图）、自动编队、自动刷本、合成青铜果实、剧情池免费召唤、关闭游戏/模拟器、休眠/关机」多套任务流；自动刷本或任务执行期间仍可自由新建、编辑与保存其他任务流（仅对正在执行的那条任务流加锁）。
- **实用工具与容错保护**：内置独立的「从者自动升级」（支持自动灵基再临与圣杯转临）与「技能自动升级」工具；支持常规与冠位 3 槽助战筛选（含灵衣回退与任意牵绊礼装）、连续战斗 / 清自由本 / 幕间物语、自动吃苹果、满羁绊按位跳过停止、从者满时可选自动变还指定星级（`★1–★5` 多选，五重防误卖校验）经验值卡并自动续刷、同通道断连重连、看门狗卡死截图留证与系统/远程 Webhook 异常提醒。
- **四条独立 Windows 设备通道**：提供雷电高速接口、ADB（直连本地 `127.0.0.1:5037` 守护进程与帧缓冲截屏）、MuMu 高速接口与 Win32 窗口四种独立连接方式；雷电 / MuMu 通道切页时自动轻量检测模拟器运行状态，未启动时主按钮一键「启动模拟器并连接」，已启动时自动切换为「连接」。
- **桌面体验与效率统计**：提供四套纯平主题（原生净面 / Samurai Remnant / EXTRA Record / strange Fake，均支持浅色 / 深色 / 跟随系统）、置顶紧凑小窗模式、按高频排序的运行日志分类筛选与重复折叠、可折叠刷本/任务流效率统计面板、一键导出脱敏诊断包与系统托盘。

---

## 下载与更新

1. 前往 [Releases](https://github.com/QiYuOr2/FBB-release/releases/latest) 下载 `fbb-setup-<版本号>-amd64.exe`，或前往官网 [bb.qiyuor2.me](https://bb.qiyuor2.me/) 获取，双击完成安装。
2. 客户端采用日期版本号 `vYY.MMDD.R`（例如 `v26.1226.1`，破坏性更新在更新日志中说明），支持应用内轻量增量自动更新，可在 **设置 → 关于 FBB** 中检查并一键升级。

> 首次安装若触发 Windows SmartScreen 提示，点击「更多信息」→「仍要运行」即可。

---

## 致谢

- 功能与配置兼容参考：**BBchannel**（[Bilibili 主页](https://space.bilibili.com/36142005)）
- 图鉴数据与立绘资源：[Atlas Academy](https://atlasacademy.io/)、[Chaldea Center](http://www.chaldea.center/zh/)、[Mooncell](https://fgo.wiki/)
- 框架与图标：[mygo](https://github.com/egoist/mygo)、[kubai-icons](https://github.com/kubai087/kubai-icons)

## 免责声明

本软件完全免费，仅作自动化测试与编程交流学习之用，切勿用作商业用途；请在学习完成后自行删除，若有违犯，后果自负。
