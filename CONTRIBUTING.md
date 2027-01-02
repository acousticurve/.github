# Contributing

Bug reports, questions, ideas and code are welcome.

## Report a bug

Use the bug report form and attach a report from the app (**Save a report** in Settings or under **Share**). Your
FanControl version, type of microphone and motherboard also help. Look through the report first: it contains the names
of your fans, microphone and FanControl config.

Don't attach recordings of your room. They may contain speech.

If a bug could leave someone's fans slow or stopped, follow [SECURITY.md](SECURITY.md) instead.

## Ask a question

Look into the [docs](https://acousticurve.github.io/acousticurve/) first. If they don't answer it, use the question form.

## Suggest something

Use the idea form. Tell us what you were trying to do, not only what to add.

Some things are left out on purpose: everyday fan control (that is what FanControl is for), working without FanControl,
and showing exact dB(A) values with a microphone that can't measure them.

## Change the code

For anything larger than a small fix, open an issue first, so nobody spends time on something that doesn't fit.

[Developing](https://acousticurve.github.io/acousticurve/developing.html) explains how to set up the app, test it and build
it. For a pull request:

- one change at a time, with tests;
- the tests and `uv run prek run --all-files` pass;
- text in the app and the docs follows the word list under "Wording" in `docs/developing.md`;
- if you change how fans are controlled, explain what happens to the fans if the app, FanControl or Windows stops at the
  worst moment;
- no recordings or other personal information.
