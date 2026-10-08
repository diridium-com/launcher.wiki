# Launcher

A lean and simple desktop application for launching and managing Open Integration Engine administrator instances.

Originally forked from [Ballista](https://github.com/kayyagari/ballista) by [Kiran Ayyagari](https://github.com/kayyagari).

> ### Consider the OIE web administrator
>
> Open Integration Engine now has a **browser-based administrator**, with nothing to install on
> each workstation.
>
> ### **https://openintegrationengine.org/web-administrator/**
>
> Worth evaluating before you commit to a desktop launcher. Launcher remains useful if you manage
> many engines from one machine, or need a native app, but for a lot of people the web
> administrator is the simpler answer.

## Requirements

- **A JavaFX-enabled JDK**, which the administrator itself needs. Launcher does not install or download Java.
- **Windows: the Microsoft Edge WebView2 Runtime.** Windows 11 has it and most Windows 10 machines do, but Windows Server images frequently do not. The installer fetches it from Microsoft when it is absent, so installing needs internet access. See [Getting Started](Getting-Started#windows-note), or [Troubleshooting](Troubleshooting#windows-webview2-runtime-required) if the machine has no internet access.

## Pages

- [Getting Started](Getting-Started) - Installation and first launch
- [User Guide](User-Guide) - Using Launcher day-to-day
- [Building from Source](Building-from-Source) - Compiling Launcher yourself
- [Architecture](Architecture) - Technical overview for contributors
- [Troubleshooting](Troubleshooting) - Common issues and solutions

## Quick Links

- [Releases](https://github.com/diridium-com/launcher/releases)
- [Issues](https://github.com/diridium-com/launcher/issues)
- [License (MPL-2.0)](https://github.com/diridium-com/launcher/blob/master/LICENSE)
