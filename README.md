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
- 點一格看它卡在哪：列出事項、原因、要你做什麼，有連結就能打開。Click a block to see what it is stuck on, with a link when there is one.
- 提訴（好玩用）：丟一個問題，三賢人表決：科學家、母親、戀人，由你的前三個 AI 扮演。把問題複製給各個 AI，再把回覆整段貼回面板；案卷存在你的瀏覽器裡。Just for fun: put a question to three sages, the scientist, the mother and the lover, played by your first three AIs. Paste it to each, paste the replies back.
- 展示：跑一段 10 秒審議動畫。A 10-second deliberation demo you can record.
- 面板是給能在你電腦上寫檔的 AI 用的（例如 Claude Code、Codex）：它們改 `status.js`，面板自己更新。只能聊天的網頁版或手機 App 寫不了檔，放上面板意義不大，拿來玩「提訴」就好。The panel is for agents that can write files on your computer; chat-only apps cannot update it, so use those for the vote.

`status.js` 會被瀏覽器當程式執行，只讓你信任的工具寫它。The browser runs `status.js` as code, so only let tools you trust write it.

## 致謝 / Credits

版面靈感來自 [Tomasz Rewak 的 MAGI](https://github.com/TomaszRewak/MAGI)，謝謝！
Look inspired by [Tomasz Rewak's MAGI](https://github.com/TomaszRewak/MAGI). Thank you!

非官方的粉絲作品，靈感來自《新世紀福音戰士》的 MAGI，與版權方無關。An unofficial fan-made panel inspired by Evangelion's MAGI, not affiliated with the rights holders.
