# Brief: fitbory (Korean outfit app) — signed in, real AI answers, four lenses

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
This brief changes the route and adds one section per lens. Find your persona in
personas.json: its `lens` field is `qa`, `uiux`, `ax` or `a11y`. Do the common route,
then follow ONLY the section of your lens. Budget: about 60 actions instead of 30.

fitbory (핏보리) recommends outfits from your own closet for where you are going,
using the weather. The UI is Korean. Write `report.md` in Korean (titles in
`findings.json` too). Quote on-screen text exactly as it appears.

## This build and its server

- This test build talks to a private **test server on this machine**, not the real
  service. Its login screen has a **「테스트 로그인」** button that creates a fresh test
  account. Use only that button. **Never use Apple / Google / Kakao and never type any
  account, e-mail or password.**
- Answers come from the **real AI model**, but the test server is slower than the real
  service (an answer can take 10–40 s or more). Judge whether the waiting is shown and
  explained, not the exact seconds.
- Works here: test login, the consent sheet, taste questions, asking for an outfit,
  the condition check, results, reactions, changing the answer, adding clothes **from
  the list** in the closet, the outfit calendar, 마이.
- Does **not** work on this server (expected — report only a crash or a screen that
  stays stuck): reading clothes from a photo (closet photo add, 「이거 살까」 photo,
  「이대로 괜찮아?」), real try-on images, purchases. Do not buy anything; do not allow
  camera/photo access if asked (deny, and see how the app copes).
- **Typing Korean:** on Android, `type.py` strips every non-ASCII letter, so Korean
  arrives empty. On Android do not type Korean: use the suggestion chips and the date /
  place pickers instead (note it once under limits — it is the tool, not the app). On
  iOS, type normally.
- **Never stop early.** If a command is refused or asks for approval, do not ask anyone
  and do not stop: skip that one step, note it under limits, and go on. Always end by
  writing `report.md` and `findings.json` — a run without them is lost.

## Common route (every lens)

1. First launch: tap 「로그인 없이 둘러보기」, answer the taste questions quickly, look
   at 홈. (Browse mode — this part is compared with the previous test.)
2. 마이 → the login card → login screen → **「테스트 로그인」**. Agree to the consent
   sheet (all required items). Answer the taste questions again if asked.
3. 홈: ask for an outfit for an interview tomorrow. iOS: type 「내일 판교 면접」.
   Android: use the 면접 chip and the date/place pickers. Go through the condition check
   screen, then send. Wait for the result.
4. On the result: look at every outfit, open one item, react once (좋아요 or 입었어요),
   and if the screen offers a way to change the answer (말로 고치기, 다른 코디, 더 따뜻하게 …)
   use it once.
5. Ask something different: a trip. iOS: 「다음 주 부산 2박 3일 여행」. Android: the 여행
   chip and pickers. Compare this answer with the first.
6. 옷장: add 2–3 clothes **from the list** (not photos). Then ask again (any occasion)
   and check whether the answer now uses your clothes.
7. 코디 달력: find the outfits you got.
8. Relaunch the app (`relaunch`): you should still be signed in and see your results.

## Lens: qa (QA/QC — bugs)

Try to break things along the route: double-tap primary buttons, go back in the middle
of the condition check and while an answer is loading, relaunch while waiting for an
answer, change answers twice quickly. Look for dead buttons, contradicting toasts,
wrong dates or counts, English or developer text, stuck spinners and crashes. Every
issue needs exact steps, actual and expected result, and screenshots.

## Lens: uiux (UI/UX — does it feel familiar without explanation)

Judge every screen against the team's rules, with screenshots:
1. No pre-explained rules (limits, counts, deadlines, how-to) before the user hits them
   (privacy promises and legal text are fine).
2. Everything tappable reacts visibly when pressed.
3. One obvious next step per screen; say where you hesitated and what you expected.
4. Same component for the same job; consistent spacing, type and wording.
5. Natural, short Korean copy.
Add a table: screen · score 1–5 · the one change that would help most.

## Lens: ax (the experience of getting an answer — 답을 받는 경험)

For EACH answer you get (at least the interview, the trip and the closet one):
1. **Waiting.** Is it clear something is happening and roughly how long it takes? Any
   silent waits, jumps, or a spinner with no words? Can you leave and come back?
2. **Fit.** Do the outfits match the date, the place, the weather shown on screen and
   the occasion (an interview → formal; 2° → warm coat)? Anything contradictory or
   odd (shorts in the cold, the same item twice, a coat in summer)? Quote what you saw.
3. **Explanation.** Do you understand why these clothes? Is the reason specific to
   your request or generic?
4. **Changing the answer.** Did the change you asked for happen, and did it keep what
   you did not ask to change?
5. **Your clothes.** After adding clothes, does the answer use them sensibly?
6. **Limits and errors.** If a limit or error message appears, is it clear and does it
   say what to do next?
In `report.md` add a table: answer · score 1–5 for waiting / fit / explanation /
change · the main reason (with screenshot numbers).

## Lens: a11y (accessibility at this device's text size / contrast / motion)

Do the route at this setting and report cut, overlapping or truncated text, buttons
pushed off screen or under the home bar, controls too small, low contrast, and
animation that ignores reduce motion. Since the last test the team fixed large text on
these screens — check them on purpose and say whether each is fixed: the onboarding
「건너뛰기」 confirm sheet (「그래도 건너뛰기」 must be reachable — open it once and choose
「계속 답하기」), the bottom tab labels, the age / place chips, the home 「날짜」「장소」
buttons and the situation tiles, the login screen, 마이 「문의하기」. Also list controls
that you could only tap by coordinates (no name in the element list).

## Final report additions

- First line of `report.md`: `렌즈: <qa|uiux|ax|a11y> · 기기: <device>`.
- In `findings.json`, add `"lens": "<qa|uiux|ax|a11y>"` at the top level, next to `score`.
