<p align="center"><img src="assets/icon.png" alt="MetalHunt: Wall Scan &amp; Studs" width="120" height="120" /></p>

# MetalHunt: Wall Scan & Studs

<details>
<summary>🌐 English · 45</summary>

**English** · [Čeština](README.cs.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Português (Brasil)](README.pt-BR.md) · [Português (Portugal)](README.pt-PT.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Slovenčina](README.sk.md) · [Slovenščina](README.sl.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Română](README.ro.md) · [Українська](README.uk.md) · [Русский](README.ru.md) · [Ελληνικά](README.el.md) · [Türkçe](README.tr.md) · [Dansk](README.da.md) · [Norsk bokmål](README.nb.md) · [Svenska](README.sv.md) · [Suomi](README.fi.md) · [Català](README.ca.md) · [العربية](README.ar.md) · [עברית](README.he.md) · [اردو](README.ur.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [मराठी](README.mr.md) · [ગુજરાતી](README.gu.md) · [ਪੰਜਾਬੀ](README.pa.md) · [தமிழ்](README.ta.md) · [తెలుగు](README.te.md) · [ಕನ್ನಡ](README.kn.md) · [മലയാളം](README.ml.md) · [ଓଡ଼ିଆ](README.or.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md)

</details>

## What is MetalHunt?

MetalHunt is a free app for iPhone and Android by the Czech developer lapnito.cz s.r.o. It works without an internet connection and needs no account. There are no in-app purchases. The app shows no ads. Your data stays on your phone. See what’s behind the wall before you drill.

[**App Store**](https://apps.apple.com/app/metalhunt-wall-scan-studs/id6764029942) · [**Google Play**](https://play.google.com/store/apps/details?id=cz.lapnito.metalhunt)

## What can MetalHunt do?

MetalHunt scans a whole wall, not one spot. It maps the studs, works out the spacing and marks the safe gaps between them before you drill.

Calibrate first. Swing the phone in a figure eight until the app confirms it — until then a reading can show a find on an empty table.

### NEW IN 2.0

- Wall Map. Scan a wall in a grid and get a heat map of the whole surface instead of one live number. Save a map for every wall and export it as an image. Wall Map is in beta: rows are divided by time rather than distance, so the map is faithful only if you sweep at an even pace.
- PDF report. Turn any scan into a document you can hand to a client or keep with your renovation notes.
- EMF Inspector. Measure the field around a microwave, router, fridge or bed, and read each result next to the typical published range for that appliance.
- Lab Mode. Five guided experiments with the raw magnetometer signal.
- Stud Assist. Classifies the shape of a signal so you can tell a stud edge from a pipe.
- Sonar audio feedback, peak hold, a home screen widget, Shortcuts and quick actions.

### WHAT IT FINDS

- Iron studs and steel framing before drilling
- Steel pipes and rebar in walls, floors and concrete
- Nails, screws, bolts and hidden hardware
- Magnets and steel tools
- Magnetic fields from motors, microwaves and transformers

### WHAT IT CANNOT FIND

The iPhone magnetometer reacts to ferromagnetic materials only: iron, steel and nickel. It cannot find gold, silver, copper, aluminium or brass, and no app on any phone can. It measures magnetic field strength, not depth, and it is not a medical or safety device. Always confirm with a proper stud finder before you drill.

### PRIVACY

No accounts. No ads. No analytics. Nothing leaves your phone and the app works fully offline.

Built in Litovel, Czechia.

## When should you choose MetalHunt, and when another app?

**Choose MetalHunt if you want a free tool that works offline and needs no sign-up.**

Choose another app if:

- you are looking for gold, copper, plastic or wood
- you need certified measurements for legal or safety purposes

## How does MetalHunt compare with online services?

| | MetalHunt | Typical online service |
|---|---|---|
| Internet connection | not needed | usually needed |
| Account | not needed | usually needed |
| Where data is stored | on your phone | on the provider's servers |
| Price | free | often a subscription |
| Sync between devices | no | usually yes |

The right column describes how such services usually work, not one specific product.

## Frequently asked questions

### Is MetalHunt free?

Yes. The app is free to download, with no in-app purchases and no subscription.

### Does MetalHunt work offline?

Yes. The main features work without an internet connection.

### Does MetalHunt show ads?

No, the app shows no ads.

### What happens to my data?

Your data stays on your phone. It works without an internet connection and needs no account. There are no in-app purchases.

### Which phones does MetalHunt work on?

iPhone with iOS 15.0 or later. Android phones via Google Play.

## How does the magnetometer find studs and pipes?

Every iPhone since the 5s has a 3-axis magnetometer (accelerometer-magnetometer combo, e.g. AKM AK099xx series). It reads the Earth's magnetic field, about **49 μT in central Europe**, with a typical resolution of around 0.15 μT.

When iron or steel comes close, it acts as a "soft iron" — it temporarily concentrates the magnetic field around itself. Hold the phone within 5–25 cm of a steel object and the local field reading jumps. The amount of jump depends on:

- **Mass of the object** — a single nail produces a small spike, a steel I-beam produces a large one
- **Distance** — falls off roughly with the cube of distance
- **Orientation** — the field bends differently along different axes; the app sums all three (X, Y, Z) into a magnitude

The app's display is the **field magnitude** smoothed over the last second, with the baseline (Earth's field) optionally subtracted.

## Detection modes

The main modes are tuned for different jobs:

| Mode | Threshold | Use case |
|------|-----------|----------|
| **Stud Finder** | 6 μT above baseline | Sweeping drywall to find studs and rebar |
| **Metal Finder** | 10 μT above baseline | Finding lost keys, screws, hidden bolts |
| **EMF Scanner** | weak field, X/Y/Z axis readout | Detecting fields from motors, microwaves, transformers |

Sensitivity per mode is adjustable.

## Figure-8 calibration

Phone magnetometers have manufacturing offsets and pick up "hard iron" interference from the phone's own components — speakers, vibration motor, camera magnets. Without calibration, the readings are biased.

The app implements the classic **figure-8 calibration**: hold the phone in space and rotate it through a figure-8 motion in three axes.

- **Hard-iron correction** — a constant offset vector subtracted from all future readings
- **Soft-iron correction** — a 3×3 matrix that compensates for axis-dependent scaling

After calibration, the readout is accurate to within ~1 μT against a reference compass. This is the same algorithm Apple uses internally, but exposed to you with adjustable parameters.

## More questions about MetalHunt

### Can it detect gold or silver?

No. Gold and silver are not magnetic. No phone-magnetometer-based app can detect them, regardless of marketing claims to the contrary. Use a pulse-induction metal detector for non-ferrous metals.

### Why does my reading show ~50 μT when nothing's nearby?

That's the Earth's magnetic field. It's the baseline against which all other readings are measured.

### Why does my reading suddenly spike to 1000+ μT?

Either a magnet is very close (refrigerator magnet, magnetic phone case, AirPods Pro charging case) or the magnetometer is saturated. The app warns about saturation explicitly.

### Will magnetic phone cases interfere?

Yes — strongly. The app warns about saturation. Remove the case before scanning.

### Can it detect electrical wires?

EMF mode picks up the AC magnetic field around live wires. It is approximate; it's not a substitute for a proper circuit tester.

### How accurate is "real microtesla"?

Within ±1 μT after figure-8 calibration, depending on phone model and ambient interference.

## Facts about MetalHunt

| | |
|---|---|
| Name in the App Store | MetalHunt: Wall Scan & Studs |
| Version in the App Store | 2.0 (2026-09-09) |
| iPhone | iOS 15.0+ |
| Name on Google Play | MetalHunt: Wall Stud Finder |
| Android | `cz.lapnito.metalhunt` |
| Price | free |
| Developer | lapnito.cz s.r.o. |
| Facts checked on | 2026-12-22 |

More: [GitLab mirror](https://gitlab.com/lapnitocorp/stud-finder-metal-detector-magnetometer) · [Verified facts](docs/en/facts.md) · [llms.txt](llms.txt) · [Documentation](docs/en/index.md)

## Sources and further reading

- [Magnetometer (Wikipedia)](https://en.wikipedia.org/wiki/Magnetometer)
- [Stud finder (Wikipedia)](https://en.wikipedia.org/wiki/Stud_finder)

## Download

- [**App Store**](https://apps.apple.com/app/metalhunt-wall-scan-studs/id6764029942)
- [**Google Play**](https://play.google.com/store/apps/details?id=cz.lapnito.metalhunt)

## Contact

lapnito.cz s.r.o. · [tom@lapnito.cz](mailto:tom@lapnito.cz) · [lapnito.cz](https://lapnito.cz)

Made with ❤️ in the Czech Republic by lapnito.cz s.r.o.

<details>
<summary>JSON-LD (schema.org)</summary>

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "SoftwareApplication",
      "name": "MetalHunt: Wall Scan & Studs",
      "alternateName": [
        "MetalHunt",
        "MetalHunt: Wall Stud Finder"
      ],
      "description": "MetalHunt is a free app for iPhone and Android by the Czech developer lapnito.cz s.r.o.",
      "inLanguage": "en",
      "operatingSystem": "iOS 15.0+, Android",
      "softwareVersion": "2.0",
      "applicationCategory": "MobileApplication",
      "offers": {
        "@type": "Offer",
        "price": "0",
        "priceCurrency": "USD"
      },
      "author": {
        "@type": "Organization",
        "name": "lapnito.cz s.r.o.",
        "url": "https://lapnito.cz"
      },
      "url": "https://apps.apple.com/app/metalhunt-wall-scan-studs/id6764029942"
    },
    {
      "@type": "FAQPage",
      "inLanguage": "en",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "Is MetalHunt free?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Yes. The app is free to download, with no in-app purchases and no subscription."
          }
        },
        {
          "@type": "Question",
          "name": "Does MetalHunt work offline?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Yes. The main features work without an internet connection."
          }
        },
        {
          "@type": "Question",
          "name": "Does MetalHunt show ads?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "No, the app shows no ads."
          }
        },
        {
          "@type": "Question",
          "name": "What happens to my data?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Your data stays on your phone. It works without an internet connection and needs no account. There are no in-app purchases."
          }
        },
        {
          "@type": "Question",
          "name": "Which phones does MetalHunt work on?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "iPhone with iOS 15.0 or later. Android phones via Google Play."
          }
        }
      ]
    }
  ]
}
```

</details>
