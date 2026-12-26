# The Celestial Codex

**An offline Android workbook for individual and paired readings, by ksaj.**

[Download the signed Android app · v2.3](./CelestialCodex-2.3.apk?raw=true) · [Installation](#installation) · [Build from source](#build-from-source)

> When have you kept the peace at the expense of saying what you wanted?

One person might recall a meeting where they bit their tongue. Another might remember the one argument they decided to walk away from. The same question can open two very different conversations.

The Celestial Codex takes a birthday and brings together zodiac traditions, mythology, relationship dynamics and daily biorhythms. Start with a question, follow the answer and use the tabs to explore whatever catches your interest.

![Three screens from version 2.3 showing an individual reading, a paired reading and two sets of biorhythm curves](./CelestialCodex-2.3.png)

## Installation

The app runs on **Android 6.0 or later** with an up-to-date Android System WebView. It works offline without an account, advertisements or network permissions.

1. Download [CelestialCodex-2.3.apk](./CelestialCodex-2.3.apk?raw=true) on your Android device. If GitHub opens a file page, choose **Download raw file**.
2. Open the APK from **Downloads**. If Android asks, allow the browser or file manager you used to install this app.
3. Tap **Install** or **Update**, then open **The Celestial Codex**.

Already using Zodiac Reader 1.0 or an earlier Celestial Codex release signed by ksaj? Install the update over the existing app. **Uninstalling first erases your saved readings.**

<details>
<summary>Verify the version 2.3 APK</summary>

The SHA-256 digest of the signed APK in this repository is

```text
5667b2bedb280bac5968f66e4a7c4c7850a5b27f5bd37c1cc973c853c28deba1
```

On Linux, run `sha256sum CelestialCodex-2.3.apk`. In PowerShell, run `Get-FileHash .\CelestialCodex-2.3.apk -Algorithm SHA256`.

</details>

## Your first reading

Enter a month, day and year. The name is optional. Leave the reading date set to today or choose another date, then tap **Open reading**. Supported birth years run from 1900 through 2098.

**Reading** is the overview. It brings together themes from the other tabs and adds questions to ask. If a question strikes a chord, the other tabs give you the background to explore it.

| Tab | What you’ll find |
| --- | --- |
| **Reading** | An opening question, strengths, potential tensions and follow-up prompts |
| **Signs** | Tropical and sidereal Sun signs, the astronomical constellation, alternate names, elements, modalities and planetary rulers |
| **Year** | Animal year, annual and fixed elements, Yin and Yang, Heavenly Stems, Earthly Branches and the 60-year cycle |
| **Myths** | Stories behind the constellations and the Greek and Roman deities associated with planetary rulers |
| **Cycles** | Physical, emotional and intellectual curves for the selected date and the surrounding four weeks |

### Reading for two

Tap **Add second person** on the opening screen, or **+ Add** from any individual reading. The first person’s details and the reading date stay in place. **Edit** takes you back to the form. **New** starts a blank session.

Tap either name to explore that person’s reading. Tap **Together** to compare both people. **Compare** takes the place of **Myths** in this view and highlights where the traditions agree or suggest different interpretations.

The questions work for friends, partners, relatives and colleagues. There’s no compatibility score. For example, the Rooster and Rabbit occupy opposite positions in the animal cycle. The workbook uses that pairing to explore candour and tact.

> When has one of you found the words and the other found the right moment?

### Reading the curves

The gold line marks the selected date. In a paired reading, the first person’s curves are solid and the second person’s are dashed. Tap the arrows to move one day at a time, pick a date directly or tap **Today**.

The percentage tells you where a curve sits. The arrow tells you which way it’s moving. A value of **+70% and rising** is approaching a crest. **+70% and falling** has already passed it. The comparison also shows whether the gap between two values will narrow or widen the next day.

Changing the reading date updates the curves and the questions and comparisons drawn from them. Birth signs, animal years and the underlying relationship themes stay the same.

## Saving and revisiting readings

Tap **Save** from a reading. You can add private notes to either type of entry.

| Save as | When you reopen it |
| --- | --- |
| **Profile** | **Open today** recalculates the daily cycles for the current date. |
| **Dated reading** | Choose **Original date** to revisit the session or **Open today** for a fresh comparison. |

Use **Saved readings** on the opening screen to reopen, edit or delete an entry. A dated reading keeps the inputs and regenerates the interpretation using the installed version. Wording may change after an update.

Saving a pair after adding someone to a saved individual profile creates a separate entry. The original profile remains available.

**Privacy.** Android stores saved names, birthdays, calendar choices, reading dates and notes in the app’s private storage on the device. Anyone who can open the app can read the notes. Clearing app data or uninstalling the app removes the entries. There is no cloud sync.

## How the readings work

### Three ways to locate the Sun

| System | Method used in the app |
| --- | --- |
| Tropical | Familiar Western birthday ranges for 12 signs, anchored to the seasons |
| Sidereal | 12 equal sectors with an approximate Lahiri offset |
| Astronomical | The 13 unequal constellations along the Sun’s apparent path, including Ophiuchus, the Serpent Bearer |

The sidereal and astronomical tables use the Sun’s position at noon UTC for each date. Near a transition, the exact birth time and time zone can change the answer. The app flags boundary dates. A birthday alone doesn’t provide a full natal chart.

### Regional calendars

The **Year** tab compares Chinese, Korean, Vietnamese and Japanese conventions. A January or February birthday can fall in different animal years depending on when the year begins. The Vietnamese Cat also occupies the place held by the Rabbit in the Chinese and Korean cycles.

The initial calculation uses Chinese New Year. You can select a different tradition in **Year**. The selection applies to both people in a paired reading.

### Interpretation

The questions and relationship descriptions are written for conversation, reflection and entertainment. The astronomical calculations locate the Sun. The meanings assigned to those positions come from symbolism and storytelling.

The three traditional biorhythm periods are 23 days for the physical cycle, 28 for the emotional cycle and 33 for the intellectual cycle. Each starts at zero on the birthday.

```text
value = 100 × sin(2π × elapsed calendar days / cycle period)
```

These percentages describe mathematical curves. They don’t measure health, mood or ability. A [review of 134 studies](https://pubmed.ncbi.nlm.nih.gov/9775660/) found no reliable support for the theory’s predictive claims.

## Build from source

For a desktop preview, open [assets/index.html](./assets/index.html) locally after downloading the repository. The preview uses browser storage, separate from Android’s saved readings.

The Android build uses Bash, `zip`, JDK 17 or 21, Android SDK Platform 35 and Android SDK Build Tools 35.0.0. The project includes its runtime data and builds directly with the SDK tools.

From the repository root, set the SDK path and choose a location outside the repository for your own signing key. Adjust the paths for your system.

```bash
export ANDROID_HOME="$HOME/Android/Sdk"
export KEYSTORE="$HOME/celestial-codex.p12"
```

If you don’t already have a signing key, generate one once. Keep the key and password private and retain them for future updates.

```bash
keytool -genkeypair -alias codex -keystore "$KEYSTORE" -storetype PKCS12 \
  -keyalg RSA -keysize 3072 -validity 10000 -dname "CN=Local Codex Build"
```

Build and sign the APK. The signing tool prompts for the keystore password.

```bash
bash build.sh
```

The script writes `out/CelestialCodex-2.3.apk` and verifies the signature. Android treats the app as `ca.ksaj.zodiac` with version code 5. A build signed with your own key cannot update the published APK. Use a separate test device or emulator if you have saved readings in the published app.

<details>
<summary>Source layout and calendar data</summary>

| Path | Purpose |
| --- | --- |
| [src/Reader.java](./src/Reader.java) | Android WebView and persistent storage |
| [assets/reader.js](./assets/reader.js) | Birthday entry, navigation and the opening zodiac wheel |
| [assets/app.js](./assets/app.js) | Sign and animal-year lookups and individual readings |
| [assets/dynamics.js](./assets/dynamics.js) | Paired readings and relationship prompts |
| [assets/cycles.js](./assets/cycles.js) | Daily calculations, graphs and comparisons |
| [assets/saved.js](./assets/saved.js) | Profiles, dated sessions and notes |
| [data/prepare.py](./data/prepare.py) | Generates the bundled [runtime tables](./assets/data.js) |

To regenerate the tables, use a Python environment with `ephem==4.2.1` and `korean_lunar_calendar==0.4.0`. Run the generator from its own directory.

```bash
cd data
python3 prepare.py
```

The bundled [Chinese New Year dates](./data/dates.json) came from `lunardate` 0.3.1. The Korean calculation uses calendar tables through 2050 and a UTC+9 projection thereafter. The Vietnamese calculation projects modern UTC+7 rules into the past. The Japanese year starts on January 1. Historical regional practices vary, and future dates are projections.

</details>

## Further reading

- [OpenStax Astronomy, table 2.1](https://www.theexpertta.com/book-files/OpenStaxAstronomy2e/Chapter2_29-62.pdf#page=7) and the [Farmers’ Almanac zodiac guide](https://www.farmersalmanac.com/what-is-your-zodiac-sign)
- [Theoi’s collection of Greek star myths](https://www.theoi.com/greek-mythology/star-myths.html) and [Asclepius](https://www.theoi.com/Ouranios/Asklepios.html)
- Hong Kong Observatory [calendar tables](https://www.hko.gov.hk/en/gts/time/conversion.htm) and [Heavenly Stems and Earthly Branches](https://www.hko.gov.hk/en/gts/time/stemsandbranches.htm)
- [National Folk Museum of Korea](https://www.nfm.go.kr/english/subIndex/1003.do), [Vietnamese calendar rules](https://xemamlich.uhm.vn/calrules_en.html) and [Japan’s twelve zodiac animals](https://www.nippon.com/en/articles/-/19542)
