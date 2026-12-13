**Digiwall is an offline Android app that locks photos, videos, music and fonts in AES-256 password-protected ZIP files. It needs no account and has no ads or trackers**.

## **Contents**

- [Locking files](#locking-files)
- [Unlocking files](#unlocking-files)
- [Lock options](#lock-options)
- [Password tips](#password-tips)
- [Supported files](#supported-files)
- [Privacy](#privacy)
- [FAQ](#faq)

## Locking files

1. Tap **Add** and choose your files.
2. Enter the password twice, or tap **Suggest** for a random 20-character password.
3. Choose your lock options.
4. Tap **Create locked ZIP**, then **Save ZIP**.

## Unlocking files

1. Open the **Unlock** tab and choose your ZIP.
2. Enter the password and tap **Unlock**.
3. Tap **Save** next to a file, or **Save all**.

**Save all** creates a ZIP without a password. Delete it after use or keep it somewhere safe.

## Lock options

| Option | What it does | Minimum password |
|---|---|---|
| Standard | **AES-256** ZIP that **7-Zip**, **WinZip** and similar tools can open. Uses 1,000 key derivation rounds. | 12 characters |
| High Security | Uses 600,000 rounds. Only Digiwall can open the ZIP. | 8 characters |
| Hide File Name | Packs files into an inner ZIP named `vault-payload.zip`, hiding their names. | No change |

Every password needs at least 4 different characters.

## Password tips

- Use 16 or more characters, or several random words.
- Do not reuse an email, social or banking password.
- Store it in a password manager.

## Supported files

| Type | Examples |
|---|---|
| Images | JPG, PNG, WebP, GIF, HEIC, SVG, PSD, RAW |
| Audio | MP3, M4A, AAC, WAV, FLAC, OGG |
| Video | MP4, MOV, MKV, WebM, AVI, 3GP |
| Fonts | TTF, OTF, WOFF, WOFF2 |

## Privacy

The app page is built to block network requests. Files and passwords are processed on your device. Passwords and unlocked files are cleared if the app stays in the background for more than 60 seconds.

## FAQ

**I forgot my password. Can I recover it?**
No. Nobody, including the developer, can open the ZIP without it.

**Does Digiwall delete my original files?**
No. Test that the ZIP unlocks before you delete originals yourself.

**How large can a ZIP be?**
About 1 GB of files. Split larger collections into several ZIPs.

**Why does another tool show only `vault-payload.zip`?**
Hide File Name was on. Extract that inner ZIP to get your files.

**Which ZIPs cannot be opened?**
AES-128, AES-192, ZipCrypto and ZIP64 archives are not supported.

## Support

Email [pushpam010203@gmail.com](mailto:pushpam010203@gmail.com). Never send your password or private files.