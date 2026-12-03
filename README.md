# Windows Administration Labs

**Real problems · Troubleshooting notes · Results and lessons**

**Joseph Gonzalez**

This repository records Windows administration problems I encounter while setting up and using my own systems. It serves as a troubleshooting reference I can return to and a portfolio of the work behind each solution.

Each case explains what happened, the changes that led to it, the checks I performed, the recovery approach, and the results supported by command output.

## Case studies

| Case | Problem and current outcome |
| --- | --- |
| [BitLocker Recovery After Creating a Dual Boot](case-studies/bitlocker-dual-boot-recovery/README.md) | Windows requested the BitLocker recovery key after I configured Kali Linux alongside it. Windows access and active encryption protection were verified; the write-up documents the suspend/resume procedure and the remaining restart check. |

The first case covers the blue BitLocker recovery screen, changes to the startup environment during dual boot setup, the role of the TPM, and the use of `manage-bde` to manage protection and verify the Windows volume.

## How the cases are organized

Each write-up follows the same structure: **problem, environment, investigation, troubleshooting, solution, verification, and lessons learned**. Readable command output is included when available, with observed results distinguished from follow-up checks.

**Topics:** Windows recovery, BitLocker, TPM, boot configuration, disk encryption, and command-line administration.

## Related portfolio

[Linux Administration Labs](https://github.com/Jectes/Linux-Administration-Labs) · [Ethical Hacking Labs](https://github.com/Jectes/Ethical-Hacking-Labs) · [GitHub profile](https://github.com/Jectes)
