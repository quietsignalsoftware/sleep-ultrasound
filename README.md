# Sleep Ultrasound

A noise machine for drowning out whatever is keeping you awake. Runs all night, fades out at a time you set, and does nothing else.

**Download it from [quietsignalsoftware.com/apps/sleep-ultrasound](https://quietsignalsoftware.com/apps/sleep-ultrasound)**, or
from [Releases](https://github.com/quietsignalsoftware/sleep-ultrasound/releases) here.

## What this repository is

Release binaries only. The source is not published here. This repo exists so the download files
have a permanent address that does not change when the website does.

## Checking what you downloaded

Every release file is listed with its SHA-256 checksum, so you can confirm the file you got is the
file that was published.

| File | SHA-256 |
|---|---|
| `SleepUltrasound-0.1.1-android.apk` | `ad26b6ed3e55e110281e3e4387619e33f59f0b5ed38514dc01ef1ee6f2c9a732` |
| `SleepUltrasound-0.1.0-android.apk` | `399816d8263d0dd1a06aed8faaf1072737a1aa0a40fd5b85a901a4474abffd13` |

On Windows:

```powershell
Get-FileHash .\SleepUltrasound-0.1.1-android.apk -Algorithm SHA256
```

On macOS or Linux:

```sh
shasum -a 256 SleepUltrasound-0.1.1-android.apk
```

## Installing on Android

Android warns that it does not install apps from this source. That is normal for any app that did
not come from the Play Store, and it is not a judgement about this one. Tap Settings, turn on
"Allow from this source", go back, and tap Install.

## Reporting a problem

Open an issue here, or use the form at
[quietsignalsoftware.com/support](https://quietsignalsoftware.com/support). Support is best-effort.

---

Published by Quiet Signal Software. Provided as is, with no warranty of any kind.