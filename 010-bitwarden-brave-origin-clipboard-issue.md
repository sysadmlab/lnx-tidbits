# Troubleshooting: Cannot paste from Bitwarden into Brave Origin

**Date:** 12 Dec 2026
**System:** Fedora 43, GNOME (Wayland session)
**Apps:** Bitwarden Desktop 2026.11.1 (Flathub, installed via GNOME Software), Brave Origin 1.101.63 (RPM)

## Problem

Text copied from Bitwarden could not be pasted into Brave Origin. 
`Ctrl+V` did nothing and **Paste** was greyed out in the right-click menu. I first noticed it on the evening of 11 Dec and it happened again the next morning.

## Steps performed

### 1. Check whether Bitwarden or the system clipboard was the cause

- Copied from Bitwarden and pasted into **Firefox**. It worked normally.
- Checked Bitwarden's clipboard settings. Nothing had changed.

**Result:** Bitwarden and the system clipboard were working. The problem only affected Brave Origin.

### 2. Check Brave Origin on its own

- Checked **Settings → System → Shortcuts → Paste**. The field was empty, which is the default.
- Copied and pasted between two tabs in Brave Origin. It worked.

**Result:** Brave's own clipboard handling was fine. The problem was only between Bitwarden and Brave Origin.

### 3. Check package information with `rpm`

```bash
rpm -qi brave-origin
```

The install date was **Thu 10 Dec 2026**, which was most likely the last Brave update I applied.

I tried the same check for Bitwarden:

```bash
rpm -qa | grep -i "bitwarden"
echo $?
```

There was no output, and the exit status was `1`, meaning grep found no match. Bitwarden is not installed as an RPM. I installed it from **Flathub** through **GNOME Software**.

### 4. Test the workaround of running Brave under X11

A web search turned up a workaround: launch Brave under X11 instead of native Wayland. I closed all Brave windows and ran:

```bash
brave-origin --ozone-platform=x11
```

The terminal showed some Chromium log errors (`Device registration failed`, `GetVSyncParametersIfAvailable() failed`).

In this X11 session, pasting from Bitwarden **worked**. Paste was available in the right-click menu.

I did **not** make this change permanent.

### 5. Look for known issues

I searched Bitwarden's GitHub repository and found several bug reports opened in the previous 24 hours describing the same problem:

- [bitwarden/clients#25582](https://github.com/bitwarden/clients/issues/25582)
- [bitwarden/clients#25556](https://github.com/bitwarden/clients/issues/25556): Bitwarden 2026.11.1 (Flathub), pasting fails in Chrome on Wayland
- [bitwarden/clients#25552](https://github.com/bitwarden/clients/issues/25552): Bitwarden 2026.11.1, pasting fails in Chromium-based browsers on GNOME Wayland; Firefox works

### 6. Confirm the installed Bitwarden version

In **GNOME Software → Bitwarden → Version History**, the installed version was **2026.11.1**, released two days earlier. That is the version named in the bug reports.

## Conclusion

This is a known bug in **Bitwarden Desktop 2026.11.1** on Linux/Wayland. Chromium-based browsers running natively on Wayland, including Brave Origin, cannot paste what Bitwarden copies. Firefox is not affected. Running Brave under X11 works around it. A fix from Bitwarden is pending.

## References

- Bitwarden issue #25582: https://github.com/bitwarden/clients/issues/25582
- Bitwarden issue #25556: https://github.com/bitwarden/clients/issues/25556
- Bitwarden issue #25552: https://github.com/bitwarden/clients/issues/25552

## Screenshots

<img width="1143" height="576" alt="Step 3: rpm -qi brave-origin output showing install date 10 Dec 2026" src="https://github.com/user-attachments/assets/b8b39bd4-d886-494d-a7b4-cb95d4a378f9" />


<img width="474" height="126" alt="Step 3: rpm -qa piped to grep bitwarden returns nothing, echo $? shows exit status 1" src="https://github.com/user-attachments/assets/b0f5978a-d855-4f44-a90d-187d0b638db0" />


<img width="1380" height="230" alt="Step 4: launching brave-origin with --ozone-platform=x11, showing routine Chromium log errors" src="https://github.com/user-attachments/assets/37122bff-c69a-4e1b-b1e7-7f5e374f0b35" />


<img width="1157" height="467" alt="Step 4: Paste option available in Brave Origin right-click menu under X11" src="https://github.com/user-attachments/assets/cde27469-b9dc-47bd-9e25-be690fcb58d4" />


<img width="1080" height="1018" alt="Step 6: GNOME Software version history showing Bitwarden 2026.11.1 installed" src="https://github.com/user-attachments/assets/461320a4-ae61-4ca6-9f29-f41c00985b0f" />







