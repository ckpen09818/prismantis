# 個人分支功能清單（personal）

這份清單列出 `personal` 分支上、上游沒有的功能（目前 11 項）。合併上游（`main` → `personal`）之後，逐項確認每個功能還在、測試還過；任何一項被上游覆蓋，都要把它補回來，不能用上游版本取代。

## 衝突解決原則

合併上游時遇到衝突，以個人功能為準：

1. 不能整段或整檔採用上游版本（不能用 `--theirs`，也不能照上游覆蓋）來解決衝突。
2. 能並存就兩邊都留：上游的新功能照常納入，個人功能不動，必要時把兩邊接起來，例如標頭文字用上游的函式產生，靠左版本與頭像仍保留。
3. 兩邊必須取捨、或會改變個人功能的行為時，先把衝突清單列給使用者，由使用者決定，不自己選。
4. 上游測試與個人功能的行為不一致時，改測試的預期，不改個人功能的行為。例如 Claude 標頭顏色維持主題 accent，不採用上游預設的橘色。

合併要在獨立的 worktree 做，測過再用 `git merge --ff-only` 換到 live 資料夾：外掛是從 live 資料夾即時載入的，直接在裡面合併，開著的 session 會讀到帶衝突標記的程式碼。

合併後第一步：

```bash
scripts/check-personal.sh
claude plugin validate plugin && npm --prefix scripts test
```

`scripts/check-personal.sh` 檢查下表「辨識字串」是否還在對應檔案裡。它只能證明字串存在，行為仍要靠測試。新增功能時，同時更新這份清單和該腳本。

## 功能一覽

| # | 功能 | 主要檔案 | 辨識字串（檔案 :: 字串） | 測試 |
|---|------|----------|--------------------------|------|
| 1 | `one-dark-pro` 主題與 VS Code One Dark Pro 程式碼上色 | `plugin/hooks/presets.ts`、`plugin/hooks/render.tsx`、`plugin/hooks/theme.ts`、`plugin/.claude-plugin/plugin.json` | `plugin/hooks/presets.ts :: one-dark-pro` | `tests/render.test.tsx`、`tests/contrast.test.tsx` |
| 2 | `promptSide` 選項：提示氣泡靠左滿版；時間移到 `⬤ You` 右邊（藍色粗體）；Claude 回覆用主題 accent 色；You 標頭上方留一行 | `plugin/hooks/render.tsx`、`plugin/hooks/theme.ts`、`plugin/hooks/help.ts`、`plugin/.claude-plugin/plugin.json` | `plugin/hooks/theme.ts :: promptSide`、`plugin/.claude-plugin/plugin.json :: promptSide` | `tests/features.test.tsx` |
| 3 | setup pane：新增 `promptSide` 步驟、Back / Skip 按鈕、左側頁面清單（點哪頁切哪頁，選了存檔但留在原頁） | `plugin/hooks/help.ts`、`plugin/hooks/register.tsx` | `plugin/hooks/help.ts :: promptSide`、`plugin/hooks/register.tsx :: SETUP_PAGE` | `tests/features.test.tsx` |
| 4 | 回覆標頭：`workspace-{name}` 目錄下，`⬤ Claude` 換成 `{Name}` | `plugin/hooks/render.tsx`、`plugin/hooks/register.tsx` | `plugin/hooks/render.tsx :: agentName` | `tests/features.test.tsx` |
| 5 | 頭像：有 `avatars/avatar.png` 時畫在名字旁並拿掉 `⬤`；`userAvatar` 設定換掉你提示標頭的 `⬤` | `plugin/hooks/render.tsx`、`plugin/hooks/register.tsx`、`plugin/hooks/theme.ts`、`plugin/.claude-plugin/plugin.json` | `plugin/hooks/register.tsx :: avatars/avatar.png`、`plugin/hooks/theme.ts :: userAvatar` | 無專屬測試，合併後用 `/prismantis demo` 目視 |
| 6 | 效能 A：`UserMessage`／`AssistantMessage` 共用一次 session root 查詢（`locateOnce`，在 `prompt.submit`、`session.start`、`turn.complete`，以及 ToolUse／ToolGroup 渲染看到工具開始或結束時（`watchRuns`）作廢；0.51.0 起上游移除 `tool.call` hook，因為它會擋 Code Mode，所以不能再靠它作廢）；工具列仍每次呼叫 `locate` | `plugin/hooks/register.tsx` | `plugin/hooks/register.tsx :: locateOnce` | `tests/features.test.tsx` |
| 7 | 效能 B：渲染提示只在第 1 輪與每第 10 輪送（`HINT_EVERY`）；窄窗格寬度提示仍每輪送。上游的 `diagramHintsWhen: once`（只在狀態改變時送）並存：設成 `once` 走上游邏輯，預設 `every` 仍走 `HINT_EVERY` | `plugin/hooks/register.tsx` | `plugin/hooks/register.tsx :: HINT_EVERY` | `tests/features.test.tsx` |
| 8 | 效能 C：程式碼區塊在渲染點合併相鄰同色 token（`mergedRuns`）；`segmentRows` 不動，diff 逐字比對不受影響 | `plugin/hooks/render.tsx` | `plugin/hooks/render.tsx :: mergedRuns` | `tests/render.test.tsx` |
| 9 | 貼圖預覽：拖進輸入框的圖片在送出前顯示縮圖，可放大、可移除；支援本機 macOS 剪貼簿與拖曳剪貼簿 | `plugin/hooks/paste.tsx`、`plugin/hooks/register.tsx`、`plugin/bin/imgview.py`、`plugin/types/index.d.ts` | `plugin/hooks/paste.tsx :: IMAGE_TAG`、`plugin/bin/imgview.py` | `tests/paste.test.tsx`、`tests/clipboard.test.tsx` |
| 10 | `copyButtonStyle: hover`：點 `⧉` 標記本身就執行該區塊第一個複製動作（含整則回覆右下角的 `⧉`）；setup 的 Copy buttons 頁有 `click` 選項（等於 hover 加 `copyPopup: false`），hover 不再跳出按鈕，只剩可點的 `⧉`；標記按鈕自帶一格空白（`⧉ `、`MARK` = 3），避免終端機把比一格寬的 `⧉` 切掉一半 | `plugin/hooks/render.tsx`、`plugin/hooks/register.tsx` | `plugin/hooks/render.tsx :: rememberPress`、`plugin/hooks/render.tsx :: markPress`、`plugin/hooks/register.tsx :: rememberPress`、`plugin/hooks/theme.ts :: copyPopup` | `tests/render.test.tsx`（「copyButtonStyle hover copies a block on a press of its ⧉ marker」、「copyPopup false leaves only the pressable」） |
| 11 | 送出後的圖片縮圖：`[Image #N]` 那一列改畫圖片，右上角 `⤢` 按鈕開現有的 `prismantis-zoom` 面板（Esc 關閉）；圖片來源是送出前預覽，沒有就用 `$.prompt.media` 讀 PNG；`sentImages` 選項可關 | `plugin/hooks/paste.tsx`、`plugin/hooks/register.tsx`、`plugin/hooks/render.tsx`、`plugin/hooks/theme.ts`、`plugin/.claude-plugin/plugin.json` | `plugin/hooks/paste.tsx :: pictureRow`、`plugin/hooks/register.tsx :: keepPictures`、`plugin/hooks/render.tsx :: pictureRow`、`plugin/hooks/theme.ts :: sentImages` | `tests/paste.test.tsx`（「a sent prompt draws its pasted image as a picture」） |

不是功能但必須保持的差異：`.github/workflows/` 已刪除（`main` 與 `personal` 都沒有 CI）。

目錄結構：上游從 0.45.x 起把外掛程式碼放進 `plugin/`（`plugin/hooks`、`plugin/.claude-plugin`、`plugin/bin`、`plugin/types`），外掛根目錄是 `plugin/`。所以 live 資料夾的 marketplace（`~/projects/claude-mods/.claude-plugin/marketplace.json`）的 `source` 要指向 `./prismantis/plugin`，個人檔案（`paste.tsx`、`bin/imgview.py`）也要放在 `plugin/` 底下，`$.plugin.root/bin/imgview.py` 才找得到。

## 合併時的衝突熱點

| 檔案 | 為什麼容易衝突 |
|------|----------------|
| `plugin/hooks/render.tsx` | 功能 1、2、4、5、8、10 都在這裡；上游常改標頭、hover 複製標記、程式碼上色 |
| `plugin/hooks/register.tsx` | 功能 3、4、5、6、7、9、10；上游常動 `copy()`、setup pane、提示組裝 |
| `plugin/hooks/help.ts` | setup 步驟清單；上游新增步驟時，頁數與測試要一起改 |
| `plugin/hooks/theme.ts`、`plugin/.claude-plugin/plugin.json` | 新選項要保留（`promptSide`、`userAvatar`、`one-dark-pro`） |
| `tests/features.test.tsx`、`tests/render.test.tsx` | setup 頁數、按鈕數、hover 標記的結構斷言 |

## 各功能的合併注意事項

- **功能 10（點 `⧉`）**：複製按鈕的 `onPress` 閉包不在元素 props 上，所以靠 `copy()` 建立按鈕時用 `rememberPress` 登記、標記用 `markPress` 取回。若上游改了 `copy()` 的簽章或 `floating()` 的標記結構，要同步調整；若 `markPress` 取不到處理函式，標記會退回純文字（不會報錯），要靠上面那則測試才抓得到。
- **功能 3（setup）**：上游新增 setup 步驟時，測試裡的頁數與按鈕數必須等於 `plugin/hooks/help.ts` 的 `setupSteps`（0.58.0 為 40 頁：上游 39，加上 `promptSide`，必要步驟 7 頁、`setup more` 33 頁，「keeps to the rows it is given」測試的 `bodyRows` 改為 48；0.55.1 為 35 頁：上游 34，加上 `promptSide`，必要步驟 7 頁、`setup more` 28 頁；左側頁面清單變長，「keeps to the rows it is given」測試的 `bodyRows` 改為 43；0.51.0 為 32 頁：上游 31，加上 `promptSide`，必要步驟 7 頁、`setup more` 25 頁；0.49.2 為 26 頁：上游 25，加上 `promptSide`；上游把設定分成必要步驟與 `setup more`，`ESSENTIAL_STEPS` 因個人的 `promptSide` 頁排在 `prompts` 後面而是 7，不是上游的 6；面板裡選一個選項後留在原頁、不關面板，不像上游會跳下一頁或在必要步驟結束時關閉；相關測試用步驟名稱而不是固定編號）。測試裡的範例編號（`mount(n)`、`setupParts(…, n)`）也要跟著位移。
- **功能 2、4、5（標頭）與上游 `bubbleLabels`**：標頭文字由上游的 `youHead`、`claudeHead`、`headDot` 產生，你的靠左版本是 `youHeadLeft`，agent 名稱走 `replyHead(style)`。`bubbleLabels: off` 時整列（含時間與頭像）一起隱藏。Claude 標頭與框線顏色是 `replyBorder ?? accent`：上游預設會退回橘色 `claude`，你要保留 accent，不要採用上游那一行。
- **功能 2 與上游 `promptAlign`／`promptWidth`（0.53.0 起）**：兩邊並存。`promptSide: left` 照舊是靠左滿版、時間在 `⬤ You` 旁、標頭 `⬤  You`（兩格空白），不受另外兩個選項影響；只設上游 `promptAlign: left` 時走上游行為（靠左、跟文字一樣寬、`small` 標頭是 `● You` 一格空白，見 `youHeadLeft`）。`promptRoom` 在 `promptSide: left` 或 `promptWidth: full` 時都給滿寬。
- **功能 2 與上游 `clockPosition`／`promptTextAlign`（0.56.0 起）**：兩邊並存。`clockPosition` 預設 `inside` 時，`promptSide: left` 的時間照舊在 `⬤ You` 右邊；設成 `below` 才移到氣泡下方。`chatPrompt` 同時收 `time`、`avatar`（個人）與 `below`（上游）。
- **功能 5、11 與 `imagesOn`（0.56.0 起）**：上游把第三個參數從 `surface` 改成整個 render 輸入 `e`，因為 iTerm2 只在全螢幕畫圖；頭像與縮圖的呼叫都要傳 `e`。
- **功能 7 與「no surface is attached yet」測試（0.56.0 起）**：上游預期兩輪提示都帶說明，個人版第二輪不送，預期是 `[hinted, false]`。
- **Claude 框線顏色與 `tests/flow.test.tsx`（0.58.0 起）**：上游用 `borderColor !== 'claude'` 排除回覆外框，個人版外框是 accent，改用 `borderDimColor` 排除。
- **功能 1 與功能 8（0.53.0 起）**：上游把程式碼上色改成 `walkTokens`／`walkFlat`，並拿掉 `flatten` 與 `mergeRuns`。`one-dark-pro` 的 `style.syntax` 改從 `slotOf(token, syntax)` 接入兩個 walker；`mergeRuns` 定義留在 `mergedRuns` 上方，不能刪。
- **功能 6**：`locateOnce` 只用在 `UserMessage`／`AssistantMessage`；工具列刻意保留 `locate`，因為上游測試要求工具列路徑跟隨 worktree 移動。快取作廢掛在 `watchRuns`（ToolUse／ToolGroup 渲染），不要再加 `tool.call` hook：只要有 `tool.call` hook，Claude Code 的 Code Mode 就會拒絕所有工具呼叫。
- **功能 10 在桌面版**：上游 0.51.0 讓桌面版的 `⧉` 標記用主題 ink 上色（純 Text）；你的可點標記是 Button，Button 吃不到 `color`，所以桌面版維持 `dimColor`。`tests/render.test.tsx` 的 `inked` 斷言只對純 Text 標記要求上色。若之後要讓桌面版可點標記也上色，要先確認引擎的 Button 能不能帶顏色。
- **README**：上游 0.50.0 起 README 只剩總覽，各項選項表搬到 `docs/*.md`；個人條目現在在 `docs/appearance.md`（主題清單的 `one-dark-pro`）與 `docs/configuration.md`（`promptSide`、`sentImages`、`copyButtonStyle` 的 `click`）。
- **功能 11（送出後縮圖）**：`renderUserPrompt` 多了第 8 個參數 `pictures`，只有圖片標籤那一列會走新分支；若上游改了它的簽章或 `rows.map` 的結構，要同步調整。`zoomed` 從字串改成 `Pasted` 物件，放大面板（`renderZoom`）收到的是圖片本身。`$.prompt.media` 這條路徑無法在測試裡模擬（`attachments` 由引擎設定），改動後要實際貼一張圖確認。只畫 PNG（至多約 2 MB），其他格式與大圖退回文字標籤。
- **Claude 標頭顏色**：`tests/render.test.tsx` 的「a column of numbers never nests」排除了標頭那一個 accent 色 Text，因為標頭刻意用主題 accent。
- **快照**：`npm --prefix scripts run snapshot` 目前有 4 個差異，來自功能 8（`mergedRuns` 合併相鄰同色 token），不是新問題；合併後差異數若不是 4，才需要查。
- **新增的 token**：上游新增主題 token 時，`plugin/hooks/presets.ts` 的 `one-dark-pro` 要補齊，並通過 WCAG AA（4.5:1）。
- 凡是接收 `$` 的函式，要宣告在 `plugin/hooks/register.tsx` 最上層，不能巢狀在 `register` 裡。

## 已併入的獨立 mod

`image-inline`（原本放在 Claude Code session 開發資料夾裡的獨立 mod）的功能已併入為功能 11，舊 mod 已於 2026-11-04 刪除。
