<div align="center">

# Batch-Attack

**A small Windows script that keeps opening browser windows until the computer gives up. For learning, in a virtual machine only.**

🇬🇧 English · [🇵🇱 Polski](README.pl.md)

[![CI](https://github.com/pi0trdotsys/Batch-Attack/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/Batch-Attack/actions/workflows/ci.yml)
![Windows batch](https://img.shields.io/badge/Windows-batch-0078D4)
[![License](https://img.shields.io/github/license/pi0trdotsys/Batch-Attack)](LICENSE)

[**Getting started**](#getting-started) · [How to stop it](#stop-it-and-clean-up) · [Report a problem](https://github.com/pi0trdotsys/Batch-Attack/issues)

</div>

> [!WARNING]
> **Do not run this on a computer you care about.** Batch-Attack opens Google Chrome windows without end. That can put a heavy
> load on the CPU and memory and make the computer unusable. It is meant for education only. Run it only in a disposable virtual
> machine, at your own risk.

It shows how little a "you have been hacked" prank needs: one batch file with an endless loop and one web page. It breaks into
nothing and changes no files. The computer simply runs out of resources.

## Screenshots

<div align="center">

<img src="docs/screenshots/en/prank-page.png" width="80%" alt="The prank page: “YOU HAVE BEEN HACKED” in white letters on black, and a cat in a hoodie next to a laptop" />

<sub>the page that every new window shows (in Polish on a computer set to Polish)</sub>

</div>

## Features

- **Endless windows**: every 2 seconds `run.bat` opens one more full-screen Chrome window, so they pile up until the system struggles.
- **A prank page**: `html/anno_1.html` fills the screen with a glitching "you have been hacked" (in Polish or in English, like the browser) and a cat in a hoodie.
- **A harmless check**: `test.bat` only prints the path of the page and waits for a key. It opens nothing.
- **Nothing to install**: plain Windows batch and one static HTML page. The script needs Google Chrome.

## Getting started

### Install

Use a disposable virtual machine with Windows and Google Chrome, and take a snapshot first. Never run it on your main system.

```bash
git clone https://github.com/pi0trdotsys/Batch-Attack.git
cd Batch-Attack
```

1. Run `test.bat` first. It shows which page would be opened, and opens nothing.
2. `run.bat` starts the endless loop.

Start both from the repository folder, because they look for the page in the current folder.

### Stop it and clean up

- Close the console window that runs the script (or end its `cmd` process), then close the leftover Chrome windows. Or simply go back to the snapshot of the virtual machine.
- If a copy ever ends up in the Startup folder (`shell:startup`) of a real computer, remove it from there.

## Disclaimer

**Batch-Attack is intended for educational purposes only.** Use it responsibly and be aware of the consequences of running a script
that uses up the computer's resources. Test it only in a virtual machine or on a computer that nobody needs, so that it does not
disturb your main system. Do not run it on somebody else's computer.

## Tech stack

- **Script**: Windows batch (`.bat`)
- **Page**: static HTML and CSS
- **Browser**: Google Chrome

## Development

- `run.bat`: the endless loop
- `test.bat`: the harmless check
- `html/anno_1.html` and `img/cat.jpg`: the page and its picture

CI only looks at the files (valid HTML, nothing missing, both scripts point to the existing page) and never runs the scripts. Ideas and
pull requests are welcome.

## Project status

Stable. Changes are rare.

## License

MIT, see [LICENSE](LICENSE).
