# BitLocker Recovery After Creating a Dual Boot

**Windows administration case study · Recovering access while keeping encryption enabled**

[All case studies](../../README.md) · [Problem](#problem) · [Environment](#environment) · [Investigation](#investigation) · [Troubleshooting](#troubleshooting) · [Solution](#solution) · [Verification](#verification-and-current-status) · [Lessons learned](#lessons-learned)

**Current status:** Windows access and active BitLocker protection verified. The recorded output shows encryption complete in used-space mode, with TPM and recovery password protectors configured. A Windows → Kali → Windows restart cycle without another recovery prompt still needs to be recorded.

## Problem

After creating a dual boot with Windows 11 and Kali Linux, I encountered the blue BitLocker recovery screen when starting Windows. It asked for the recovery key before I could continue.

I already had the recovery key. My goal was to get back into Windows, keep BitLocker enabled, and preserve the dual boot setup. I also wanted to understand why changing the startup configuration had caused Windows to request recovery.

The blue screen in this case was a **BitLocker recovery prompt**. No Windows stop code or crash dump was recorded. The [Microsoft preboot recovery documentation][preboot] describes this prompt and the boot validation conditions associated with it.

## Environment

| Component | Configuration in this case |
| --- | --- |
| Windows | Windows 11; command prompt reported build `10.0.26300.9974` |
| Second operating system | Kali Linux installed alongside Windows |
| Boot menu | GRUB, used to select the operating system |
| Secure Boot | Disabled during the dual boot setup |
| Windows volume | `C:` / `OS` |
| Encryption | BitLocker, `XTS-AES 128` |
| Configured protectors | TPM and Numerical Password |
| Administration tool | `manage-bde`, run from an administrator Command Prompt |

This write-up combines my troubleshooting notes with the [captured command output](evidence/manage-bde-output.txt). The Windows edition was not recorded, so I have not labeled the installation Home or Pro.

## Investigation

### What caused the recovery prompt?

The recovery prompt appeared after I created the dual boot. That setup introduced GRUB into the startup path and included disabling Secure Boot. **The working diagnosis was that the boot changes made during dual boot setup triggered BitLocker recovery.**

BitLocker can use the Trusted Platform Module (TPM) to check the startup environment before releasing the key needed to unlock Windows. A change to a measurement used by its validation profile can make BitLocker require recovery. Microsoft lists boot manager changes and changes to the TPM validation profile among the possible triggers. [Recovery scenarios][overview] · [TPM and Secure Boot validation][preboot].

This explains why the dual boot setup was relevant. The exact trigger within those changes was not isolated: I did not capture a recovery error code, a TPM measurement comparison, or event logs proving that GRUB or Secure Boot alone caused the prompt.

### What needed to be checked?

I needed to establish whether I could access Windows, whether the Windows volume was still encrypted, and whether BitLocker protection was active after the recovery work. The command output later confirmed all three.

The remaining question was whether the next startup, including a return from Kali, would unlock Windows without asking for the recovery key again.

## Troubleshooting

### Recovery access and normal startup are separate checks

Having the recovery key provided a way back into Windows. It did not, by itself, prove that the next boot would unlock automatically. That is why the troubleshooting moved from the recovery screen to checking protection and the startup configuration.

### Was a Windows Pro upgrade needed?

I initially wondered whether I had to buy Windows Pro to manage this problem. The existing installation accepted the protector-enable command and returned the detailed status needed for verification. An edition upgrade was not part of this recovery procedure.

### Keeping the Windows volume encrypted

The approach was to suspend and resume BitLocker protection around the intended Windows startup path. Microsoft documents suspension and resumption as a way to reset the validation profile. [Recovery process][recovery].

## Solution

The procedure below records the remediation approach from the troubleshooting session. **The saved evidence confirms the resume command and final status check. The suspension output and intervening restart were not captured.**

These commands apply to the Windows `C:` volume in this case and are run from **Command Prompt as administrator inside Windows**.

### 1. Recover access to Windows

At the recovery screen, enter the matching **48-digit BitLocker recovery key** and continue into Windows. Microsoft documents this as a recovery method for the protected drive. [Recovery process][recovery].

The recovery key is private and is not included in this repository.

### 2. Check the Windows volume

```cmd
manage-bde -status C:
```

Use the output to check the encryption mode, protection status, lock status, and configured protectors. The recorded final output is shown in the verification section.

### 3. Temporarily suspend protection

```cmd
manage-bde -protectors -disable C: -rebootcount 0
```

**`-rebootcount 0` keeps protection suspended until it is explicitly enabled again.** It does not decrypt the volume or delete the configured protectors, but it temporarily leaves an unsecured encryption key on the drive. Complete the resume step promptly; encryption alone does not provide its usual protection during this interval. [Command reference][protectors].

Save open work, restart, and select Windows through the intended normal route. In this setup, that route was the Windows entry in GRUB.

### 4. Resume protection

After returning to Windows, open Command Prompt as administrator and run:

```cmd
manage-bde -protectors -enable C:
```

The recorded result was:

```text
Key protectors are enabled for volume C:.
```

Resuming removes the unsecured key and enforces the configured protectors again. [Command reference][protectors].

### 5. Verify the result

```cmd
manage-bde -status C:
```

Then save open work and restart Windows through the normal boot route. A complete follow-up check also includes starting Kali and then returning to Windows. Record whether either Windows startup requests recovery.

## Verification and current status

The final command returned:

```text
Volume C: [OS]
[OS Volume]

    Size:                 924.43 GB
    BitLocker Version:    2.0
    Conversion Status:    Used Space Only Encrypted
    Percentage Encrypted: 100.0%
    Encryption Method:    XTS-AES 128
    Protection Status:    Protection On
    Lock Status:          Unlocked
    Identification Field: Unknown
    Key Protectors:
        Numerical Password
        TPM
```

Source: [captured enable and status output](evidence/manage-bde-output.txt).

| Result | What it establishes |
| --- | --- |
| `Used Space Only Encrypted` and `100.0%` | Encryption was complete for the selected used-space mode; this does not mean every free sector was encrypted. |
| `Protection On` | BitLocker protection was active at the time of the check. |
| `Unlocked` | The running Windows session could access the volume. This is compatible with encryption being enabled. |
| `XTS-AES 128` | The encryption method configured for the Windows volume. |
| `Numerical Password` and `TPM` | A recovery password protector and a TPM protector were configured. |

Microsoft's [operations guide][operations] explains these status fields and the distinction between used-space and entire-volume encryption.

**Verified outcome:** I was back in Windows, the protector-enable command succeeded, and BitLocker reported active protection on the encrypted Windows volume.

**Follow-up:** The saved record does not yet include a Windows restart or a full Windows → Kali → Windows cycle without a recovery prompt. The status output confirms protection, but it does not prove automatic unlocking on a later boot.

If recovery repeats, compare the normal GRUB route with selecting **Windows Boot Manager** directly from the firmware's one-time boot menu. This was a proposed diagnostic step, not a completed test. The next investigation would record the recovery reason and review relevant BitLocker events. [Recovery investigation][recovery].

## Lessons learned

- Boot changes made while adding a second operating system can affect an already encrypted Windows installation.
- Keep the recovery key accessible before changing the startup configuration, and keep it out of screenshots and public documentation.
- Suspending BitLocker and decrypting a volume are different operations. A suspension must be followed by a verified return to active protection.
- Read the whole status output: `Unlocked` describes current access, while `Protection On` describes protection.
- Confirm the next boot as well as the current Windows session before calling repeated recovery prompts fully resolved.

## Skills demonstrated

Windows recovery, administrator Command Prompt use, BitLocker protector management, encryption status interpretation, troubleshooting boot configuration changes, and documenting results with supporting evidence.

## Related case

The Linux side of this setup is documented in [Kali Linux Screen Recovery](https://github.com/Jectes/Linux-Administration-Labs/tree/main/case-studies/kali-black-screen).

## References

- [Microsoft: BitLocker recovery overview][overview]
- [Microsoft: BitLocker preboot recovery screen][preboot]
- [Microsoft: manage-bde protectors][protectors]
- [Microsoft: BitLocker operations guide][operations]
- [Microsoft: BitLocker recovery process][recovery]

[overview]: https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/recovery-overview
[preboot]: https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/preboot-recovery-screen
[protectors]: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde-protectors
[operations]: https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/operations-guide
[recovery]: https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/recovery-process
