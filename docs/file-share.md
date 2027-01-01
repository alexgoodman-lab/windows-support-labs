# I could ping the file server but not open the share

[All labs](../README.md)

## The problem

I set up a file share on an Ubuntu VM with Samba and tried to open it from my Windows laptop.

![Windows cannot access the Public share](../images/share-error.png)

"The network name cannot be found" made it sound like a wrong name or address. It wasn't either one.

## Ping worked, the share didn't

I tested the port that file sharing uses:

```powershell
Test-NetConnection UbuntuTSP -Port 445
```

![The ping succeeds and the port 445 test fails](../images/port-445-closed.png)

The ping got through and the port didn't. So the server was up and the name was fine, but something was blocking file sharing. I checked Ubuntu's firewall:

![Ubuntu's firewall only allowing SSH](../images/ufw-ssh-only.png)

It only allowed SSH. I must have turned it on while setting up SSH and forgotten about it.

```bash
sudo ufw allow samba
```

The port test passed and the share opened.

**One loose end:** before I found this, I'd also loosened two Windows settings to allow guest logins. Windows 11 blocks those by default. I never tested whether the share needed that change too, and I wouldn't do it outside a lab.

## Then I broke it again

Next I added a private share that needed a login. I made a Samba account called `alex`, and the public share stopped opening.

Windows was already sending my own username, which is also `alex`.

| Does Samba know `alex`? | What happens |
|---|---|
| No | It treats me as a guest, and the public share opens |
| Yes, with a different password | It says the password is wrong and turns me away |

I removed `alex` from Samba and made a separate account that can only open the share:

```bash
sudo smbpasswd -x alex
sudo adduser --no-create-home --shell /usr/sbin/nologin smbuser
sudo usermod -aG smbprivate smbuser
sudo smbpasswd -a smbuser
```

I also tested the private share with an account that had a password but wasn't in the right group. It was refused with `NT_STATUS_ACCESS_DENIED`, which is what I wanted.

## The mapped drive that wasn't there

I mapped the private share to `P:`. Windows said it was connected, but it wasn't in File Explorer.

![Windows listing the P drive as connected](../images/mapped-drive.png)

I'd mapped it from an **administrator** window. Windows keeps admin and normal sessions apart, and File Explorer runs in the normal one. The drive was there, just not anywhere I could see it.

Opening `\\server\Private` directly got me in. Mapping it from a normal window also avoids the problem.

## What I learned

- Test the port, not just the ping.
- The Windows error pointed me the wrong way. The port test didn't.
- If someone says "I mapped a drive and it isn't showing up", ask how they mapped it.
