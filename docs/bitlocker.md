# BitLocker wouldn't turn off

[All labs](../README.md)

## The problem

My laptop has two volumes: `C:` for Windows and `V:` for virtual machines. I needed to turn BitLocker off and set it up again myself. Windows refused.

![BitLocker refusing to decrypt C because it stores keys for another volume](../images/bitlocker-blocked.png)

## What was going on

I checked every volume, not just `C:`.

```powershell
manage-bde -status
```

Windows had encrypted both of them by itself. `V:` unlocked automatically, using a key stored on `C:`. Decrypting `C:` would have left that key unprotected.

The error tells you which command to run next. I didn't run it right away. Clearing that key while `V:` was still encrypted would have meant typing in its 48-digit recovery key to get back to my files.

## The fix

The order matters here:

1. **Back up both recovery keys** somewhere off the laptop.
2. **Decrypt `V:` first** and wait for it to finish.
3. **Clear the stored keys** from `C:`.
4. **Decrypt `C:`.**

```powershell
manage-bde -off V:
manage-bde -status V:                   # wait for "Fully Decrypted"
manage-bde -autounlock -ClearAllKeys C:
manage-bde -off C:
```

Both finished as **Fully Decrypted**, and I didn't lose anything.

## The side effect I nearly missed

When I turned BitLocker back on, the setup warned me that I wouldn't be able to use Windows recovery any more. It would be easy to click past that. I checked:

![Windows recovery is disabled](../images/recovery-disabled.png)

BitLocker had moved the recovery tools to a new partition and left them switched off. If Windows had stopped starting after that, I wouldn't have had Startup Repair or Reset this PC.

```powershell
reagentc /enable
```

![Windows recovery is enabled again](../images/recovery-enabled.png)

It also explained why `C:` had shrunk from 200 GB to about 199 GB.

## What I learned

- Look at every drive before you change one of them.
- Back up the recovery keys before touching encryption, and keep them off the computer.
- If a warning says something will stop working, go and check it afterwards.
