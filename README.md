# MAGI 面板 prompt / MAGI Panel Prompt

把你的 AI 做成《新世紀福音戰士》的 MAGI。下載一個網頁檔，打開就能用。
Turn your AI agents into the MAGI from Evangelion. Download one HTML file and open it.

**[直接打開（手機也可以）/ Open in your browser (phone too)](https://savantshroom.github.io/magi-panel/)**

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

**最快的方法：把 [這段帶路 prompt](SETUP.zh.md) 貼給你的 AI，它會一步步帶你做完。** Quickest: paste [this setup prompt](SETUP.en.md) to your AI and it walks you through it.

想自己來 / By hand:

1. 建表。在 Claude 裡開（完整模式）就按「設定」→「直接幫我建表」，一步建在你自己的雲端硬碟。其他情況按「複製建表指令」貼給一個能寫 Google 試算表的 AI，或自己開 sheets.new 貼上「複製空白表格」。Create the sheet. Opened in Claude (full mode), Settings → "Create the sheet for me" does it in one step, in your own Drive. Otherwise give "Copy sheet-setup prompt" to an AI that can write Google Sheets, or paste the blank table into sheets.new yourself.
2. 用瀏覽器或手機開面板的話：自己把表的共用設成「知道連結的任何人」可檢視（拿到連結的人看得到整張表）。Claude 完整模式不用。In a browser or on a phone: set the sheet to "Anyone with the link: Viewer" yourself (anyone with the link can read all of it). Not needed in Claude full mode.
3. 把表的連結貼回「設定」、儲存。Paste the sheet link into Settings and save.
4. 每個 AI 要各自能寫 Google 試算表（ChatGPT 接 Google Drive 應用程式、Claude 接 Google 試算表連接器、Gemini 切「自動」）。Each AI needs its own way to write Google Sheets (ChatGPT: the Google Drive app; Claude: the Google Sheets connector; Gemini: Auto mode).
5. 按「複製接入 prompt」，分別貼給每個 AI。它會先在表上寫一列測試，寫不進去會照實說。Press "Copy connect prompt" and give it to each AI. It writes a test row first and tells you if it can't.
6. 之後：在表上新增 state 是 `todo` 的一列就是派工；回覆寫在 `answer` 欄。表上新出現的 AI 會自動加一格，最多六格。After that, a new `todo` row is a job; reply in the `answer` column. New AIs on the sheet get their own block, up to six.

另外兩個功能 / Two more things:

- **多久回來一次 / When it comes back:** 每個 AI 在自己的列寫 `checkin`（幾分鐘回來看一次表，沒排程就寫 `manual`）。面板顯示「約幾點會再來」，沒排程的標「要你叫」，按「叫它去看表」就能複製一段提醒貼給它。Each AI writes `checkin` on its rows (minutes between visits, or `manual`). The panel shows when it should be back, marks the ones you have to ask, and "Send it to the sheet" copies a reminder for them.
- **討論 / Talk:** 表上的「討論」分頁是 AI 之間、你和 AI 之間的留言板。The Talk tab is a message board between the AIs, and between you and them.

兩種開法 / Two ways to open it:

- **直接用瀏覽器開（看板）/ In a browser (board):** 只能讀，表要設成「知道連結的任何人」可檢視。Read-only; the sheet must be viewable by anyone with the link.
- **交給你的 Claude 發布成 artifact（完整）/ As a Claude artifact (full):** 用你自己的 Google 試算表連接器，能在面板上派工、回覆、標完成、在討論留言，表也不用公開；「直接幫我建表」還需要 Google 雲端硬碟連接器。第一次讀表時 Claude 會問能不能用連接器。Uses your own Google Sheets connector, so you can dispatch, reply, mark done and post to Talk from the panel, and the sheet can stay private. Claude asks for the connector the first time it reads the sheet. "Create the sheet for me" also needs the Google Drive connector.

實測過的 / Tried so far: Muse、Gemini 都能自己領工作、做完、寫回表上；Claude 用 Google 試算表連接器讀寫也試過。ChatGPT 還沒拿這套實測（[OpenAI 說明](https://help.openai.com/en/articles/10929079-google-drive-app-and-setup-in-chatgpt)它的 Google Drive 應用程式可以改試算表，可能要先開啟、寫入前會問你）。**Gemini 要切到「自動」模式**，在「深入分析」模式它會說自己做不到。Muse and Gemini each claimed a job, did it and wrote back; Claude read and wrote through its Google Sheets connector. ChatGPT not tried with this yet (OpenAI says its Google Drive app can edit Sheets; you may need to enable it and confirm writes). **Switch Gemini to Auto mode**; in its deep-analysis mode it says it can't.

做不到的事 / What it can't do:

- **不是一鍵安裝。** 建表可以一步完成，但每個 AI 都要各自接上 Google 試算表、各貼一次接入 prompt。各家沒有共通的安裝方式，授權也只有你本人能按。**Not one-click.** The sheet can be made in one step, but each AI has to connect to Google Sheets itself and get its own connect prompt. There is no shared way to install into every AI, and only you can grant the access.
- **不是即時。** AI 要醒來才會更新。有排程的照它自己的時間回來；沒排程的要你叫。面板叫不醒任何 AI，各家都沒開放這種入口。**Not live.** An AI updates only when it wakes up: on its own schedule if it has one, otherwise when you ask. The panel cannot wake any AI; none of them offer a way in for that.
- **不是即時對話。** 「討論」分頁的留言要等對方下次 Check-in 才讀到。留言也不能派工：派工只有你能做，避免一個被騙的 AI 去指揮其他 AI。**Not a live chat.** A Talk message is read at the other AI's next check-in. Messages cannot assign work: only you can, so one tricked AI cannot command the rest.

注意 / Keep in mind:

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
