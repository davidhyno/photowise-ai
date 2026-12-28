# PhotoWise AI

**Smart Photo Quality Analyzer & Multi-Shot Comparison Lab — Make Every Shot Count.**

**PhotoWise AI** is a **100% free**, privacy-first, independent web application designed to help you evaluate the technical and aesthetic quality of your photographs and pick the strongest shot before publishing online (such as on public directories, reviews, or visual showcases).

All analysis runs **100% locally inside your browser** (desktop or mobile). Your photos are never uploaded to external servers, requiring zero setup and no account.

* **Live Web App:** <https://davidhyno.github.io/photowise-ai/>

* **Main File:** `index.html` (single-file application with embedded PWA support)

## Key Features

* **100% Client-Side & Private:** Runs directly in browser RAM; photos and metadata never leave your device.

* **Zero-Setup AI Vision (MobileNetV2):** Automatically classifies shots into *Food & Drink*, *Interior Space*, *Exterior & Architecture*, or *General Subject* using TensorFlow.js in the browser (with offline pixel-heuristic fallback).

* **Single-Photo Deep Report:** Displays a live luminance histogram (with clipping breakdown and target markers), 7 weighted criteria, detected strengths, and actionable improvement tips.

* **Tonal Adjustment Advisor & `Preview Fix`:** Estimates concrete **Shadows**, **Midtones (EV & level shift)**, and **Highlights** slider offsets and lets you preview a non-destructive auto-tone simulation without altering the original score.

* **Multi-Photo Comparison (2–5 shots):** Ranks similar shots side by side, crowns a **#1 Recommended Pick**, and explains why it outperformed the runner-up.

* **Installable PWA:** Includes embedded SVG/PNG icons and a dynamic manifest so it can be added to the iPhone or Android home screen for full-screen use.

## 1. How to Use the App in 4 Steps

1. **Upload 1 to 5 Photographs**

   * Drag and drop your files into the upload zone (or click *browse files*) in **JPG, PNG, or WEBP** format.

   * To test the app immediately without your own photos, click **Load 3 Sample Shots** in the top-right bar to load three real sample photographs (an architectural landmark, a café dish, and an interior dining room).

2. **Single-Photo Mode vs. Multi-Photo Comparison**

   * **With 1 photo (*Single-Photo Deep Report*):** you receive a full breakdown featuring the luminance histogram, suggested **Shadows / Midtones / Highlights** adjustments (with the **Preview Fix** toggle), all 7 weighted scores, and actionable tips.

   * **With 2–5 photos (*Multi-Photo Comparison*):** the **Ranked Photo Quality Leaderboard** automatically appears at the top, comparing all shots side by side and selecting the **#1 Recommended Pick**.

3. **Review or Adjust the Category (*Scene Category Override*)**

   * The built-in AI Vision engine automatically detects whether you photographed food, an interior, or an exterior. You can click any of the 4 category buttons on the left panel at any time to override the scene type manually and recalculate both the scores and the tonal targets.

4. **Verify Guideline Compliance (*Guideline Compliance Check*)**

   * Confirm via the checklist that the photograph is an original firsthand capture, free of overlaid text or watermarks, and focused on a clear subject relevant to the location or scene.

## 2. Interface Glossary

### AI Engine & Scene Categories

* **AI Vision Engine (MobileNetV2):** A lightweight neural network that downloads automatically once, runs directly in your browser with zero setup, and recognizes food, beverages, interior spaces, and architectural exteriors.

* **Pixel Heuristic Engine (Offline Ready):** The local mathematical fallback that evaluates sharpness, exposure, color balance, and framing even when offline.

* **Food & Drink / Interior Space / Exterior & Architecture / General Subject:** The 4 scene categories used to calibrate scoring weights, bokeh tolerance, and target exposure levels.

### Histogram, Tonal Advisor & Technical Metrics

* **Luminance Tonal Histogram:** Shows how light is distributed across your photo:

  * **Shadows (0):** Darkest areas and deep shadows (left side, luminance 0–63).

  * **Midtones (128):** Medium brightness levels, where most detail should sit (center, luminance 64–191).

  * **Highlights (255):** Brightest regions and reflections (right side, luminance 192–255).

  * **Mean & Target Markers:** *Mean* is average brightness from 0 to 255 (dashed white line); the dashed emerald line marks the category target (**128** for outdoor/food/general, **116** for interiors), joined by a shift arrow whenever the gap is 8 levels or greater.

  * **Clip (`Blacks` vs. `Whites`):** Total percentage of lost detail, broken down separately into **Blacks** (crushed pixels at 0–5) and **Whites** (blown-out pixels at 250–255). When either side reaches 0.5% or more, those edge bars turn **red** on the histogram.

* **Suggested Tonal Adjustments:** Three estimated slider cards designed as practical starting points for photo editors (such as Lightroom, Snapseed, or standard Photos apps):

  * **Shadows (0):** Suggested adjustment (within a standard -100 to +100 slider scale; capped at -60 to +85 by the estimator) to lift crushed dark areas or deepen flat blacks, alongside the shadow area share and black clipping %.

  * **Midtones (128 / 116):** Suggested exposure shift in **EV stops** (-1.8 EV to +1.8 EV) plus the exact level difference from the current mean to the category target (for example, `Mean 71 → 128 (+57 lvl)`).

  * **Highlights (255):** Suggested adjustment (-85 to +60 within the standard -100 to +100 scale) to recover clipped bright regions or add lift to dull whites, alongside the highlight area share and white clipping %.

* **`Preview Fix` / `Show Original`:** Toggle button above the tonal adjustment cards that renders a non-destructive preview of the recommended tone curve directly on the displayed image (`Auto-Tone Preview • Original Score Kept`). It never modifies your file or changes its original weighted score.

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

#### Tonal Adjustment Estimator & Non-Destructive Preview

To turn the histogram into actionable editing numbers, the analyzer also extracts luminance percentiles (**p5** black point, **p50** median, **p95** white point) together with separate **Blacks** (0–5) and **Whites** (250–255) clipping rates:

* **Shadows & Highlights:** Calculated from each zone's clipping percentage, tonal area share, and distance of **p5** / **p95** from healthy black and white anchor points.

* **Midtones (EV):** Compares a blended reference brightness (65% mean luminance + 35% median **p50**) against the scene target (**128** outdoor/food/general, **116** interior) using a logarithmic EV stop estimate, scaled down automatically when clipping on the opposite end exceeds 3.5%.

* **256-Entry Perceptual LUT (`Preview Fix`):** Clicking **Preview Fix** builds a smooth luminance curve in browser memory blending ratio and additive RGB adjustments to keep colors natural while keeping the original score untouched.

* **Dynamic Tips:** Whenever a meaningful offset is recommended (Shadows or Highlights of at least ±12, or Midtones of at least ±0.2 EV), the exact numbers also appear inside **Issues & Improvement Tips**.

### Stage 3: Ranking Multiple Photos

When **2 to 5 shots** are uploaded, the ranking engine applies three rules:

1. **Guideline Compliance Priority:** Photos failing any compliance check are capped at 58/100 and ranked below compliant images.

2. **Direct Weighted Score Ranking:** Among compliant shots, the highest **PhotoWise Quality Score** earns the **#1** spot.

3. **Automated Winner Rationale:** Compares the winner's 7 sub-scores against the runner-up to explain why it provides stronger documentation.

## 4. Alignment with Public Media Quality & Contribution Guidelines

| Public Media Guideline Principle | How PhotoWise AI Evaluates or Enforces It |
| ----- | ----- |
| **No Duplicate or Near-Duplicate Photos** | **Multi-Photo Comparison Mode (2–5 shots)** ranks similar takes side by side so you publish only the **#1 Recommended Pick**. |
| **Clear, Sharp & Well-Lit Imagery** | **Laplacian Sharpness, Exposure, Tonal Advisor & Color Cast Metrics** penalize blur, underexposure, blown highlights, and heavy filters while suggesting exact tonal fixes. |
| **Firsthand Original Captures Only** | **Compliance Check #1** flags screenshots, stock images, or collages and caps their score at 58/100. |
| **No Superimposed Text, Borders, or Watermarks** | **Compliance Check #2** enforces clean, unedited framing without distracting overlays. |
| **Relevant to a Specific Place or Subject (Not Selfies)** | **AI Vision Engine + Center Saliency + Check #3** verifies a clear exterior, interior, or dish subject. |
| **Privacy & Public Attribution Awareness** | **100% Local Browser Execution** inspects pixels locally in RAM without storing or transmitting images or metadata. |

## 5. Independence, Trademarks & Free-Use Disclaimer

* **100% Free & Open Access:** **PhotoWise AI** is completely free to use, requires no registration or subscription, and processes all photographs locally on your device.

* **No Affiliation:** **PhotoWise AI** is an independent software project. It is **not affiliated with, endorsed by, sponsored by, or connected in any way** to any third-party mapping, directory, social, or review platform.

* **Trademarks & Ownership:** All product names, trademarks, service marks, brand names, and logos mentioned or referenced belong exclusively to their respective owners and are cited solely for informational and educational purposes. Scores generated by **PhotoWise AI** are proprietary client-side estimates and do not represent official platform ratings.