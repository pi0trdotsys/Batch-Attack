# Batch-Attack

**Start-up batch program that can make a PC unusable - educational, use a VM · Program wsadowy przy starcie, który może unieruchomić komputer - edukacyjnie, tylko na VM**

[![License](https://img.shields.io/github/license/pi0trdotsys/Batch-Attack)](LICENSE)

> **WARNING - do not run this on a computer you care about.**
> Batch-Attack is a batch script that endlessly opens browser windows (Google Chrome), which can severely strain your CPU and RAM and make your computer unusable. It is intended for educational purposes only. Run it only inside a disposable virtual machine, at your own risk.

## What it does

- `run.bat` loops forever: every 2 seconds it starts a new Chrome window in kiosk mode showing the local page `html/anno_1.html`, so windows keep piling up until the system struggles.
- `html/anno_1.html` is a full-screen "you've been hacked" prank page (in Polish) with an image from `img/cat.jpg`.
- `test.bat` is the harmless check: it only prints the path of the page and waits for a key press, without opening anything.

## Features

- Endless Chrome window opening (the resource-intensive behaviour described above).
- Resource-intensive by design: pushes the system to its limits, affecting performance.
- Plain Windows batch plus one static HTML page; no installation.

## Tech stack

- Windows batch (`.bat`)
- Static HTML/CSS (`html/anno_1.html`)
- Google Chrome (required by the script)

## Getting started

Use a disposable virtual machine with Google Chrome installed. Never run it on your main system.

```bash
git clone https://github.com/pi0trdotsys/Batch-Attack.git
```

- Run `test.bat` first to see which page path would be used (nothing is opened).
- `run.bat` starts the endless loop. To stop it, close the console window it runs in (or kill the `cmd` process), then close the leftover Chrome windows, or simply revert the VM snapshot.
- If a copy ever ends up in a Windows Startup folder (`shell:startup`) on a real machine, remove it from there.

## Disclaimer

**Batch-Attack is intended for educational purposes only.** Use it responsibly and be aware of the potential consequences of running a resource-intensive script. Test it only on a non-essential machine or virtual machine to avoid disrupting your main system's functionality.

## Contributing

Contributions are welcome! If you have ideas for enhancements or new features, feel free to fork the repository and submit a pull request.

## Project status

Stable / low activity

## License

MIT - see [LICENSE](LICENSE).
