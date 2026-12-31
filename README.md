# SocialSight – Android downloads (beta)

SocialSight helps blind and low-vision people know who is in front of them.
The phone's camera finds faces, and the phone **says the names** of people the user has saved.

This is a **final-year university project (FYP) beta**, not a commercial product.
Do not rely on it for safety. It can miss people, and when it is unsure it says "Unknown".

## Newest test version: 0.1.14

**[Open the download and connect page](https://syedhasanhussainshah.github.io/SocialSight-Releases/)** on the Android phone.
Both apps work together over any internet connection and connect with a 6-digit code.
They are separate test apps and do not replace an older SocialSight app.

The rest of this page also covers the older version 0.1.3.

## Which app do I need?

| App | File | For whom |
|---|---|---|
| **SocialSight User App** | `SocialSight-User.apk` | The blind or low-vision person |
| **SocialSight Family App** | `SocialSight-Family.apk` | A family member who adds people and photos (optional) |

Download both from the [latest release](https://github.com/SyedHasanHussainShah/SocialSight-Releases/releases/latest).

**Want to try it quickly?** Install only the **User App** and choose **Use without family**.
People you save then stay on that phone.

## What you need

- Android **7.0 or newer**.
- A 64-bit ARM phone (**arm64-v8a**). These files do not install on 32-bit phones.
- A back camera.
- For spoken Urdu: the Urdu voice in Google Speech Services.
- For voice commands: offline English speech recognition on the phone. Without it, use the buttons.

There is no iPhone version.

## How to install

1. On the Android phone, open the [latest release](https://github.com/SyedHasanHussainShah/SocialSight-Releases/releases/latest).
2. Under **Assets**, tap the APK you need and wait for the download.
3. Open the downloaded file from the notification or from your **Files** app.
4. The first time, Android says the browser (or Files app) is not allowed to install apps.
   Tap **Settings**, turn on **Allow from this source**, then go back.
5. Tap **Install**. Google Play Protect may warn that it does not know the app,
   because it does not come from the Play Store.
6. Open the app and allow the camera when it asks.
7. After installing, you can turn **Allow from this source** off again.

To check your download, compare its SHA-256 with the one in the release notes.

**Updates:** download the newer APK and install it over the old one. Do not uninstall first:
uninstalling deletes the people saved in the app.

## What works on its own, and what does not

- **User App, "Use without family": works on its own.** No account or server is needed.
- **Version 0.1.6 and newer: Family App and family sync work over the internet.** The server is already set in the apps.
- **Version 0.1.3 and older: Family App and family sync need the family's own SocialSight server.**
  The server is not public and is not part of this download. Without a reachable server you
  cannot sign in, create the family circle or sync people.

## Good to know

- Face recognition runs on the phone.
- **Expression cues** ("looks happy", "looks calm") are a computer's guess from a face, not a fact about how
  someone feels. Their model was trained on data licensed for **non-commercial research and
  education**, so this build is for research and education use only.
- Please ask people before you save their face.

## Open-source models used

- Face detection: YuNet (OpenCV Zoo, MIT licence)
- Face recognition: SFace (OpenCV Zoo, [Apache-2.0 licence](https://www.apache.org/licenses/LICENSE-2.0)).
  Its training data (CASIA-WebFace) has its own research-use terms.
- Expressions: EmotiEffLib EfficientNet-B0, converted to int8 for this app
  ([Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) code; weights trained on AffectNet,
  non-commercial research use). Further trained for this app on:
  - [CREMA-D](https://github.com/CheyneyComputerScience/CREMA-D)
    ([Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/))
  - UIBAIFED – Artificial Intelligence Facial Expression Dataset, Miquel Mascaró Oliver,
    [doi:10.5281/zenodo.15181380](https://doi.org/10.5281/zenodo.15181380)
    ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); pictures adapted for training)
  - FER2013 pictures with [FER+](https://github.com/microsoft/FERPlus) labels (labels MIT licence)

The SocialSight source code is not published here.

<details>
<summary>YuNet licence text (MIT)</summary>

```
MIT License

Copyright (c) 2020 Shiqi Yu <shiqi.yu@gmail.com>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>
