# Windows support labs

Four labs from my first term in BCIT's Technology Support Professional program. I picked these because something broke in every one of them, and that's where I learned the most.

| Lab | What went wrong |
|---|---|
| **[Remote Desktop said my password was wrong](docs/remote-desktop.md)** | It wasn't. I'd cloned a VM, and Windows won't let two machines with the same ID log in to each other |
| **[I could ping the file server but not open the share](docs/file-share.md)** | A firewall, then a username clash, then a mapped drive that didn't show up |
| **[BitLocker wouldn't turn off](docs/bitlocker.md)** | One drive was holding the key to the other. Turning it back on switched off Windows recovery |
| **[Installing Windows without the installer](docs/command-line-install.md)** | A file too big for the USB stick, one typo and no Wi-Fi |

## The setup

- A Dell Pro 14 laptop running Windows 11 Pro
- Two Windows 11 VMs and one Ubuntu VM, in Hyper-V

## What I kept coming back to

- **Work from the bottom up.** Address, then ping, then name, then port, then login. Each step rules something out.
- **Ping only proves so much.** Twice the ping was fine and the thing I needed still didn't work.
- **Read the log.** The popup is usually vague. The log usually isn't.
- **Know when to stop.** An hour into a fix that wasn't working, a 25-minute rebuild was the better choice.

For networking, see my [pfSense network lab](https://github.com/alexgoodman-lab/pfsense-network-lab). For Linux, backups and monitoring, see my [homelab](https://github.com/alexgoodman-lab/homelab).
