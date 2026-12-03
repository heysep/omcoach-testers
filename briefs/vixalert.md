# Brief: VIX 알림 (VIX Alert, Android) — three lenses, no account

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
This brief changes the route and adds one section per lens. Find your persona in
personas.json: its `lens` field is `qa`, `uiux` or `a11y`. Do the common route, then
follow ONLY the section of your lens. Budget: about 40 actions instead of 30.

VIX 알림 watches one number, the VIX (Cboe volatility index). A server checks it
every 15 seconds and sends a push the moment it crosses a line the user set
(for example "30 or above"). There is no account and no login. The free version
has one alert; Pro is a one-time purchase (₩4,900 / $3.99, not a subscription)
that adds more alerts, the full signal-history table and a widget line. The newest
part is **step alerts**: after the first line (e.g. 30) the app shows the next two
steps (35 · 40) as locked Pro rows. Write `report.md` in Korean (titles in
`findings.json` too). Quote on-screen text exactly as it appears.

## What you can and cannot reach

- This test build talks to a **test server inside the runner** (memory database).
  VIX values are real (live, or the last close when the market is shut). **No push
  will ever arrive** — the test server has no push keys. That is expected, not a bug.
- **Never buy anything.** Payment does not work on this emulator: 「가격을 불러오는 중」
  (or a similar "loading price" / "product missing" text) on the Pro sheet is expected.
  Judge the sheet itself, then close it.
- The notification permission prompt appears when you save the first alert. Allow it
  (the qa lens denies it once on purpose, see its section).
- The "near the line" notice (「VIX 가 30 까지 2.31 남았어요」) only appears when today's
  move brought VIX within 3 points of your alert line, and 「오늘 30 이상 도달」 only on the
  day the alert fired. You will most likely **not** see either; do not report their
  absence as a bug.
- The values (30, 35, 40) depend on today's VIX: the first-run button offers the next
  multiple of 5 above the current value. Read the real numbers on screen.
- **Typing Korean:** on Android, `type.py` strips every non-ASCII letter. You only
  need digits here (alert values) — type digits only. Never type Korean.
- **Never stop early.** If a command is refused or asks for approval, do not ask
  anyone and do not stop: skip that one step, note it under limits, and go on with
  the route. Always end by writing `report.md` and `findings.json` — a run without
  them is lost.

## Common route (every lens)

1. First launch: the 「지금」 tab. Read the hero (「지금 VIX · 지수 시각 … ET (… 한국)」, the big
   value, the chip, the source line). Under 「알림」 there is a blue capsule
   「VIX NN 이상이면 알려주기」, a link 「NN · NN 단계까지 같이 걸기」 and a link 「다른 값으로」.
2. Tap 「… 단계까지 같이 걸기」. A Pro sheet opens; its title should be
   「NN 다음 단계 NN · NN 도 받으려면」. Read it, close it with 「닫기」.
3. Tap the blue capsule. The alert row 「NN 이상으로 올라가면」 appears. Under it there is a
   grey row 「NN 이상 · NN 이상 단계 알림 / Pro · 한 번 결제로 열려요」 with a lock.
4. Tap that locked row → the same Pro sheet with the step title. Close it.
5. Tap 「+」 at the top → with one free alert this opens the Pro sheet (normal title
   「알림을 여러 개 걸고 신호 이력을 전부 보려면」). Close it.
6. Tap the alert row → the edit sheet. Change the value (digits) and save. Check that
   the locked row's numbers follow the new value.
7. Toggle the alert off and on. Then swipe the row left to delete it, and use
   「실행취소」. Then delete it for good and see what the home screen shows.
8. 「이력」 tab: read it. 「신호」 tab: change 「임계」 and the ETF, tap a row, tap
   「전체 보기 · Pro」 and close the sheet.
9. Gear icon (settings): read every row, open 「이용약관」 or 「개인정보 처리방침」 and come back.
10. Relaunch the app once and check that your alert is still there.

## Lens: qa

Hunt bugs on purpose:
- Double-tap the blue capsule, the step link, the locked row and 「+」 quickly. Report
  duplicate alerts, two sheets stacked, or a sheet that will not close.
- Press the system back button while a sheet is open, and mid-edit.
- Deny the notification permission on the first alert once (if you can reset it,
  otherwise note it). What does the app show? Can you still save?
- Try out-of-range and odd values in the edit sheet: 4, 151, 30.555, 0, an empty value.
- After step 7 (all alerts deleted) check that the first-run button and the step link
  are back and the locked row is gone.
- Anything on screen that is in English on a Korean phone (or Korean on an English
  phone), developer text, raw codes or URLs.
- Any of these words anywhere: 예측 · 전망 · 추천 · 매수 · 매도 · 확실 · 보장 / predict ·
  forecast · recommend · buy · sell · guarantee. They are banned in this app; report each
  with the screen.

## Lens: uiux

The app's own rules (from its design file). Score each screen against them:
- Visual grammar is the **Apple Stocks app**: white (light) or true black (dark)
  background, no cards, no boxes, no gradients; rows separated by thin inset lines.
- Only **one big number** per screen (the VIX value on the home screen, the value in
  the edit sheet). Colour only in chips (green/red/orange/grey) and blue links/buttons.
- One obvious next action per screen.
- Step alerts must read as **paid but not pushy**: is it clear the grey locked row is a
  Pro feature, what it would do, and that the free alert still works? Does it look
  disabled/broken instead of locked? Does the step link on the first-run screen compete
  with the main blue button?
- Copy: short labels and values, no persuasion sentences. Signal history must speak in
  the past tense only ("if you had bought … it was …").
- Would a TQQQ investor who has never seen the app understand 「무장됨」, 「단계 알림」,
  「지수 시각」 without help? Quote the words that confused you.

## Lens: a11y

At 200% font and increased contrast:
- Text that is cut, overlaps, or runs off screen: the hero label, the alert row, the grey
  locked row (title, 「Pro · 한 번 결제로 열려요」, lock icon), the step link, the Pro sheet
  title and its buy button, the settings rows.
- Touch targets: list any control that is hard to hit. Measure from the screen, but say
  you measured the visible size.
- Can you reach every control by its **label** in the UI tree (not only by coordinates)?
  List each control you could only press by coordinates, and whether the locked row and
  the lock icon have a readable label.
- Does the whole common route still finish at this size?

## Report additions

- First line of `report.md`: `렌즈: <qa|uiux|a11y> · 기기: <device name>`.
- `findings.json` top level gets `"lens": "<qa|uiux|a11y>"`.
- Under limits, list what this test build cannot show (push, payment, widgets).
