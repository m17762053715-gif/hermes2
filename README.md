# Desktop Automation Knowledge Base

## Core Principle: First-Time Collaboration → Autonomous
**第一次执行的任务需要用户指路，第二次就能自主完成。**

### Why This Works
- Agent doesn't know unfamiliar web app layouts
- User knows WHERE but doesn't want to do repetitive clicks
- Agent knows HOW to navigate but doesn't know WHERE to go
- Together: User says "click X → switch Y", Agent executes and remembers

### Workflow Pattern
1. **First time**: User guides the path (which button, which tab, which switch)
2. **Remember**: Save the navigation steps to memory/skill
3. **Next time**: Agent navigates autonomously

### Validated Examples
| Task | First Time | Subsequent |
|:----|:----------:|:----------:|
| 豆瓣图书排行榜 | User guided URL | ✅ Agent knows the path |
| 番茄小说数据 | User showed "切换作品" button | ✅ Agent can navigate all 3 books |
| GitHub Issue #28426 | User logged in | ✅ Agent can submit issues |
| 七猫小说发布 | User established flow | ✅ Agent published all chapters |

---

## Tool Selection Guide
| Method | When to Use | Speed | Reliability |
|:-------|:-----------|:-----|:-----------|
| **CDP + Playwright** | Web applications | ⚡ ms | 🟢 Very High |
| **Color scan + pyautogui** | Native desktop apps | ⚡ ms | 🟡 Depends on color signatures |
| **vision_analyze** | Reading text, identifying images | 🐢 10-15s | 🟢 Good for reading, bad for positioning |

---

## Color Signature Method
Record UI element color signatures for navigation instead of guessing coordinates.

### Workflow
1. Scan for target color → locate element
2. Move mouse to found position
3. Verify position with pixel color read
4. Click/type
5. Verify result with another pixel read
6. Repeat

### WeChat Color Signatures (for reference)
- Green online dot: RGB(21, 172, 112) at x=260
- Send button: RGB(157, 242, 159) at x=1160-1200, y=1220-1240
- Chat list background: RGB(227, 227, 229)
- Right panel empty state: RGB(250, 250, 250)

---

## Known Limitations
- **WeChat Desktop** → DirectUI framework blocks ALL simulated input
- **WeChat Web** (wx.qq.com) → Same limitation
- Apps using DirectUI or custom rendering frameworks → NOT automatable

## Pitfalls Log
1. **Verification screenshot too small** → crop at least 150px height
2. **Clicking already-selected item deselects it** → toggles, not "click failed"
3. **Window offset (-7px)** → getWindowsWithTitle may include shadow/border
4. **Title match too broad** → "微信" also matches Edge tabs

## 2026-05-19 Practical Validation
| Task | Method | Result |
|:----|:-------|:------:|
| 豆瓣图书排行榜 | CDP+Playwright | ✅ Perfect |
| GitHub Issue #28426 | CDP+Playwright | ✅ Perfect |
| 番茄小说3本书数据 | CDP+Playwright | ✅ Perfect |
| 七猫3本书12章发布 | CDP+Playwright | ✅ Perfect |
| 微信回复"好的" | Color scan+pyautogui | ✅ With user confirmation |
| 微信桌面版自动化 | DirectUI reverse engineering | ❌ Impossible |

## Conclusion
- **Web apps**: ALL automatable via CDP+Playwright
- **Native desktop apps**: Depends on UI framework (DirectUI = blocker)
- **First-time collaboration**: User guides once, agent remembers forever
