Read AGENT_BRIEF.md first: its tools, rules and final report all apply.

You are testing OmCoach (오목코치), an omok (five-in-a-row, renju rules) app, in Korean. This run checks its ONLINE play:
matchmaking, a computer opponent when no person is online, nicknames, the leaderboard, and report/block.
Write report.md in Korean and quote on-screen text exactly as shown.

The online server is live. Other test phones in this run may queue at the same time, so you may get a human opponent instead of a bot. Both are expected.
There is no sign-in: the app makes an anonymous online account by itself.

## Path (every lens)
1. Home → 「온라인 대국」. If it asks you to pick a skill (실력), pick the second option.
2. Tap 「닉네임 정하기」. First type the rude word 시발 and check that a red error appears and saving is not possible.
   Then clear it and set a nickname of 4–8 letters (your persona id without dashes plus two digits, e.g. omcqa12) and save.
   Check the name at the top of the screen changed.
3. Keep 「블리츠」 selected and tap 「상대 찾기」. Read the waiting card while you wait (there should be a line about playing a bot after 20 seconds and a bar that fills). Wait up to 40 seconds.
4. When the game opens, read the opponent bar (a bot shows a face, a name, a small 「봇」 label and a level · rating line) and the score card under your own bar
   (이기면 / 비기면 / 지면 and one or two notes). Play at least 8 moves: tap a point, then confirm if a confirm button appears. Check the opponent answers each time and the clocks run.
   Then tap 「기권」, confirm, and read the result card.
5. If your opponent was a person (no 「봇」 label): tap their name. A sheet with 「이름 신고하기」 and 「차단하기」 should open. Close it without reporting or blocking.
6. Back in 「온라인 대국」, open 「순위표」. Switch the three tabs (불릿 · 블리츠 · 래피드). Read what it says about you at the bottom.
7. Last step, always: open the Settings tab (설정) → 「온라인 기록 지우기」 and confirm, so your test account is deleted. Check the message that appears.

## Lens: qa
Also try: double-tap 「상대 찾기」; go back while waiting and come back; relaunch the app during a game and see whether the game resumes; tap 「그만 찾기」 and queue again.

## Lens: uiux
Also judge: does the Korean copy read naturally; is there one clear next action on each screen; do the score card, the 「배치 중」 tag next to scores, the 「봇」 label and the leaderboard medals look clean and consistent (no clipping, no overlap).

## Lens: ax
Also judge (large text): nothing is cut off or overlapping in the opponent bar, the score card, the nickname sheet, the leaderboard rows and the bottom bar of the leaderboard;
can you find every control by its element name, or only by coordinates (list the ones you could only reach by coordinates)?

## Rules
Do not buy anything. Do not watch rewarded ads to the end. Do not change system settings. Never type personal information. Do not report or block anyone.

## Report additions
First line of report.md: `렌즈: … · 기기: …`. In findings.json add a top-level "lens".
