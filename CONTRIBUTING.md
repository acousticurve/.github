# Contributing

Bug reports, ideas and code are welcome.

## Report a bug

Use the bug report form. FanControl's version, the kind of microphone, the mainboard and AcoustiCurve's log are what
helps most. The log is `acousticurve.log`, in the `data` folder beside the program. Read it before you attach it: it
can contain folder names, and with them your Windows user name.

Do not attach recordings of your room. They may contain speech.

A fault that could leave a PC with slow fans goes through [SECURITY.md](SECURITY.md) instead.

## Suggest something

Use the form for ideas. Say what you were trying to do, not only what to add.

Some things are left out on purpose: controlling fans every day, which is FanControl's job, working without
FanControl, and showing true dB(A) with a microphone that cannot measure it.

## Change the code

For anything larger than a small fix, open an issue first, so that nobody works on something that does not fit.

`docs/developing.md` in the app's repository says how to set it up, test it and build it. For a pull request:

- one change at a time, with tests;
- the tests and `uv run prek run --all-files` pass;
- text that people read uses plain words: hum, pulse, speed, room;
- a change to how fans are controlled says what happens to the fans if the app, FanControl or Windows stops at the
  worst moment;
- no recordings, and nothing else that says who or where somebody is.
