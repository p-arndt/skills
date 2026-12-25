---
name: demo
description: 'Record a README demo GIF for a terminal tool with VHS: build an isolated fixture harness, write the tape, record assets/demo.gif plus stills, and wire it into the README and justfile. Use for TUIs and CLIs that have no demo, or to re-record one that has drifted.'
argument-hint: '[repo path] [--stills] [--rerecord]'
disable-model-invocation: true
---

# demo

Tell one story that proves the README's opening pitch, not a feature tour. References to copy from:
`demo/hop.tape` in the hop repo (TUI) and `demo/stamp.tape` in stamp (CLI).

```
/demo [path]           that repo, default the current one
/demo --stills         also capture assets/screens/*.png at each beat
/demo --rerecord       tape exists: rebuild fixtures and re-run it
```

## Never record real data

Every host, file, row and answer on screen is invented. The tape only runs through a driver that
builds a throwaway world. If the tool can't be isolated, stop and say so.

Fake secrets must not match a provider's pattern, or GitHub push protection rejects the repo. Break
it on purpose (`sk_live_EXAMPLE_ONLY_not_a_real_key`) and say why in a comment next to the fixture.

## Steps

1. **Driver** (`scripts/demo.mjs` or `demo/setup.sh`), wired to `just demo`: builds the binary, seeds
   fake data in `$TMPDIR`, points `HOME` and config there, starts fake servers, calls `vhs`, cleans up.
2. **Tape** in `demo/<tool>.tape`. Run `vhs validate` before recording. Commands: `references/vhs.md`.
3. **Look at the result** (see Check).
4. **README:** `## 🎬 What it looks like` with a centered `<img>`, width 900.

## Driver pitfalls

- Passphrase prompts need a pty: `script -q /dev/null <cmd>` on macOS, `script -qec "<cmd>" /dev/null`
  on Linux. Choose by `uname`; probing `script` eats the piped stdin and the prompt hangs.
- `Require` is checked against vhs's own PATH, so export the binary's directory in the driver.
- Set `PS1`, or the default prompt leaks the real user and hostname.
- Turn off update checks and pagers (`PAGER=cat`, `GIT_PAGER=cat`).
- Generate keys at record time and never commit them. A fresh clone must record without manual steps.

## Tape

```
Output assets/demo.gif

Require <tool>

Set Shell "bash"
Set FontSize 15
Set Width 1500          # CLI: 1400
Set Height 800          # CLI: 640
Set Padding 26
Set Margin 18
Set MarginFill "#1a1420"
Set BorderRadius 10
Set Theme "Catppuccin Mocha"
Set TypingSpeed 55ms
Set Framerate 24
```

- Hide the setup: `Hide`, source it, `clear`, `Show`.
- Wait with `Wait+Screen /regex/`, then `Sleep` 1.2–2.5s so people can read. For streaming progress
  output use a plain `Sleep`, because the pattern races.
- `Wait+Screen` only sees the visible screen. Hide, `clear` and Show between acts, or later waits time
  out with a misleading error.
- `Type` short commands. `Copy` and `Paste` keys, hashes and URLs. This overwrites the real clipboard,
  so say so in the driver's header.
- Size the height to the tallest act plus a few lines. Columns ≈ (Width − 2·Padding − 2·Margin) / 9.7
  at FontSize 15. Count the prompt and leave 10 spare.
- VHS can't type `alt+<digit>`.
- Screenshots flush on the next frame, so `Sleep` after the last one.
- Comment why a step is there. End on `Sleep 1500ms`. Aim for 40–60 seconds in total.

## Check

Exit code 0 only means VHS didn't crash, and opening the GIF shows frame one only. Make a contact sheet
and look at it:

```
<skill dir>/scripts/contact-sheet.sh assets/demo.gif /tmp/sheet.png 3 4
ffmpeg -v error -ss <seconds> -i assets/demo.gif -frames:v 1 /tmp/frame.png -y
```

- Every act is there, nothing wraps, no large dead space, and it loops cleanly.
- No real hostname, path, token or username. Otherwise re-record.
- Under about 3 MB. If not, drop `Framerate` to 20, cut a beat or narrow the window.
- A half-drawn pasted line in one frame is normal; check the next frame.
