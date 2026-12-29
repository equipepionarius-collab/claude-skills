---
name: deleted-photos-test
description: "Checks what a computer can see of a phone plugged in by USB (iPhone or Android) and looks for traces of deleted photos (camera roll, backups, cloud, recycle bin, thumbnail cache). For the owner of the devices. Use it for \"do the deleted photos test\", \"find my deleted photos\" or \"what traces of images does my computer keep\"."
---

# Deleted photos test

An honest, verifiable version of the viral test that claims AI "found" hundreds of thousands of deleted photos. It says what the computer really sees and promises nothing more.

## Rules for the whole test

- **The person's own devices only.** If the phone or computer belongs to someone else, stop.
- **Read only.** Nothing is changed, copied or deleted, except the thumbnail extraction (step 5), which needs explicit approval.
- **Nothing leaves the computer.** Never send an image, thumbnail or list of file names to an online service, by email or in a published page. The report contains only figures.
- **Never delete permanently.** To clean up, use the recycle bin or point the person to the right tool.
- **Do not open extracted images** unless the person asks: they may contain identity documents or bank details.
- Speak simply, and say clearly what could not be checked.

## Before starting

Ask: iPhone or Android? Windows or Mac? What is the person hoping to find: a lost photo, or the traces left behind?

The Windows steps use four small PowerShell scripts, published with the French version (their messages are in French): [scripts/windows](https://github.com/equipepionarius-collab/equipe-pionarius/tree/main/skills/test-photos-supprimees/scripts/windows). Download them with the person's approval, read them, then run each one with `powershell -ExecutionPolicy Bypass -File <script>`. Without them, do the same checks by hand in File Explorer.

## Steps

### 1. Detect the phone

Windows: `1-detecter-telephone.ps1`, or look for the phone under "This PC".

- No phone: ask the person to plug in the cable, unlock the phone and keep the screen on.
- Phone detected but **no folder**, or an empty "Internal Storage":
  1. iPhone: tap **Trust** and enter the passcode.
  2. iPhone on Windows: if storage stays empty, install the **Apple Devices** app (Microsoft Store). It is not always needed.
  3. Android: choose **File transfer** in the USB notification.
  4. If the phone appears then disappears, the cable or port is the usual cause: change the cable and plug in without a hub.
- Try again after each fix. After 3 attempts, hand back to the person.

### 2. Inventory what the computer sees

Windows: `2-inventaire-telephone.ps1` counts files by folder, type and year without copying anything.

Explain:
- **iPhone**: only the current camera roll is visible. Deleted photos are never there.
- **Android**: report any `.thumbnails` folder and its number of files. These are previews, not the originals.
- An almost empty year means the photos were deleted **or** are only in the cloud (iCloud "Optimise Storage", Google Photos).

### 3. Look for copies on the computer

Windows: `3-scanner-pc.ps1` looks for phone backups, iCloud Photos, OneDrive and Google Drive, counts media in the recycle bin and measures the thumbnail cache.

### 4. Places to check by hand

- iPhone: Photos app, **Recently Deleted** (about 30 days).
- Android: Google Photos, **Bin** (30 to 60 days).
- Online: icloud.com Photos, photos.google.com bin, OneDrive recycle bin.

If the person is looking for a lost photo, start here: this is where recovery really happens. Retention periods change, so check them in Apple's and Google's help pages.

### 5. Optional: extract thumbnails from the Windows cache

Only if the person explicitly asks, after a warning that the result may contain sensitive images. `5-extraire-miniatures.ps1 -Sortie <folder>` copies the JPEG/PNG previews to a local folder without duplicates. There is no way to know which file each thumbnail came from.

### 6. Report and clean-up

Short report with a table: place searched · what was found · deleted files found (yes / no / not checked).

Then offer the clean-up, without doing it permanently yourself:
- extraction folder: to the recycle bin;
- Windows thumbnail cache: `cleanmgr`, tick **Thumbnails**;
- "Recently Deleted": the person empties it on the phone.

## On a Mac

Read-only commands:

```bash
# Is the phone detected?
system_profiler SPUSBDataType | grep -iE "iphone|ipad|android|pixel|galaxy|samsung" -A3
# Phone backups and photo library
ls ~/Library/Application\ Support/MobileSync/Backup 2>/dev/null
du -sh ~/Pictures/Photos\ Library.photoslibrary 2>/dev/null
# Where macOS keeps Quick Look previews
echo "$(getconf DARWIN_USER_CACHE_DIR)com.apple.QuickLook.thumbnailcache"
```

- iPhone: in the Finder, click the iPhone, then **Trust** on the phone. Open **Image Capture** to see the number of items.
- Android: with `adb` and USB debugging enabled, `adb shell "ls -R /sdcard/DCIM | wc -l"` and `adb shell "ls /sdcard/DCIM/.thumbnails | wc -l"`.
- In Photos, look at **Recently Deleted**.
- To clear the previews: `qlmanage -r cache` (macOS rebuilds them), after approval.

## Our own result, as a reference

iPhone plugged into a Windows 11 PC: 862 visible files, 0 deleted files found on the phone. On the PC, 1,230 thumbnails in the Windows cache, some of images deleted since.
