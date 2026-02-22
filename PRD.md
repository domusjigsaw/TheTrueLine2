# PRD: The True Line — Newsletter Landing Page

**Version 1.1** · February 2026

**Status:** Finalized Visual Specs

---

## 1. Executive Summary

**The True Line** is a high-signal weekly newsletter for early-career professionals (20s) navigating the intersection of AI, career discovery, and business strategy.

The site communicates "precision in a world of noise" through a digital interpretation of a physical self-healing cutting mat. It combines the sophisticated background overlay of  **Cregg Paris** , the functional navigation of  **MADH** , and the minimalist, centered conversion focus of  **Browserbase** .

---

## 2. Visual Identity & Design Language

### 2.1 The "Cutting Mat" Aesthetic

* **Background (The "Cregg Paris" Influence):** A full-screen, fixed background overlay. This is the core brand element. Instead of the Cregg Paris abstract grain, use a high-fidelity  **Forest Green cutting mat texture** .
  * **Primary Color:** Deep Forest Green (`#1B3022` - based on the darker shades in the uploaded screenshots).
  * **Grid Lines:** Stark White or Off-White (`#FFFFFF` or `#F5F5F5`). This replaces all secondary colors (no yellow).
  * **Details:** 1-inch thick grid lines with thinner 1/8-inch sub-grids. Measurement numbers should appear in white along the edges (simulating the ruler marks on a real mat).
* **Typography:**
  * **Headlines & Accents:** *Courier Prime* (Google Fonts). Monospace to evoke technical drawings and precision.
  * **Body Copy:** *Inter* (Google Fonts). For maximum legibility on mobile.
* **Voice:** Smart friend, honest about uncertainty, unpretentious, and analytical.

---

## 3. Page Architecture & Functional Specs

### 3.1 Global Navigation (The "MADH" Influence)

* **Layout:** Sticky header, 100% width.
* **Logo (Left):** "THE TRUE LINE" in Courier Prime, Bold, White.
* **CTA (Right):** "Subscribe Free" button.
  * **Style:** Pill-shaped, White background with Forest Green text (knockout style).
  * **Spacing:** Reference the wide, clean padding found in the MADH store header.

### 3.2 Hero Section (The "Browserbase" Influence)

* **Layout:** Strictly centered, single-column layout. High vertical whitespace.
* **Tagline (H1):** "The honest path through the noise." (Courier Prime, White).
* **Sub-headline:** "Weekly takes on AI, business, and building a career in a world of uncertainty. No hype. No jargon. Just clear thinking." (Inter, White, 80% opacity).
* **Conversion Block:**
  * **Email Input:** Transparent background with a 1.5px White border.
  * **CTA Button:** Stark White with Forest Green text.
  * **Microcopy:** "Free. Weekly. No spam." (Small Courier Prime text below the button).

### 3.3 Value Props (The "Three Pillars")

* **Layout:** Three equal columns (Desktop) **$\rightarrow$** Vertical stack (Mobile).
* **Visual Break:** Each column sits inside a subtle White-bordered box (1px) with a very slight dark-green translucent fill to ensure text pops against the background grid.
* **Content:**
  1. **Understand AI without the noise:** Skip the hype and the "doom-scrolling." Get the actual utility and trends that matter.
  2. **Navigate your career with clarity:** Real talk on finding meaning and direction in an unpredictable job market.
  3. **Think better about business:** Analytical breakdowns of the systems and strategies shaping our world.

### 3.4 About Section

* **Style:** Simple, centered text block.
* **Copy:** "I’m [Your Name]. I started The True Line because I was tired of recycled LinkedIn advice and AI fear-mongering. This is where I share what I’m figuring out—honestly and clearly. Think of it as a weekly deep-dive from a smart friend who actually did the homework."

### 3.5 Footer

* **Content:** "The True Line" / "One straight line through the noise." / © 2026.
* **Style:** Minimalist White text, Courier Prime, small font size (12px).

---

## 4. Technical & Mobile Requirements

| **Feature**      | **Requirement**                                                                                    |
| ---------------------- | -------------------------------------------------------------------------------------------------------- |
| **Mobile-First** | Built for 375px. Value prop columns must stack vertically.                                               |
| **Tap Targets**  | All buttons and inputs must be at least 44px in height.                                                  |
| **Legibility**   | Use a subtle dark overlay (10-15% black) over the green mat image if the white text needs more contrast. |
| **Logo**         | Text-based logo using Courier Prime to ensure fast loading and crispness on all screens.                 |

---

## 5. Visual Summary (Color Specs)

* **Primary:** Forest Green (Background Mat)
* **Secondary:** White (Grid lines, Typography, Buttons, Borders)
* **Accent:** None (Maintaining the high-contrast, minimalist precision look)
