# Brief: fitbory (Korean outfit app) — three lenses, browse mode only

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
This brief changes the route and adds one section per lens. Find your persona in
personas.json: its `lens` field is `qa`, `uiux` or `ax`. Do the common route, then
follow ONLY the section of your lens. Budget: about 40 actions instead of 30.

fitbory (핏보리) recommends outfits from your own closet for where you are going,
using the weather. The UI is Korean. Write `report.md` in Korean (titles in
`findings.json` too). Quote on-screen text exactly as it appears.

## What you can and cannot reach

- Sign-in is Apple / Google / Kakao only. **Never sign in and never type any
  account, e-mail or password.** If a sign-in sheet or browser opens, look at it,
  then cancel or go back. A login prompt is expected, not a bug: judge how it is
  presented instead.
- Use 「로그인 없이 둘러보기」 (browse without signing in). Recommendations, the
  closet, try-on and the calendar need an account: in browse mode the app should
  answer with a login nudge. Report it only if that nudge is broken, confusing or
  missing.
- Do not buy anything, do not change system settings, do not allow photo or
  camera access if asked (deny, and report how the app copes).
- **Typing Korean:** on Android, `type.py` strips every non-ASCII letter, so Korean
  arrives empty. Do not type Korean on Android: use a suggestion chip instead, and
  note it once under limits (it is the tool, not the app). On iOS, type normally.
- **Never stop early.** If a command is refused or asks for approval, do not ask
  anyone and do not stop: skip that one step, note it under limits, and go on with
  the route. Always end by writing `report.md` and `findings.json` — a run without
  them is lost.

## Common route (every lens)

1. First launch: the login screen. Read it, then tap 「로그인 없이 둘러보기」.
2. Onboarding (taste questions, about 4 steps: 기본 · 기준 · 자리 · 룩). Answer
   them as your persona; use 「건너뛰기」 once on a step to see what it does.
3. Main tabs: 홈 · 코디 달력 · 옷장 · 마이. Open each one.
4. 홈: type 「내일 면접」 in the input and send it. Then try one suggestion chip.
5. 마이: open the taste screen (내 취향) and change one answer; open the
   notification settings and the support/terms links if present (going back after).
6. Relaunch the app (`relaunch`). It should reopen in browse mode, not on the
   login screen, with your answers kept.

## Lens: qa (QA/QC — bugs)

You are a tester who tries to break things. Besides the route:
- Double-tap every primary button once; tap a button while the previous screen is
  still animating.
- Use back (Android back / iOS swipe-back or `back`) in the middle of onboarding,
  of a sheet and of the login screen. Check nothing is lost or duplicated.
- Relaunch in the middle of onboarding: does it resume, restart or break?
- Look for dead buttons (nothing happens), toasts that contradict the screen, text
  that says one thing while the screen does another, wrong counts, wrong dates,
  English or developer text leaking into the Korean UI, and crashes.
- Every issue needs exact steps, actual and expected result, and screenshots.

## Lens: uiux (UI/UX — does it feel familiar without explanation)

The team's own rules. Judge every screen against them and cite screenshots:
1. **No pre-explained rules.** The app must feel usable without reading. Flag
   sentences that explain limits, counts, deadlines or how to use a feature
   *before* the user runs into them (exception: privacy promises and legal text).
2. **Press feedback.** Everything tappable reacts visibly when pressed. Flag
   controls that give no feedback, or things that look tappable and are not.
3. **One clear next step.** Each screen has one obvious primary action. Flag
   screens where you hesitated and say what you expected.
4. **Consistency.** Same component for the same job (buttons, toasts — the app's
   own navy toast bar, chips, sheets), consistent spacing, type sizes and wording.
5. **Korean copy.** Natural, short, consistent. Flag awkward or machine-like
   phrasing, and the same thing named two ways.
In `report.md` add a table: screen · score 1–5 · the one change that would help most.

## Lens: ax (accessibility, and whether an AI agent can operate it)

1. **Accessibility at this device's text size / contrast / motion setting.** Cut,
   overlapping or truncated text; buttons pushed off screen or under the home bar;
   controls under 44 pt (iOS) / 48 dp (Android); text that does not grow with the
   system size; low contrast; animations that ignore reduce motion. Use the
   `accessibility check` line of `screen.py` and look at those controls.
2. **Can every route step be finished at this setting?** If not, that is a
   blocker: say which step and why.
3. **Agent experience.** From the element list alone (not the picture), could you
   find each control you needed by its name? List the controls you could only tap
   by coordinates (icons with no label, unnamed buttons, chips read as one block),
   with the screen. These are the same gaps a screen reader user meets.

## Final report additions

- First line of `report.md`: `렌즈: <qa|uiux|ax> · 기기: <device>`.
- In `findings.json`, add `"lens": "<qa|uiux|ax>"` at the top level, next to `score`.
