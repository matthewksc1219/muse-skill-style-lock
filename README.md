# 畫風鎖定 Style Lock

將 moodboard 拆成可測試嘅畫風配方，A/B 揀方向後凍結 style bible，逐鏡檢查唔漂移。

## 用途
俾 AI 助手用嘅 Skill（`SKILL.md`）：助手拆線條、上色、色板、光影等特徵寫成配方，測試後凍結，之後逐鏡套用核對。

## 適用場景
- 新動畫／繪本系列定畫風。
- 生成圖逐鏡畫風漂移要修正。
- 揀參考圖、做風格 A/B 測試。

## 點裝
1. 將 `SKILL.md`（同 `skill.yaml`）複製到你助手嘅 custom-skills 目錄下新資料夾，例如 `custom-skills/style_lock/`。
2. 重新載入助手，確認技能清單搵到。
3. 唔需要額外 API Key；涉及第三方服務會先問你。

> 唔同平台技能目錄位置可能唔同，請跟平台文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「我俾幾張參考圖你，幫我寫畫風配方同 style bible。」
- "Turn this moodboard into a frozen, testable style recipe for my series."

## 限制同安全邊界
- 參考只借風格特徵，唔複製角色、構圖或商標。
- 凍結後改配方要升版本重測。
- 公開發布逐次批准。

## 授權
MIT，見 [LICENSE](LICENSE)。本地原創版：只借鑑 Dots Studio style-lock（MIT）用途概念致謝，內容自行撰寫，唔複製原文。

---

## English

Turn a moodboard into a testable, frozen style recipe and style bible so every shot in a series holds one look.

**Install:** copy `SKILL.md` (and `skill.yaml`) into a new folder under your assistant's custom-skills directory, then reload. No extra API key required.

**Use:** "Turn this moodboard into a frozen, testable style recipe for my series."

**Limits:** references inform style traits only; do not copy characters, compositions or trademarks.

**License:** MIT. Original writing; concept source (Dots Studio style-lock, MIT) credited in `SKILL.md`, no copied text.
