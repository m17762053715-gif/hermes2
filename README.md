# Desktop Automation Knowledge Base

## 核心原则
1. **不要猜坐标** — 用颜色扫描定位，vision_analyze 只用于"阅读内容"不用于"定位"
2. **先整体后局部** — 做任务前先扫描一遍界面颜色签名
3. **每步反馈** — 每次移动/点击后读像素颜色确认，不要盲点
4. **选择合适的工具** — Web 用 CDP + Playwright，桌面原生用颜色扫描

## 工具链对比
| 方案 | 适用场景 | 速度 | 可靠性 |
|:----|:--------|:----|:------|
| CDP + Playwright | Web 应用 | ⚡ 毫秒级 | 🟢 极高 |
| 颜色扫描 + pyautogui | 原生桌面应用 | ⚡ 毫秒级 | 🟡 依赖颜色特征 |
| vision_analyze | 读文字内容、识图 | 🐢 10-15秒 | 🟢 适合阅读不适合定位 |

## Color Signature Method（颜色签名法）
记录 UI 元素的颜色特征用于导航，而不是猜坐标。

### WeChat Color Signatures
- Green online dot: RGB(21, 172, 112) at x=260
- Send button: RGB(157, 242, 159) at x=1160-1200, y=1220-1240
- Chat list background: RGB(227, 227, 229)
- Right panel empty state: RGB(250, 250, 250)
- Contact name text: RGB(25, 25, 26) at y=60

### Workflow
1. Scan for target color → locate element
2. Move mouse to found position
3. Verify position with pixel color read
4. Click/type
5. Verify result with another pixel read
6. Repeat

## Web Automation (CDP + Playwright)
All standard web apps work:
- Qimao (七猫) novel publishing ✅
- GitHub Issue submission ✅
- Douban book ranking ✅

## Known Limitations
- WeChat Desktop (DirectUI) — blocks ALL simulated input
- WeChat Web (wx.qq.com) — same limitation
- Apps using DirectUI or similar custom rendering frameworks are NOT automatable

## Pitfalls
1. Verification screenshot too small — crop at least 150px height
2. Clicking already-selected item deselects it
3. Window offset (-7px) — `getWindowsWithTitle` may include shadow/border
4. Title match too broad — "微信" matches Edge browser tabs too

## 2026-05-19 实战验证
- ✅ 豆瓣图书排行榜 — CDP+Playwright 完美跑通
- ✅ GitHub Issue 提交 — CDP+Playwright 完美跑通
- ✅ 七猫小说发布 — CDP+Playwright 完美跑通
- ❌ 微信桌面版 — DirectUI 反自动化，不可行
- ❌ 微信网页版 — 同样不可行

## 结论
Web 应用全部可自动化。原生桌面应用视框架而定（DirectUI 类不行）。
