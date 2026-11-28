# tinylinux

Custom Linux distro based on [Tiny Core Linux](http://tinycorelinux.net) (CorePure64 17.1).
Built automatically by GitHub Actions. No coding needed.

- Boots on **UEFI and old BIOS** PCs
- Runs fully from RAM (fast)
- Comes with a small desktop, Firefox, Wi-Fi, graphics and sound

## Get the ISO

1. Go to the **Actions** tab of this repo
2. Click **Build my Tiny Core distro**, then **Run workflow**
3. Wait a few minutes until the run is green
4. Open the run and download **tinylinux-iso** under *Artifacts*
5. Unzip it to get `tinylinux.iso`

Artifacts are kept for 90 days, so download yours.

## Put it on a USB stick (Windows)

1. Download [Rufus](https://rufus.ie)
2. Pick `tinylinux.iso`
3. Partition scheme: **GPT**, target: **UEFI**
4. Click Start and choose **DD Image mode** when asked

(balenaEtcher also works.)

## Boot it

1. Plug in the USB and restart
2. Tap **F12** for the boot menu (Lenovo), or **F2** for BIOS
3. Turn **Secure Boot OFF**. Tiny Core is not signed and will not boot otherwise.
4. Choose the USB drive

> **Windows 11 warning:** turning off Secure Boot can make Windows ask for your
> BitLocker recovery key next time. Save your key first at
> https://account.microsoft.com/devices/recoverykey

## Using it

- **Wi-Fi:** open the terminal (aterm) and run `wifi.sh`
- **Firefox:** needs about 1 GB of RAM or more. 4 GB+ is comfortable.
- **Saving files:** nothing is saved by default. Everything resets on reboot.

## Customize it

Edit the top of `.github/workflows/build-distro.yml`:

| Setting | What it does |
|---|---|
| `DISTRO_NAME` | Name of the ISO and boot menu entry |
| `TC_SERIES` / `TC_VER` | Tiny Core version (check tinycorelinux.net for the newest) |
| `PACKAGES` | Apps baked into the ISO. Dependencies are added automatically. |

`KERNEL` inside a package name is replaced with the right kernel version automatically.
If a package name is wrong, the build log says `MISSING: name` and skips it.

Boot options used: `cde quiet mitigations=off`.
`mitigations=off` makes the CPU faster but less secure. Remove it from the workflow if you want safe.

## Troubleshooting

| Problem | Fix |
|---|---|
| Build fails at "Download base ISO" | Tiny Core version is old. Update `TC_SERIES` and `TC_VER`. |
| USB does not show in boot menu | Re-flash with Rufus in **DD Image mode**, GPT + UEFI |
| Black screen or no boot | Secure Boot is still on. Turn it off. |
| No Wi-Fi | Run `wifi.sh`. Check the build log for `MISSING: firmware-iwlwifi`. |
| Firefox missing | Build log says `MISSING: firefox`. Use `firefox_getLatest` in `PACKAGES` (downloads at boot, needs Wi-Fi). |

## Credits

Built on Tiny Core Linux by the Tiny Core Team. This repo only remasters their ISO.
