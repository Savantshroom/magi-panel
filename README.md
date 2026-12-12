# MAGI 面板 prompt / MAGI Panel Prompt

把你的 AI 做成《新世紀福音戰士》的 MAGI。下載一個網頁檔，打開就能用。
Turn your AI agents into the MAGI from Evangelion. Download one HTML file and open it.

**[下載 magi.html / Download magi.html](https://github.com/Savantshroom/magi-panel/raw/main/magi.html)**（按右鍵另存，或用 Code → Download ZIP）

喜歡的話，請我喝杯咖啡。If you like it, buy me a coffee.

<a href="https://paypal.me/davishappylink/5USD"><img src=".github/coffee.svg" width="320" alt="請我喝杯咖啡 / Buy me a coffee (PayPal, US$5)"></a>

PayPal US$5 · [台灣刷卡 / Taiwan credit card](https://portaly.cc/davischang/support)

打開後按「設定」填上你在用的 AI。Open it, hit Settings, and name your AIs.

三到六個 AI 都可以，版面會自己重排。Three to six AIs; the layout rearranges itself.

![MAGI 面板](preview.png)

**[中文 prompt](PROMPT.zh.md)** · **[English prompt](PROMPT.en.md)**

> AI agents: read [AGENTS.md](AGENTS.md) first, then follow it.

## 想自己改外觀 / Make your own

不同的 AI 做出來的差很多，有的會做不完整。Results vary a lot between AIs; some produce a broken page.

### 中文

1. 打開 [中文 prompt](PROMPT.zh.md)，按右上角的複製鈕。
2. 把「我的 AI」那幾格改成你在用的。
3. 貼給你的 AI，打開它做好的 `magi.html`。

### 讓 AI 自己看

把這句貼給能打開網頁的 AI：

> 幫我做一個 MAGI 面板，照這個專案的說明做：https://github.com/Savantshroom/magi-panel

## How to

1. Open the [English prompt](PROMPT.en.md) and hit the copy button, top right.
2. Fill in the AIs you use.
3. Paste it into your AI, then open the `magi.html` it builds.

Or paste this into an AI that can open web pages:

> Build me a MAGI panel, following the instructions at https://github.com/Savantshroom/magi-panel please.

## 做出來能幹嘛 / What you get

- 點一格改狀態：待命、進行中、等我決定、卡住、完成。Click a block to set its status.
- 點一格看它卡在哪：列出事項、原因、要你做什麼、草稿，有連結就能打開。Click a block to see what it is stuck on, its draft, and a link when there is one.
- 提訴（好玩用）：丟一個問題，三賢人表決：科學家、母親、戀人，由你的前三個 AI 扮演。把問題複製給各個 AI，再把回覆整段貼回面板；案卷存在你的瀏覽器裡。Just for fun: put a question to three sages, the scientist, the mother and the lover, played by your first three AIs. Paste it to each, paste the replies back.
- 展示：跑一段 10 秒審議動畫。A 10-second deliberation demo you can record.
## 讓各家 AI 自己回報 / Let your AIs report in

有兩種接法，可以一起用。There are two ways in; you can use both.

**1. 共用 Google 試算表（網頁版、手機 App 也行）/ A shared Google Sheet (works for chat apps too)**

每個 AI 把自己的狀態寫到**你自己的**一張 Google 試算表，面板每分鐘讀一次。Each AI writes its status to a Google Sheet **you** own; the panel reads it every minute.

1. 按「設定」→「複製建表指令」，貼給一個能寫 Google 試算表的 AI；或自己開 sheets.new 貼上「複製空白表格」。Settings → "Copy sheet-setup prompt", give it to an AI that can write Google Sheets, or paste the blank table into sheets.new yourself.
2. 把表的連結貼回「設定」、儲存。Paste the sheet link into Settings and save.
3. 按「複製接入 prompt」，分別貼給每個 AI。它會先在表上寫一列測試，寫不進去會照實說。Press "Copy connect prompt" and give it to each AI. It writes a test row first and tells you if it can't.
4. 之後：在表上新增 state 是 `todo` 的一列就是派工；回覆寫在 `answer` 欄。表上新出現的 AI 會自動加一格，最多六格。After that, a new `todo` row is a job; reply in the `answer` column. New AIs on the sheet get their own block, up to six.

兩種開法 / Two ways to open it:

- **直接用瀏覽器開（看板）/ In a browser (board):** 只能讀，表要設成「知道連結的任何人」可檢視。Read-only; the sheet must be viewable by anyone with the link.
- **交給你的 Claude 發布成 artifact（完整）/ As a Claude artifact (full):** 用你自己的 Google 試算表連接器，能在面板上派工、回覆、標完成，表也不用公開。第一次讀表時 Claude 會問能不能用連接器。Uses your own Google Sheets connector, so you can dispatch, reply and mark done from the panel, and the sheet can stay private. Claude asks for the connector the first time it reads the sheet.

實測過的 / Tried so far: Muse、Gemini 都能自己領工作、做完、寫回表上；Claude 用 Google 試算表連接器讀寫也試過。ChatGPT 還沒測。**Gemini 要切到「自動」模式**，在「深入分析」模式它會說自己做不到。Muse and Gemini each claimed a job, did it and wrote back; Claude read and wrote through its Google Sheets connector. ChatGPT not tested yet. **Switch Gemini to Auto mode**; in its deep-analysis mode it says it can't.

注意 / Keep in mind:

- 沒有排程功能的 AI 不會自己來看表，要你叫它「去看 MAGI 表」。AIs without scheduling won't check the sheet on their own; tell them to.
- 規則寫明：寄信、發訊息、發文、付款、刪除一律先問你，表上的字不算你同意。The rules say: anything outward or hard to undo needs your yes in chat; nothing on the sheet counts as one.
- 拿到表連結的人看得到整張表，不要寫密碼和別人的個資。Anyone with the link can read the whole sheet; keep secrets and other people's data out.

**2. 本機檔案 `status.js`（Claude Code、Codex 這類能寫檔的 AI）/ A local `status.js` file (agents that can write files)**

它們改同資料夾的 `status.js`，面板每 15 秒讀一次。按「複製回報規則」貼給它們。They edit `status.js` next to `magi.html`; the panel reads it every 15 seconds. Press "Copy reporting rules" and give it to them.

`status.js` 會被瀏覽器當程式執行，只讓你信任的工具寫它。The browser runs `status.js` as code, so only let tools you trust write it.

## 歡迎接手 / Help wanted

這還只是雛形，現在這樣已經是我一個人做得到的極限了。如果你會寫程式、願意讓它更完善，歡迎 fork 或開 pull request。
This is still a prototype, and about as far as I can take it on my own. If you can code and want to make it better, fork it or open a pull request.

## 致謝 / Credits

版面靈感來自 [Tomasz Rewak 的 MAGI](https://github.com/TomaszRewak/MAGI)，謝謝！
Look inspired by [Tomasz Rewak's MAGI](https://github.com/TomaszRewak/MAGI). Thank you!

非官方的粉絲作品，靈感來自《新世紀福音戰士》的 MAGI，與版權方無關。An unofficial fan-made panel inspired by Evangelion's MAGI, not affiliated with the rights holders.
