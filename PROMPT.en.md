Build me a "MAGI" style control panel for my AI agents (a tribute to Neon Genesis Evangelion), as a single HTML file I can open straight in a browser.

## My AIs (only edit this part)

- Block 1 (the big one on top): 【the AI you use most】
  - Small lights inside block 1 (up to two names, like "Desktop, Cloud"; write "none" if you don't need them): 【light names】
- Block 2 (bottom left): 【your second AI】
- Block 3 (bottom right): 【your third AI】
- Any more AIs, like DeepSeek (comma separated, nine in total at most; write "none" if you have no more): 【other AIs】
- Support bar at the bottom: 【a tool that helps now and then, or "none"】

If any 【】 above is still empty, ask me which AIs I use before you start. If I have fewer than three, fill the empty block with a role (for example "Me").

## Look

Black background. Main colors only: orange #ff8d00, blue #3caee0, green #52e691, dark green #277547, red #a41413 (plus the few specified below: #170d00, #ffab33, black, white, gray).
Kanji in a bold Mincho serif ("Hiragino Mincho ProN","Yu Mincho","Noto Serif JP",serif), code text in Menlo / monospace, everything else in bold Helvetica/Arial. Interface text in English; keep the kanji words below exactly as written, they are part of the look.

The whole panel is one SVG, viewBox="0 0 680 400", width 100%, max 900px. Use these coordinates exactly (text coordinates are horizontal center and baseline; only the code text on the left is left-aligned):

1. Outer frame rect(1,1,678,398), orange stroke 2. Inner frame rect(10,10,660,328), orange stroke 1.5.
2. A title top left and top right: four dark green horizontal lines each (y=20, 26, 66, 72, stroke 3; left x 12→206, right x 474→668) with large kanji between them: 「提訴」 at (109,57) and 「決議」 at (571,57), 30px, letter spacing 8, stretched 1.3x horizontally.
3. Orange code text on the left: "CODE:263" at (24,102), 22px; then at x=44, y=119/133/147/161, 11px: FILE:MAGI_SYS, OPEN:number of unfinished blocks, WAIT_ME:number of blocks waiting for me, PRIORITY:AAA.
4. A stamp on the right: double frame rect(540,100,112,46) and rect(545,105,102,36), text centered at (596,131), 22px.
5. Connector lines, drawn under the three blocks: path "M236 210L252 164M444 210L428 164M290 290H390", orange, stroke 9.
6. Block 1: polygon "212,12 468,12 468,148 414,180 266,180 212,148", fill #170d00, orange stroke 3; label "NAME・1" at (340,45), 23px. The two small lights are rect(226,58,228,44) and rect(226,111,228,44), each with its own status. With no small lights, use one rect(226,58,228,97) for block 1's status. The big shape keeps its fill.
7. Block 2: polygon "22,178 197,178 292,244 292,328 22,328"; label "NAME・2" at (150,253), 24px; status word at (150,295), 26px.
8. Block 3: polygon "483,178 658,178 658,328 388,328 388,244"; label "NAME・3" at (530,253); status word at (530,295).
9. "MAGI" in the middle at (340,244), Times New Roman 32px, orange.
10. Support bar: rect(10,348,660,42), gray dashed frame, text "SUPPORT　NAME　STANDBY" at (340,374), 15px gray. Skip it if there is no support tool.
11. Very faint scanlines over the whole thing.

Shrink long names so they never spill out of their block.

## More than three AIs: rearrange

Pick the layout from the number of AIs, in the style of the battle map where several MAGI are linked together. The spec above is for three; below is only what changes.

**Four or five:** make it taller, viewBox="0 0 680 570": outer frame rect(1,1,678,568), inner frame rect(10,10,660,498), support bar moves to rect(10,518,660,42) with its text at y=544. The first three blocks stay. New blocks have no small lights.

- Four: block 4 sits bottom center, polygon "266,342 414,342 468,374 468,492 212,492 212,374", name (340,412), status (340,455). Two more connectors: "M236 300L262 360M444 300L418 360".
- Five: two blocks along the bottom. Block 4 polygon "22,342 292,342 322,372 322,492 22,492", text centered at x=165; block 5 polygon "388,342 658,342 658,492 358,492 358,372", text centered at x=515; names y=412, statuses y=455. Three more connectors: "M150 320V350M530 320V350M312 432H368".

**Six to nine:** group them in threes as small MAGI units (01, 02, 03). Same size as above (height 570).

- A unit is the three big blocks plus their three connectors (same coordinates as the three-AI layout), shrunk with transform="translate(x y) scale(0.45)": 01 at (14,112), 02 at (360,112), 03 at (187,328).
- Inside a unit, names are 40px and statuses 38px. Name positions: top block (340,78), left (157,250), right (523,250); status 50 below the name. In the middle of each unit, write "MAGI" and its number on two lines (y=238, 272), 30px.
- Fill every block in a unit entirely with its status color (the top one too, no #170d00 base).
- Draw empty seats as faint dashed outlines.
- Link the units with thick orange lines: "M168 270L250 345M512 270L430 345M300 205H380". Between them, an orange-framed black rect(262,288,156,26) reading "MAIN BARRIER" at (340,306), 15px.
- This layout has no code text on the left and no small lights (block 1 shows a single status). The stamp moves to the top center, rect(284,26,112,46).

## Five statuses

| Status | Block | Text |
|---|---|---|
| STANDBY | black, orange outline | orange |
| WORKING | blue, blinking blue/black on a 0.9s cycle | black on blue, blue on black |
| YOUR CALL | orange 45-degree stripes (#ff8d00 and #ffab33) | black |
| STUCK | red | white |
| DONE | green | black |

The stamp normally reflects all blocks: if any is WORKING, YOUR CALL or STUCK, it shows a blinking orange 「審議中」. If all are DONE, a green 「可決」 slams down (scales up then settles, with a white flash). Otherwise 「待機」.

## It has to work, not just look good

1. Click any block and a control area appears under the panel: five status buttons, a one-line "what it's doing now", and the last updated time.
2. Appeal (提訴): click the top left title or a button below, and type a question I need to decide. Every block starts blinking blue with 「審議中」. Each AI has an editable role (defaults in order: time and money; is it interesting; risks and holes; invent distinct ones from the fourth on) and a "Copy question" button. The copied text states the role and the question and asks for just "approve" or "reject" plus one sentence of reasoning. I paste it into that AI, come back, and press Approve or Reject. Voted blocks show 「承認」 in green or 「否決」 in red. Each block has one vote (block 1's two lights count as one). When all are in, more than half approving stamps 「可決」 (green), otherwise 「否決」 (red). An "End" button restores the statuses from before the vote.
3. A "Demo" button plays a 10-second deliberation (blocks blink blue, lock to green 「承認」 one by one, then 「可決」 stamps), then restores the real statuses. So I can record it and share it.
4. Save statuses and notes in localStorage.
5. On narrow phone screens, add a large-text list under the panel (name, status, what it's doing) that I can tap to edit.

## Hooking up my AIs later

- Put names and roles in one `AGENTS` config at the top of the file.
- Expose `MAGI.set(id, status, note)`. ids: `1` to `9` (as many as there are AIs); the small lights are `1a`, `1b`; the bar is `support`. statuses: `idle`, `busy`, `wait`, `stuck`, `done`.
- Every 15 seconds, reload `status.js` from the same folder and apply only the entries that changed (don't overwrite blocks I edited by hand). Stay silent if the file isn't there. Any agent that can write files can then update the panel. Format:

```js
window.MAGI_STATUS = {
  "1a": { state: "busy", note: "Sorting the research" },
  "2":  { state: "wait", note: "Two versions, pick one" }
};
```

## Rules

- One HTML file, no external libraries, fonts or images. It must work offline.
- No API keys in the file.
- No Evangelion images, logos or characters.
- Stop the blinking when the system asks for reduced motion.

If you can't create files, give me the full code and tell me to save it as `magi.html`.
When you're done, tell me in a few sentences how to open it, and how far my statuses can really update by themselves given what you can do. If you can't do something, just say so.

(Look inspired by Tomasz Rewak's open-source project: github.com/TomaszRewak/MAGI)
