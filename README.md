# 午夜天文钟楼：星轨遗书 · Midnight Astronomy Clocktower

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/jfxb666/makefun-midnight-clocktower/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/jfxb666/makefun-midnight-clocktower/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

暖调绘本风密室逃脱游戏，为 make.fun「Best Escape Room Game」轮次创作。
单文件、零外部依赖、离线可玩：直接用浏览器打开 `game/index.html` 即可。
三间房（炼金书房 / 星图大厅 / 钟楼密室）、六道环环相扣的机关。

## 玩法

午夜被反锁在天文钟楼里，天亮之前解开六道机关推开天台之门：

1. **药柜**：搜书桌得黄铜钥匙，开药柜得蒙尘紫晶与校时手记。
2. **合成星镜**：月光拭布擦亮紫晶，合成望远镜的星镜。
3. **观星密码**：望远镜里三组亮星数即三位铁盒密码（附校验和铭文），开盒得主齿轮。
4. **齿轮校时**：齿轮装回天文钟，按手记时刻校准双针，暗格交出星轨印芯。
5. **四象星门**：按《星轨四象》画作顺序触碰日月星彗，得天台钥匙。
6. **联动三环**：转一环带动下一环（五格素数刻度，任意初态必有唯一最短解），三环归零开门。

每局随机生成密码、校时目标、四象顺序与三环初态；线索、提示与校验铭文
与答案同源动态生成，无法靠背答案通关。三档难度、星语三级提示、线索记录、
最佳成绩与 S/A/B/C 结算评级。

## 操作

- 鼠标 / 触摸：点击场景物件调查，悬停显示名称；点选道具查看说明与合成。
- 键盘：`Q`/`E` 换房间，`1`–`5` 调查物件，`H` 提示，`L` 线索，`M` 静音，`Esc` 暂停。
- 阅读弹窗时计时冻结；静音也能通关，关键信息均有文字说明。

## 结构

- `game/index.html` — 游戏本体（HTML/CSS/JS 单文件，程序化 SVG 绘本场景，WebAudio 合成音效，无任何外部资源）。
- `main.ts` — Node 22 入口，用官方 kit 的 `buildDossier` 生成 `dossier.json` 供评审。
- `vendor/makefun-game.ts` — 官方 kit 文件，原样复制，未作修改。

## AI 披露

本作品由 AI 辅助创作：游戏设计、全部代码与文案由 AI agent 在构建会话中亲自编写并多轮修订，
人类负责选题、官方规则核查与提交前确认。无第三方素材：画面为程序化 SVG 绘制，音效为 WebAudio 合成。
