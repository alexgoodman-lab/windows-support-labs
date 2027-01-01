# Remote Desktop said my password was wrong

[All labs](../README.md)

## The problem

I needed to connect from one Windows 11 VM to another with Remote Desktop. I already had one VM set up, so I cloned it to save time. That decision cost me most of an evening.

| VM | Address |
|---|---|
| TSP-VM01 | 192.168.50.11 |
| TSP-VM02, the clone | 192.168.50.12 |

They were on an internal Hyper-V switch. There's no DHCP on one of those, so I set the addresses by hand.

## Three errors, three causes

The error changed each time I fixed something, so at least I knew I was getting further.

| Error | What it meant | Fix |
|---|---|---|
| `0x204`, can't connect | Remote Desktop was off on VM02, so port 3389 was closed | Turned it on and allowed it through the firewall |
| `0xc07`, account restriction | The account had no password. Windows doesn't allow that over the network | Set one with `net user <account> *` |
| The logon attempt failed | This one took a while | See below |

After the first fix I checked the port before trying again:

```powershell
Test-NetConnection TSP-VM02 -Port 3389
```

![The login prompt saying the logon attempt failed](../images/rdp-logon-failed.png)

## Finding the cause

The ping worked, the port was open and I'd just set the password myself. That left the login itself.

Every Windows install should have its own ID, called a SID. I ran this on both VMs:

```powershell
whoami /user
```

They matched exactly. Cloning had copied the ID along with everything else. Windows updates since August 2025 [block logins between machines that share one](https://support.microsoft.com/help/5070568). Ping doesn't log in to anything, so it never noticed.

## The fix that didn't work

Sysprep is the tool for giving a cloned Windows install a new ID. It wouldn't run.

![Sysprep failing to validate the Windows installation](../images/sysprep-failed.png)

The prompt still says `TSP-VM01` because the clone kept the original's user folder. The popup didn't say much, but its log did:

```
Audit mode cannot be turned on if reserved storage is in use.
```

Windows was holding on to some disk space for updates. I restarted, finished every update, tried turning it off with DISM and tried a registry change. I got the same error every time.

## The fix that did

After about an hour I stopped and built VM02 again from the Windows ISO. That took about 25 minutes. This time it had its own ID:

![VM02 after the rebuild, with a new SID](../images/new-sid.png)

Remote Desktop connected on the first try.

![Connected to TSP-VM02 over Remote Desktop](../images/rdp-connected.png)

## Reading the other VM's logs

The last part was opening VM02's event logs from VM01. I kept getting **Access is denied**, even though VM02 accepted the same username and password for an ordinary network connection.

What got me in was making an admin account on VM02 with the same name and password as the one I was using on VM01. I'd also run `winrm quickconfig`, which loosens how Windows treats admin accounts that connect remotely.

**It worked, but I wouldn't set it up that way again.** Reading logs shouldn't need admin rights. Next time I'd make a normal account, add it to **Event Log Readers** and open the console with `runas /netonly`. I haven't tested that version yet.

## What I learned

- Don't clone a Windows VM unless you run Sysprep first.
- The name in Hyper-V isn't the computer's name. VM01 was really called `DESKTOP-UT1EVEN` until I renamed it, which is why VM02 couldn't find it.
- "Wrong password" doesn't always mean the password is wrong.
