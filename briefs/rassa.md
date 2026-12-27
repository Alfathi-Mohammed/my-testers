# Mission: test the app as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another e-mail such as `<persona>@example.com`,
  all lower case, a longer password, scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 45 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## The app under test
A weekly training schedule used in a phone's browser: weights, and any other sport (walking, running,
boxing, tennis, or a name you type). Arabic comes first, right to left; English is in the settings.
There are two looks in the settings, الفسيفساء (Mosaic, the first one you see) and المألوف (Familiar).
It has no account: do not look for a sign-up. Everything is stored in this browser, so it starts empty
for you. "جولة" is a set, "حصة" is a weights session, "باقي" is reps in reserve.

A sport can be started, timed and finished, or marked as done without timing. Time here is real time:
one or two minutes are enough (`sleep 60` waits a minute), and the shortest length it saves is 1 minute.

Out of scope: installing the app, turning on notifications, choosing or saving files (backup and
import), and anything outside this site. Do not start those. Do not send many requests on purpose.

## What to check
1. First launch and setup until there is a schedule.
2. The persona's goal (personas.json, `goal`). It is the main part of the test. Do the first setup quickly.
3. Layout on THIS screen: cut text, buttons under the fixed bottom bar, sideways scrolling, wrong
   direction or order of text, numbers and arrows in Arabic, contrast in dark mode.
4. Data: what was entered is still there and correct after going back and after `reload`.
5. Wording: anything a user would not understand, and any control whose effect surprised you.
6. Accessibility: when `screen.py` ends with an `accessibility check` line, look at those controls
   on the screenshot before you report them. Report each kind once.

Report only what you saw on a screenshot. If you are unsure whether it is a bug or a choice of the
app, say so in the issue. An Arabic persona writes the issue titles in English, quoting the Arabic
text of the button or the sentence.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
