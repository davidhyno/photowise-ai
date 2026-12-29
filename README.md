# PhotoWise AI

**Smart Photo Quality Analyzer & Multi-Shot Comparison Lab — Make Every Shot Count.**

**PhotoWise AI** is a **100% free**, privacy-first, independent web application designed to help you evaluate the technical and aesthetic quality of your photographs and pick the strongest shot before publishing online (such as on public directories, reviews, or visual showcases).

All analysis runs **100% locally inside your browser** (desktop or mobile). Your photos are never uploaded to external servers, requiring zero setup and no account.

* **Live Web App:** <https://davidhyno.github.io/photowise-ai/>

* **Main File:** `index.html` (single-file application with embedded PWA support)

## Key Features

* **100% Client-Side & Private:** Runs directly in browser RAM; photos and metadata never leave your device.

* **Full Format Support Including iOS HEIC/HEIF & Smart File Picker:** Accepts **JPG, PNG, WEBP, and HEIC/HEIF** natively or via an on-demand in-browser WebAssembly decoder (`libheif-js` with `heic2any` fallback). The desktop file dialog opens on **All Files** without restrictive filters and detects HEIC containers even if misnamed.

* **Zero-Setup AI Vision (MobileNetV2):** Automatically classifies shots into *Food & Drink*, *Interior Space*, *Exterior & Architecture*, or *General Subject* using TensorFlow.js in the browser (with offline pixel-heuristic fallback).

* **Single-Photo Deep Report:** Displays a live luminance histogram (with clipping breakdown and target markers), 7 weighted criteria, detected strengths, and actionable improvement tips.

* **Tonal Adjustment Advisor, Live `Preview Fix` Re-Scoring & Clean Export:** Estimates concrete **Shadows**, **Midtones (EV & level shift)**, and **Highlights** slider offsets, re-runs the exact pixel scoring engine on the simulated image, displays the real **Original vs. Fixed** Quality Score, histogram, and 7-bar breakdown, and lets you download the adjusted shot locally (**`Download Fixed`**) while **preserving original EXIF & GPS metadata** from JPEG, WebP, PNG, and HEIC/HEIF files (with Orientation normalized to upright and HEIC exported as `.jpg`).

* **Multi-Photo Comparison (2–5 shots):** Ranks similar shots side by side, crowns a **#1 Recommended Pick**, explains why it outperformed the runner-up, and shows a projected post-fix score hint (`→ Y (+diff)`) under the **Overall** column for compliant shots.

* **Installable PWA:** Includes embedded SVG/PNG icons and a dynamic manifest so it can be added to the iPhone or Android home screen for full-screen use.

## 1. How to Use the App in 4 Steps

1. **Upload 1 to 5 Photographs**

   * Drag and drop your files into the upload zone (or click *browse files*) in **JPG, PNG, WEBP, or HEIC/HEIF (iOS)** format. The desktop picker defaults to **All Files** so all supported image types stay visible, and format checks run locally by MIME type, extension, and binary header (`ftyp`)—even recognizing misnamed HEIC files saved as `.jpg`.

   * To test the app immediately without your own photos, click **Load 3 Sample Shots** in the top-right bar to load three real sample photographs (an architectural landmark, a café dish, and an interior dining room).

2. **Single-Photo Mode vs. Multi-Photo Comparison**

   * **With 1 photo (*Single-Photo Deep Report*):** you receive a full breakdown featuring the luminance histogram, suggested **Shadows / Midtones / Highlights** adjustments, all 7 weighted scores, and actionable tips. Click **Preview Fix** to simulate the tonal curve and see the real recalculated Quality Score and before/after point difference, or **Download Fixed** to save a local copy (preserving original EXIF & GPS metadata from JPEG, WebP, PNG, or HEIC/HEIF uploads; HEIC/HEIF exports as an upright `.jpg`).

   * **With 2–5 photos (*Multi-Photo Comparison*):** the **Ranked Photo Quality Leaderboard** automatically appears at the top, comparing all shots side by side and selecting the **#1 Recommended Pick**. Original scores determine the ranking order, while compliant shots with a tonal gain also display a projected score hint (for example, `→ 80 (+9)`) beneath their **Overall** score.

3. **Review or Adjust the Category (*Scene Category Override*)**

   * The built-in AI Vision engine automatically detects whether you photographed food, an interior, or an exterior. You can click any of the 4 category buttons on the left panel at any time to override the scene type manually and recalculate the scores, tonal targets, and simulated preview impact.

4. **Verify Guideline Compliance (*Guideline Compliance Check*)**

   * Confirm via the checklist that the photograph is an original firsthand capture, free of overlaid text or watermarks, and focused on a clear subject relevant to the location or scene.

## 2. Interface Glossary

### AI Engine & Scene Categories

* **AI Vision Engine (MobileNetV2):** A lightweight neural network that downloads automatically once, runs directly in your browser with zero setup, and recognizes food, beverages, interior spaces, and architectural exteriors.

* **Pixel Heuristic Engine (Offline Ready):** The local mathematical fallback that evaluates sharpness, exposure, color balance, and framing even when offline.

* **Local HEIC/HEIF Decoder (iOS Support):** Converts Apple `.heic` / `.heif` shots in browser memory using your browser's native codec (for example, Safari) or an on-demand WebAssembly decoder (`libheif-js` with `heic2any` fallback) on browsers without built-in HEIC support.

* **Food & Drink / Interior Space / Exterior & Architecture / General Subject:** The 4 scene categories used to calibrate scoring weights, bokeh tolerance, and target exposure levels.

### Histogram, Tonal Advisor & Technical Metrics

* **Luminance Tonal Histogram:** Shows how light is distributed across your photo (when **Preview Fix** is enabled, a **`Fixed`** badge appears and stats compare *Mean* and *Clip* against the original values with `was ...`):

  * **Shadows (0):** Darkest areas and deep shadows (left side, luminance 0–63).

  * **Midtones (128):** Medium brightness levels, where most detail should sit (center, luminance 64–191).

  * **Highlights (255):** Brightest regions and reflections (right side, luminance 192–255).

  * **Mean & Target Markers:** *Mean* is average brightness from 0 to 255 (dashed white line); the dashed emerald line marks the category target (**128** for outdoor/food/general, **116** for interiors), joined by a shift arrow whenever the gap is 8 levels or greater.

  * **Clip (`Blacks` vs. `Whites`):** Total percentage of lost detail, broken down separately into **Blacks** (crushed pixels at 0–5) and **Whites** (blown-out pixels at 250–255). When either side reaches 0.5% or more, those edge bars turn **red** on the histogram.

* **Suggested Tonal Adjustments:** Three estimated slider cards designed as practical starting points for photo editors (such as Lightroom, Snapseed, or standard Photos apps):

  * **Shadows (0):** Suggested adjustment (within a standard -100 to +100 slider scale; capped at -60 to +85 by the estimator) to lift crushed dark areas or deepen flat blacks, alongside the shadow area share and black clipping %.

  * **Midtones (128 / 116):** Suggested exposure shift in **EV stops** (-1.8 EV to +1.8 EV) plus the exact level difference from the current mean to the category target (for example, `Mean 71 → 128 (+57 lvl)`).

  * **Highlights (255):** Suggested adjustment (-85 to +60 within the standard -100 to +100 scale) to recover clipped bright regions or add lift to dull whites, alongside the highlight area share and white clipping %.

* **Score Impact Bar (`Score with suggested fixes`):** Shown above the tonal cards, it previews the exact point gain or drop (for example, `71 → 80 (+9 pts)`) and any status change before you toggle preview mode. On non-compliant photos, it reports **Cap 58 active** alongside the *uncapped* tonal effect.

* **`Preview Fix` / `Show Original` & Clickable Score Delta Pill:** Toggle button (also triggered via the **`With Fixes`** / **`vs Original`** pill beside the status badge) that renders a non-destructive auto-tone preview and switches the UI to show the recalculated evaluation while preserving the original file and score:

  * Tags the image preview with **`Auto-Tone Preview • Score X → Y`**.

  * Updates the hero **PhotoWise Quality Score**, status badge, summary line, and **`vs Original`** comparison pill.

  * Redraws the **luminance histogram** from the adjusted pixel data.

  * Updates all **7 weighted bars** (`7 Criteria • Fixed vs Original`) with exact before/after point differences (for example, `(+28 vs 54)`) and vertical dark reference ticks marking the original score on each bar.

* **`Download Fixed` (EXIF & GPS Preserved):** Applies the exact same 256-entry tonal LUT locally (up to a safe ~16 MP cap), exports a `-photowise-fixed` copy (`.png` for PNG sources, `.jpg` at 94% quality for JPEG, WebP, and HEIC/HEIF), and re-injects original **EXIF, GPS coordinates, and XMP metadata** in memory (normalizing the Orientation tag to upright so portrait photos keep their correct display angle). The preview metadata line also displays an **`EXIF + GPS`** or **`EXIF`** badge whenever metadata is detected in the source file.

* **Laplacian Edge Sharpness:** Mathematical measure of edge crispness; higher variance indicates sharper focus and cleaner fine detail.

* **RMS Contrast:** Measures tonal separation between light and dark regions to avoid flat or washed-out images.

* **Center Saliency:** Measures how clearly the central subject stands out from the surrounding background.

* **Bokeh:** Soft, pleasing background blur typical of close-up photography (rewarded in *Food & Drink* shots, less ideal for full architectural facades).

### Evaluation Statuses

* **Ready to Publish (Green):** Sharp, well-exposed, and compliant; ready to share publicly.

* **Good — Minor Tweaks (Amber):** Solid capture that could benefit from slight cropping or minor brightness/exposure tuning.

* **Needs Revision (Red):** Blurry, underexposed, overexposed, or non-compliant with quality guidelines.

## 3. How the Evaluation Algorithms Work

### Stage 1: Context Recognition (Client-Side AI Vision)

1. The image is analyzed in browser memory by **MobileNetV2** (TensorFlow.js), returning the top 5 semantic predictions.

2. If food or drinks reach at least 30% confidence, the shot is routed to **Food & Drink**.

3. Otherwise, predictions are matched against our interior and architectural keyword taxonomy to assign **Interior Space** or **Exterior & Architecture** (at least 16% confidence).

4. If confidence is low or the device is offline, it defaults to **General Subject** using the local Pixel Heuristic Engine.

### Stage 2: Pixel Analysis, The 7 Weighted Criteria & Tonal Estimator

The engine reads Red, Green, and Blue (R, G, B) pixel values and computes perceptual luminance using the Rec. 709 standard:

$$
Y = 0.2126R + 0.7152G + 0.0722B
$$

From these distributions, it computes **7 scores from 0 to 100**:

| Criterion | Weight | What It Measures |
| ----- | ----- | ----- |
| **1. Technical Quality** | 20% | Megapixel resolution, RMS contrast, and absence of blown-out highlights. |
| **2. Sharpness** | 15% | Edge crispness (Laplacian variance). Rewards crisp foreground focus paired with soft *bokeh* on *Food & Drink*. |
| **3. Exposure & Light** | 15% | Proximity of mean luminance to target value (128 outdoor/food, 116 interiors) and minimal *clipping*. |
| **4. Composition** | 15% | Divides the frame into a 3 × 3 grid to evaluate left/right visual balance and focal detail distribution. |
| **5. Place Utility** | 15% | Informative value for public listings and showcases: rewards *Landscape* framing for exteriors and higher resolution. |
| **6. Colors & Balance** | 10% | Natural color saturation and absence of artificial color casts. |
| **7. Subject Recognizability** | 10% | Central subject prominence (*Center Saliency*) combined with neural classification confidence. |

The overall **PhotoWise Quality Score** is calculated as the weighted sum:

$$
\text{Score} = 0.20\,T + 0.15\,S + 0.15\,E + 0.15\,C + 0.10\,\text{Col} + 0.10\,R + 0.15\,U
$$

#### Tonal Adjustment Estimator & Live Score Simulation (`Preview Fix`)

To turn the histogram into actionable editing numbers, the analyzer also extracts luminance percentiles (**p5** black point, **p50** median, **p95** white point) together with separate **Blacks** (0–5) and **Whites** (250–255) clipping rates:

* **Shadows & Highlights:** Calculated from each zone's clipping percentage, tonal area share, and distance of **p5** / **p95** from healthy black and white anchor points.

* **Midtones (EV):** Compares a blended reference brightness (65% mean luminance + 35% median **p50**) against the scene target (**128** outdoor/food/general, **116** interior) using a logarithmic EV stop estimate, scaled down automatically when clipping on the opposite end exceeds 3.5%.

* **256-Entry Perceptual LUT & Real Re-Scoring:** Rather than guessing a score boost, **PhotoWise AI** builds a smooth 256-entry luminance curve in memory (blending ratio and additive RGB adjustments to preserve natural color) and **re-runs the exact same pixel analysis and 7-criterion scoring engine** on the adjusted image pixels (cached per scene category). This keeps the original score intact while measuring real before/after differences across the histogram, all 7 criteria, overall score, and status badge.

* **Compliance Cap Awareness:** Non-compliant shots remain capped at 58/100 in preview mode as well, while the impact bar separately reports the *uncapped* tonal effect so lighting improvements stay transparent.

* **Dynamic Tips:** Whenever a meaningful offset is recommended (Shadows or Highlights of at least ±12, or Midtones of at least ±0.2 EV), the exact numbers also appear inside **Issues & Improvement Tips**—and update to reflect any minor residual tweaks during **Preview Fix**.

* **Local HEIC/HEIF Decoding Pipeline (iOS Support):** `.heic` / `.heif` shots (including misnamed files detected via `ftyp` header inspection) are decoded strictly in browser memory with a safe ~16 MP cap using a 3-tier fallback chain:
  1. **Native browser decoding** (`createImageBitmap`, instant and offline-ready on Safari and systems with native codecs).
  2. **On-demand `libheif-js` WebAssembly decoder** loaded once in browsers without native HEIC support (requires a one-time connection on the first HEIC/HEIF photo).
  3. **Automatic `heic2any` fallback** if needed for vendor-specific containers.

* **Client-Side Metadata Preservation:** HTML5 `<canvas>` discards metadata during encoding, so **Download Fixed** parses the original **JPEG** (`APP1` Exif/XMP), **WebP** (`EXIF` chunk), **PNG** (`eXIf` chunk), or **HEIC/HEIF** ISOBMFF (`meta` / `iinf` / `iloc` / `idat` boxes converted into a JPEG `APP1` Exif segment) binary headers directly in RAM, resets the Orientation tag (`0x0112` / `tiff:Orientation`) to `1` to match the upright canvas pixels, and re-injects the segments (including camera info, capture date, and GPS coordinates) into the exported file.

### Stage 3: Ranking Multiple Photos

When **2 to 5 shots** are uploaded, the ranking engine applies three rules:

1. **Guideline Compliance Priority:** Photos failing any compliance check are capped at 58/100 and ranked below compliant images.

2. **Direct Weighted Score Ranking:** Among compliant shots, the highest original **PhotoWise Quality Score** earns the **#1** spot. Post-fix scores appear strictly as projected hints (`→ Y (+diff)`) inside the **Overall** column so original shot rankings stay fair.

3. **Automated Winner Rationale:** Compares the winner's 7 sub-scores against the runner-up to explain why it provides stronger documentation.

## 4. Alignment with Public Media Quality & Contribution Guidelines

| Public Media Guideline Principle | How PhotoWise AI Evaluates or Enforces It |
| ----- | ----- |
| **No Duplicate or Near-Duplicate Photos** | **Multi-Photo Comparison Mode (2–5 shots)** ranks similar takes side by side so you publish only the **#1 Recommended Pick**. |
| **Clear, Sharp & Well-Lit Imagery** | **Laplacian Sharpness, Exposure, Tonal Advisor & `Preview Fix`** penalize blur, underexposure, blown highlights, and heavy filters while suggesting exact tonal fixes and measuring their real score impact. |
| **Firsthand Original Captures Only** | **Compliance Check #1** flags screenshots, stock images, or collages and caps their score at 58/100. |
| **No Superimposed Text, Borders, or Watermarks** | **Compliance Check #2** enforces clean, unedited framing without distracting overlays. |
| **Relevant to a Specific Place or Subject (Not Selfies)** | **AI Vision Engine + Center Saliency + Check #3** verifies a clear exterior, interior, or dish subject. |
| **Privacy & Metadata Continuity** | **100% Local Browser Execution** keeps photos (including iOS HEIC/HEIF) and GPS data strictly on your device—never transmitted to any server—while **`Download Fixed`** keeps your original EXIF & GPS tags intact locally when you want them for geolocation-aware publishing. |

## 5. Independence, Trademarks & Free-Use Disclaimer

* **100% Free & Open Access:** **PhotoWise AI** is completely free to use, requires no registration or subscription, and processes all photographs locally on your device.

* **No Affiliation:** **PhotoWise AI** is an independent software project. It is **not affiliated with, endorsed by, sponsored by, or connected in any way** to any third-party mapping, directory, social, or review platform.

* **Trademarks & Ownership:** All product names, trademarks, service marks, brand names, and logos mentioned or referenced belong exclusively to their respective owners and are cited solely for informational and educational purposes. Scores generated by **PhotoWise AI** are proprietary client-side estimates and do not represent official platform ratings.