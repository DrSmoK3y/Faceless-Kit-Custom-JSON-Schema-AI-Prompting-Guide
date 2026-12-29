# Faceless Kit — Complete JSON Schema & AI Prompting Guide

> **Version:** `1.0.0` · **Design System:** Elementor Universal Design System v1.0.0  
> **Website:** [facelesskit.site](https://facelesskit.site) · **Author:** [LM Designers](https://lmwebdesigners.com)

This guide documents the **exact, original JSON format** exported by **Faceless Kit** and consumed by the Faceless Kit WordPress plugin. Use it to inspect every color, typography, button, and layout token—or hand the copy-paste prompt at the bottom to **ChatGPT, Claude, or Gemini** to generate your own custom Elementor-ready theme JSON from scratch.

---

## Table of Contents

1. [Two Supported JSON Formats](#1-two-supported-json-formats)
2. [Do You Need Credit Fields? (Short Answer: No)](#2-do-you-need-credit-fields-short-answer-no)
3. [Top-Level Schema Overview](#3-top-level-schema-overview)
4. [System & Custom Colors Reference (4 + 73 = 77 Colors)](#4-system--custom-colors-reference-4--73--77-colors)
5. [System & Custom Typography Reference (4 + 17 = 21 Roles)](#5-system--custom-typography-reference-4--17--21-roles)
6. [Direct Elementor Site Settings (Background, Headings, Links, Buttons, Layout)](#6-direct-elementor-site-settings)
7. [Global Bindings (`__globals__`) & Button Color Rule](#7-global-bindings-__globals__--button-color-rule)
8. [Metadata Fields (All Optional)](#8-metadata-fields-all-optional)
9. [Original Reference JSON Structure](#9-original-reference-json-structure)
10. [Validation Rules & Quality Checklist](#10-validation-rules--quality-checklist)
11. [Ready-to-Copy AI Prompts (Full & Quick)](#11-ready-to-copy-ai-prompts)
12. [How to Import & Edit in WordPress](#12-how-to-import--edit-in-wordpress)
13. [Troubleshooting](#13-troubleshooting)

---

## 1. Two Supported JSON Formats

The **Faceless Kit WordPress plugin** (`v1.0.0`) automatically detects and normalizes **both** formats:

| Format | Top-Level Wrapper | Best For |
| :--- | :--- | :--- |
| **Elementor Native Format** *(Original Export)* | `{ "content": [], "settings": { ... }, "metadata": { ... } }` | Direct compatibility with both **Faceless Kit plugin** *and* Elementor's own Site Settings import. |
| **Flat / Direct Format** | `{ "system_colors": [...], "system_typography": [...], "buttons": {...}, ... }` | Quick hand-written or minimal AI-generated style packs. |

Both formats work seamlessly inside **Elementor → Faceless Kit → Apply Style**.

---

## 2. Do You Need Credit Fields? (Short Answer: No)

**Credit fields are 100% optional.**

If you generate a custom JSON with AI (or write one by hand) and **omit** `_credit`, `credit`, `_generator`, `generator`, `author`, `website`, `_kit_code`, or even the entire `metadata` object, **the Faceless Kit plugin will still validate, preview, and apply your JSON without any error.**

### Minimum Required Keys to Work in the Plugin

Only **two** arrays are strictly required (either at the root level or inside `settings`):

1. `system_colors` — non-empty array of `{ "_id", "title", "color" }`
2. `system_typography` — non-empty array of typography objects

When metadata is missing, the plugin safely falls back to defaults:
- `kit_name` → `"Design Kit"`
- `industry` → `"Design System"`
- `theme_mode` → `"light"`
- `kit_code` → `""` (empty)

---

## 3. Top-Level Schema Overview

Here is the top-level structure of an **original Faceless Kit export**:

```json
{
  "content": [],
  "settings": {
    "template": "default",
    "system_colors": [],
    "custom_colors": [],
    "system_typography": [],
    "custom_typography": [],
    "body_background_background": "classic",
    "body_background_color": "#FAF8F2",
    "body_background_mobile_browser_color": "#264133",
    "page_background_background": "classic",
    "page_background_color": "#FAF8F2",
    "body_color": "#3D4440",
    "body_typography_typography": "custom",
    "h1_color": "#1A1E1C",
    "h2_color": "#1A1E1C",
    "link_normal_color": "#435C4E",
    "link_hover_color": "#26382E",
    "button_background_background": "classic",
    "button_background_color": "#264133",
    "button_text_color": "#FFFFFF",
    "button_border_border": "solid",
    "button_border_width": { "unit": "px", "top": 1, "right": 1, "bottom": 1, "left": 1, "isLinked": true },
    "button_border_color": "#264133",
    "button_border_radius": { "unit": "px", "top": 10, "right": 10, "bottom": 10, "left": 10, "isLinked": true },
    "button_padding": { "unit": "px", "top": 14, "right": 24, "bottom": 14, "left": 24, "isLinked": false },
    "button_box_shadow_box_shadow_type": "",
    "button_hover_background_background": "classic",
    "button_hover_background_color": "#142F22",
    "button_hover_text_color": "#FFFFFF",
    "button_hover_border_border": "solid",
    "button_hover_border_width": { "unit": "px", "top": 1, "right": 1, "bottom": 1, "left": 1, "isLinked": true },
    "button_hover_border_color": "#142F22",
    "button_hover_transition_duration": { "unit": "s", "size": 0.2, "sizes": [] },
    "container_width": { "unit": "px", "size": 1160, "sizes": [] },
    "space_between_widgets": { "unit": "px", "size": 20, "sizes": [] },
    "colors_enable_styleguide_preview": "yes",
    "typography_enable_styleguide_preview": "yes",
    "default_generic_fonts": "Sans-serif",
    "viewport_md": 768,
    "viewport_lg": 1025,
    "__globals__": {}
  },
  "metadata": {},
  "_kit_code": "Tea1Mch8L",
  "_credit": "Faceless Kit Studio (https://facelesskit.site) by LM Designers",
  "_generator": "Faceless Kit Studio"
}
```

> **Note:** Always use strict 6-digit uppercase `#RRGGBB` HEX values (no `rgb()`, `hsl()`, `oklch()`, or shorthand `#FFF` values inside the final JSON).

---

## 4. System & Custom Colors Reference (4 + 73 = 77 Colors)

Every color item follows this exact object shape:

```json
{
  "_id": "primary",
  "title": "Primary",
  "color": "#264133"
}
```

### A. System Colors (`settings.system_colors` — 4 items)

| `_id` | `title` | Role |
| :--- | :--- | :--- |
| `primary` | `Primary` | Core brand color (used on links, highlights, active UI states) |
| `secondary` | `Secondary` | Supporting deep brand color or contrast companion |
| `text` | `Text` | Default body copy color (must pass **WCAG AA ≥ 4.5:1** on `bg-main`) |
| `accent` | `Accent` | Secondary decorative/highlight color *(do NOT rely on this for buttons—see Section 7)* |

> **Legacy Note:** If an older file uses `_id: "accent2"`, the Faceless Kit plugin automatically migrates it to `"accent"`.

### B. Semantic Custom Colors (`settings.custom_colors` — 40 items)

| Group | `_id` Tokens |
| :--- | :--- |
| **Backgrounds & Surfaces** | `bg-main`, `bg-sec`, `bg-tint`, `bg-surface`, `bg-dark`, `bg-dark-2`, `overlay` |
| **Text & Contrast** | `text-heading`, `text-body`, `text-muted`, `text-dim`, `text-on-dark`, `text-on-dark-muted`, `text-on-primary` |
| **Links** | `link`, `link-hover` |
| **Borders & Focus** | `border-subtle`, `border-main`, `border-input`, `border-dark`, `focus-ring` |
| **Primary States** | `primary-hover`, `primary-active`, `primary-subtle` |
| **Accent States** | `accent-text`, `accent-subtle`, `accent-on-dark` |
| **Disabled States** | `disabled-bg`, `disabled-text` |
| **Status Feedback** | `success`, `success-bg`, `error`, `error-bg`, `warning`, `warning-bg`, `info`, `info-bg` |
| **Utilities** | `rating` (`#F5B301`), `whatsapp` (`#25D366`), `text-on-whatsapp` (`#1A1E1C`) |

### C. OKLCH Tonal Color Ramps (`settings.custom_colors` — 33 items)

Each palette includes three 11-step ramps generated across consistent perceptual lightness steps (`50` lightest → `950` darkest):

- **Primary Ramp:** `primary-50`, `primary-100`, `primary-200`, `primary-300`, `primary-400`, `primary-500`, `primary-600`, `primary-700`, `primary-800`, `primary-900`, `primary-950`
- **Accent Ramp:** `accent-50`, `accent-100`, `accent-200`, `accent-300`, `accent-400`, `accent-500`, `accent-600`, `accent-700`, `accent-800`, `accent-900`, `accent-950`
- **Neutral Ramp:** `neutral-50`, `neutral-100`, `neutral-200`, `neutral-300`, `neutral-400`, `neutral-500`, `neutral-600`, `neutral-700`, `neutral-800`, `neutral-900`, `neutral-950`

*(If you omit the 33 ramp tokens in a quick custom JSON, the plugin will still work cleanly—it just won't add those extra swatches to Elementor's color picker.)*

---

## 5. System & Custom Typography Reference (4 + 17 = 21 Roles)

In **Elementor Native Format**, each typography entry uses Elementor's exact key naming:

```json
{
  "_id": "primary",
  "title": "Primary (H1)",
  "typography_typography": "custom",
  "typography_font_family": "Fraunces",
  "typography_font_weight": "600",
  "typography_font_size": { "unit": "px", "size": 64, "sizes": [] },
  "typography_font_size_tablet": { "unit": "px", "size": 52, "sizes": [] },
  "typography_font_size_mobile": { "unit": "px", "size": 40, "sizes": [] },
  "typography_line_height": { "unit": "em", "size": 1.08, "sizes": [] },
  "typography_letter_spacing": { "unit": "px", "size": -1.4, "sizes": [] }
}
```

Optional properties allowed on any entry:
- `"typography_font_style": "italic"` (used on `special` and `quote`)
- `"typography_text_transform": "uppercase"` (used on `eyebrow`)

### A. System Typography (`settings.system_typography` — 4 roles)

| `_id` | `title` | Typical Font | Weight | Desktop / Tablet / Mobile | Line Height | Letter Spacing |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `primary` | `Primary (H1)` | Heading font | `600`–`700` | `64 / 52 / 40px` | `1.08em` | `-1.4px` |
| `secondary` | `Secondary (H2)` | Heading font | `600` | `48 / 40 / 32px` | `1.12em` | `-0.9px` |
| `text` | `Text (Body)` | Body font | `400` | `16 / 16 / 16px` | `1.6em` | `0px` |
| `accent` | `Accent (Button)` | Body font | `600` | `15 / 15 / 15px` | `1.2em` | `0px` |

### B. Custom Typography (`settings.custom_typography` — 17 roles)

| `_id` | `title` | Default Role / Extras | Desktop / Tablet / Mobile | Line Height | Letter Spacing |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `display` | `Display / Hero` | Heading font, `600` | `80 / 60 / 44px` | `1.02em` | `-2px` |
| `h3` | `H3` | Heading font, `600` | `32 / 28 / 26px` | `1.18em` | `-0.4px` |
| `h4` | `H4` | Body font, `600` | `22 / 20 / 19px` | `1.3em` | `-0.2px` |
| `h5` | `H5` | Body font, `600` | `18 / 17 / 17px` | `1.35em` | `0px` |
| `h6` | `H6` | Body font, `600` | `16 / 16 / 16px` | `1.4em` | `0px` |
| `body-lg` | `Body Large / Lead` | Body font, `400` | `19 / 18 / 17px` | `1.6em` | `0px` |
| `small` | `Small` | Body font, `400` | `14 / 14 / 14px` | `1.5em` | `0px` |
| `caption` | `Caption` | Body font, `500` | `12 / 12 / 12px` | `1.45em` | `0.2px` |
| `eyebrow` | `Eyebrow (set Uppercase)` | Body font, `700`, `text_transform: "uppercase"` | `13 / 13 / 12px` | `1.4em` | `1.2px` |
| `special` | `Special Highlight` | `Instrument Serif`, `400`, `font_style: "italic"` | `64 / 52 / 40px` | `1.08em` | `-0.5px` |
| `script` | `Script / Signature` | `Caveat`, `600` | `28 / 26 / 24px` | `1.2em` | `0px` |
| `quote` | `Quote` | Heading font, `400`, `font_style: "italic"` | `26 / 23 / 21px` | `1.45em` | `-0.2px` |
| `stat` | `Stat Number` | Heading font, `600` | `56 / 48 / 40px` | `1em` | `-1.4px` |
| `price` | `Price` | Body font, `700` | `52 / 46 / 40px` | `1em` | `-1.4px` |
| `nav` | `Menu Link` | Body font, `500` | `15 / 15 / 16px` | `1.2em` | `0px` |
| `label` | `Form Label` | Body font, `600` | `14 / 14 / 14px` | `1.4em` | `0px` |
| `mono` | `Code / Serial` | `JetBrains Mono`, `500` | `13 / 13 / 12px` | `1.4em` | `0px` |

> **Tip:** The plugin automatically builds a minimal Google Fonts CSS2 request using only the exact font families, weights, and italic flags present in your JSON. Stick to real Google Fonts so everything loads crisply.

---

## 6. Direct Elementor Site Settings

These properties sit directly inside `settings` and map 1:1 to **Elementor → Site Settings**:

- **Page Background:** `body_background_background` (`"classic"`), `body_background_color`, `body_background_mobile_browser_color`, `page_background_background` (`"classic"`), `page_background_color`
- **Body & Headings:** `body_color`, `body_typography_*`, `h1_color`, `h1_typography_*`, `h2_color`, `h2_typography_*`
- **Links:** `link_normal_color`, `link_hover_color`
- **Buttons (Normal):** `button_typography_*`, `button_background_background` (`"classic"`), `button_background_color`, `button_text_color`, `button_border_border` (`"solid"`), `button_border_width`, `button_border_color`, `button_border_radius`, `button_padding`, `button_box_shadow_box_shadow_type` (`""` or `"yes"` with `button_box_shadow_box_shadow`)
- **Buttons (Hover):** `button_hover_background_background` (`"classic"`), `button_hover_background_color`, `button_hover_text_color`, `button_hover_border_border` (`"solid"`), `button_hover_border_width`, `button_hover_border_color`, `button_hover_transition_duration` (`{ "unit": "s", "size": 0.2, "sizes": [] }`)
- **Layout:** `container_width` (e.g. `1160px`), `space_between_widgets` (e.g. `20px`)
- **System Flags:** `colors_enable_styleguide_preview` (`"yes"`), `typography_enable_styleguide_preview` (`"yes"`), `default_generic_fonts` (`"Sans-serif"`), `viewport_md` (`768`), `viewport_lg` (`1025`)

---

## 7. Global Bindings (`__globals__`) & Button Color Rule

Elementor links global tokens through `settings.__globals__`:

```json
"__globals__": {
  "body_background_color": "globals/colors?id=bg-main",
  "body_color": "globals/colors?id=text-body",
  "body_typography_typography": "globals/typography?id=text",
  "link_normal_color": "globals/colors?id=link",
  "link_hover_color": "globals/colors?id=link-hover",
  "h1_color": "globals/colors?id=text-heading",
  "h1_typography_typography": "globals/typography?id=primary",
  "h2_color": "globals/colors?id=text-heading",
  "h2_typography_typography": "globals/typography?id=secondary",
  "button_typography_typography": "globals/typography?id=accent"
}
```

### Important: Why Button Colors Are NOT in `__globals__`

By default, Elementor's Button widget forces `background_color` to inherit the **`accent`** global swatch. To keep button colors independent and accurate:

1. **Never put** `button_background_color`, `button_text_color`, `button_border_color`, `button_hover_background_color`, `button_hover_text_color`, or `button_hover_border_color` inside `__globals__`.
2. Always specify them directly as solid 6-digit `#RRGGBB` HEX values in `settings`.
3. Derive `button_hover_background_color` from the **same hue** as `button_background_color` (slightly darker/lighter) and keep `button_hover_text_color` matched to `button_text_color` so hover states never flash unexpectedly.
4. The **Faceless Kit WordPress plugin** (`v1.0.0`) automatically unbinds Elementor's hardcoded `accent` button default and enforces your saved normal/hover button colors on both the frontend and inside the Elementor editor—while still letting you override any single button widget manually inside Elementor.

---

## 8. Metadata Fields (All Optional)

Faceless Kit exports include `metadata` for display and identification inside the plugin UI:

```json
"metadata": {
  "kit_code": "Tea1Mch8L",
  "title": "Uji Ceremonial Matcha House",
  "industry": "Tea & Matcha House",
  "description": "Calm Japanese tea house aesthetic pairing warm washi paper, deep ceremonial matcha green, and muted bronze accents.",
  "type": "kit",
  "version": "0.4",
  "design_system": "Elementor Universal Design System v1.0.0",
  "theme_mode": "light"
}
```

Optional branding fields (`generator`, `credit`, `author`, `website`, `_kit_code`, `_credit`, `_generator`) are strictly **informational** and **never required** for import.

---

## 9. Original Reference JSON Structure

Based on the real export **Uji Ceremonial Matcha House (`Tea1Mch8L`)**:

```json
{
  "content": [],
  "settings": {
    "template": "default",
    "system_colors": [
      { "_id": "primary", "title": "Primary", "color": "#264133" },
      { "_id": "secondary", "title": "Secondary", "color": "#26382E" },
      { "_id": "text", "title": "Text", "color": "#3D4440" },
      { "_id": "accent", "title": "Accent", "color": "#9E6E36" }
    ],
    "custom_colors": [
      { "_id": "bg-main", "title": "Main Background", "color": "#FAF8F2" },
      { "_id": "bg-sec", "title": "Secondary Background", "color": "#F1EEE4" },
      { "_id": "bg-tint", "title": "Brand Tint Background", "color": "#F4F8F5" },
      { "_id": "bg-surface", "title": "Surface / Card", "color": "#FFFFFF" },
      { "_id": "bg-dark", "title": "Dark Section", "color": "#26382E" },
      { "_id": "bg-dark-2", "title": "Dark Surface", "color": "#32483C" },
      { "_id": "overlay", "title": "Overlay (set 60% opacity)", "color": "#1A1E1C" },
      { "_id": "text-heading", "title": "Heading Text", "color": "#1A1E1C" },
      { "_id": "text-body", "title": "Body Text", "color": "#3D4440" },
      { "_id": "text-muted", "title": "Muted Text", "color": "#4F5853" },
      { "_id": "text-dim", "title": "Dim Text / Placeholder", "color": "#646F69" },
      { "_id": "text-on-dark", "title": "Text on Dark", "color": "#FFFFFF" },
      { "_id": "text-on-dark-muted", "title": "Muted on Dark", "color": "#D1DFD7" },
      { "_id": "text-on-primary", "title": "Text on Primary", "color": "#FFFFFF" },
      { "_id": "link", "title": "Link", "color": "#435C4E" },
      { "_id": "link-hover", "title": "Link Hover", "color": "#26382E" },
      { "_id": "border-subtle", "title": "Border Subtle", "color": "#D6DCD9" },
      { "_id": "border-main", "title": "Border Primary", "color": "#BBC3BE" },
      { "_id": "border-input", "title": "Input Border", "color": "#7E8983" },
      { "_id": "border-dark", "title": "Border on Dark", "color": "#435C4E" },
      { "_id": "focus-ring", "title": "Focus Ring", "color": "#718E7E" },
      { "_id": "primary-hover", "title": "Primary Hover", "color": "#435C4E" },
      { "_id": "primary-active", "title": "Primary Active", "color": "#32483C" },
      { "_id": "primary-subtle", "title": "Primary Subtle", "color": "#E7EFEA" },
      { "_id": "accent-text", "title": "Accent Text", "color": "#754B16" },
      { "_id": "accent-subtle", "title": "Accent Subtle", "color": "#F8EADC" },
      { "_id": "accent-on-dark", "title": "Accent on Dark", "color": "#DCBA97" },
      { "_id": "disabled-bg", "title": "Disabled Background", "color": "#D6DCD9" },
      { "_id": "disabled-text", "title": "Disabled Text", "color": "#7E8983" },
      { "_id": "success", "title": "Success", "color": "#026734" },
      { "_id": "success-bg", "title": "Success Background", "color": "#EFFAF1" },
      { "_id": "error", "title": "Error", "color": "#9D1626" },
      { "_id": "error-bg", "title": "Error Background", "color": "#FEF4F4" },
      { "_id": "warning", "title": "Warning", "color": "#824202" },
      { "_id": "warning-bg", "title": "Warning Background", "color": "#FFF5EE" },
      { "_id": "info", "title": "Info", "color": "#1248BE" },
      { "_id": "info-bg", "title": "Info Background", "color": "#F3F7FE" },
      { "_id": "rating", "title": "Rating Stars", "color": "#F5B301" },
      { "_id": "whatsapp", "title": "WhatsApp", "color": "#25D366" },
      { "_id": "text-on-whatsapp", "title": "Text on WhatsApp", "color": "#1A1E1C" }
    ],
    "system_typography": [
      {
        "_id": "primary",
        "title": "Primary (H1)",
        "typography_typography": "custom",
        "typography_font_family": "Fraunces",
        "typography_font_weight": "600",
        "typography_font_size": { "unit": "px", "size": 64, "sizes": [] },
        "typography_font_size_tablet": { "unit": "px", "size": 52, "sizes": [] },
        "typography_font_size_mobile": { "unit": "px", "size": 40, "sizes": [] },
        "typography_line_height": { "unit": "em", "size": 1.08, "sizes": [] },
        "typography_letter_spacing": { "unit": "px", "size": -1.4, "sizes": [] }
      },
      {
        "_id": "secondary",
        "title": "Secondary (H2)",
        "typography_typography": "custom",
        "typography_font_family": "Fraunces",
        "typography_font_weight": "600",
        "typography_font_size": { "unit": "px", "size": 48, "sizes": [] },
        "typography_font_size_tablet": { "unit": "px", "size": 40, "sizes": [] },
        "typography_font_size_mobile": { "unit": "px", "size": 32, "sizes": [] },
        "typography_line_height": { "unit": "em", "size": 1.12, "sizes": [] },
        "typography_letter_spacing": { "unit": "px", "size": -0.9, "sizes": [] }
      },
      {
        "_id": "text",
        "title": "Text (Body)",
        "typography_typography": "custom",
        "typography_font_family": "DM Sans",
        "typography_font_weight": "400",
        "typography_font_size": { "unit": "px", "size": 16, "sizes": [] },
        "typography_font_size_tablet": { "unit": "px", "size": 16, "sizes": [] },
        "typography_font_size_mobile": { "unit": "px", "size": 16, "sizes": [] },
        "typography_line_height": { "unit": "em", "size": 1.6, "sizes": [] },
        "typography_letter_spacing": { "unit": "px", "size": 0, "sizes": [] }
      },
      {
        "_id": "accent",
        "title": "Accent (Button)",
        "typography_typography": "custom",
        "typography_font_family": "DM Sans",
        "typography_font_weight": "600",
        "typography_font_size": { "unit": "px", "size": 15, "sizes": [] },
        "typography_font_size_tablet": { "unit": "px", "size": 15, "sizes": [] },
        "typography_font_size_mobile": { "unit": "px", "size": 15, "sizes": [] },
        "typography_line_height": { "unit": "em", "size": 1.2, "sizes": [] },
        "typography_letter_spacing": { "unit": "px", "size": 0, "sizes": [] }
      }
    ],
    "custom_typography": [],
    "body_background_background": "classic",
    "body_background_color": "#FAF8F2",
    "body_background_mobile_browser_color": "#264133",
    "page_background_background": "classic",
    "page_background_color": "#FAF8F2",
    "body_color": "#3D4440",
    "body_typography_typography": "custom",
    "body_typography_font_family": "DM Sans",
    "body_typography_font_weight": "400",
    "body_typography_font_size": { "unit": "px", "size": 16, "sizes": [] },
    "body_typography_font_size_tablet": { "unit": "px", "size": 16, "sizes": [] },
    "body_typography_font_size_mobile": { "unit": "px", "size": 16, "sizes": [] },
    "body_typography_line_height": { "unit": "em", "size": 1.6, "sizes": [] },
    "h1_color": "#1A1E1C",
    "h1_typography_typography": "custom",
    "h1_typography_font_family": "Fraunces",
    "h1_typography_font_weight": "600",
    "h1_typography_font_size": { "unit": "px", "size": 64, "sizes": [] },
    "h1_typography_font_size_tablet": { "unit": "px", "size": 52, "sizes": [] },
    "h1_typography_font_size_mobile": { "unit": "px", "size": 40, "sizes": [] },
    "h1_typography_line_height": { "unit": "em", "size": 1.08, "sizes": [] },
    "h2_color": "#1A1E1C",
    "h2_typography_typography": "custom",
    "h2_typography_font_family": "Fraunces",
    "h2_typography_font_weight": "600",
    "h2_typography_font_size": { "unit": "px", "size": 48, "sizes": [] },
    "h2_typography_font_size_tablet": { "unit": "px", "size": 40, "sizes": [] },
    "h2_typography_font_size_mobile": { "unit": "px", "size": 32, "sizes": [] },
    "link_normal_color": "#435C4E",
    "link_hover_color": "#26382E",
    "button_typography_typography": "custom",
    "button_typography_font_family": "DM Sans",
    "button_typography_font_weight": "600",
    "button_typography_font_size": { "unit": "px", "size": 15, "sizes": [] },
    "button_background_background": "classic",
    "button_background_color": "#264133",
    "button_text_color": "#FFFFFF",
    "button_border_border": "solid",
    "button_border_width": { "unit": "px", "top": 1, "right": 1, "bottom": 1, "left": 1, "isLinked": true },
    "button_border_color": "#264133",
    "button_border_radius": { "unit": "px", "top": 10, "right": 10, "bottom": 10, "left": 10, "isLinked": true },
    "button_padding": { "unit": "px", "top": 14, "right": 24, "bottom": 14, "left": 24, "isLinked": false },
    "button_box_shadow_box_shadow_type": "",
    "button_hover_background_background": "classic",
    "button_hover_background_color": "#142F22",
    "button_hover_text_color": "#FFFFFF",
    "button_hover_border_border": "solid",
    "button_hover_border_width": { "unit": "px", "top": 1, "right": 1, "bottom": 1, "left": 1, "isLinked": true },
    "button_hover_border_color": "#142F22",
    "button_hover_transition_duration": { "unit": "s", "size": 0.2, "sizes": [] },
    "container_width": { "unit": "px", "size": 1160, "sizes": [] },
    "space_between_widgets": { "unit": "px", "size": 20, "sizes": [] },
    "colors_enable_styleguide_preview": "yes",
    "typography_enable_styleguide_preview": "yes",
    "default_generic_fonts": "Sans-serif",
    "viewport_md": 768,
    "viewport_lg": 1025,
    "__globals__": {
      "body_background_color": "globals/colors?id=bg-main",
      "body_color": "globals/colors?id=text-body",
      "body_typography_typography": "globals/typography?id=text",
      "link_normal_color": "globals/colors?id=link",
      "link_hover_color": "globals/colors?id=link-hover",
      "h1_color": "globals/colors?id=text-heading",
      "h1_typography_typography": "globals/typography?id=primary",
      "h2_color": "globals/colors?id=text-heading",
      "h2_typography_typography": "globals/typography?id=secondary",
      "button_typography_typography": "globals/typography?id=accent"
    }
  },
  "metadata": {
    "title": "Uji Ceremonial Matcha House",
    "industry": "Tea & Matcha House",
    "description": "Calm Japanese tea house aesthetic pairing warm washi paper, deep ceremonial matcha green, and muted bronze accents.",
    "type": "kit",
    "version": "0.4",
    "design_system": "Elementor Universal Design System v1.0.0",
    "theme_mode": "light"
  }
}
```

*(Note: A full export also includes the 33 ramp colors `primary-50..950`, `accent-50..950`, `neutral-50..950` inside `custom_colors` and all 17 roles inside `custom_typography`.)*

---

## 10. Validation Rules & Quality Checklist

Before importing a custom JSON:

- **Valid JSON syntax** — no trailing commas, no comments (`//`), no markdown backticks.
- **Strict 6-digit HEX** — use `#264133` instead of `#264` or `rgb(38, 65, 51)`.
- **WCAG AA contrast (≥ 4.5:1)** for:
  - `text-body` on `bg-main`
  - `text-heading` on `bg-main`
  - `button_text_color` on `button_background_color`
  - `button_hover_text_color` on `button_hover_background_color`
- **Consistent hover text** — keep `button_hover_text_color` equal to `button_text_color` and derive `button_hover_background_color` from the same hue as `button_background_color` (slightly darker on light/bright buttons, slightly lighter on very dark buttons).
- **Real Google Fonts** — avoid system-only or proprietary fonts if you want automatic loading.
- **No button color entries inside `__globals__`** — keep buttons strictly direct hex values.
- **Credit fields are optional** — you may include or omit `_credit`, `credit`, `author`, `generator`, and `website`.

---

## 11. Ready-to-Copy AI Prompts

### Option A: Full Universal Prompt (Complete 77-Color / 21-Typography Kit)

```text
You are a senior Design Systems Architect and Elementor specialist.
Generate a complete, strictly valid Elementor Native Site Settings JSON compatible with Faceless Kit (Elementor Universal Design System v1.0.0) for this brand:

BRAND BRIEF: [Describe your brand, niche, mood, light or dark mode, preferred colors/fonts]

Follow every rule strictly:
1. Top-level object: { "content": [], "settings": { ... }, "metadata": { ... } }.
   (Credit fields like _credit, author, generator are optional—you may omit them.)
2. All colors MUST be strict 6-digit uppercase HEX (#RRGGBB). No rgba(), hsl(), or oklch().
3. Ensure WCAG AA contrast (>= 4.5:1) for text-body/bg-main, text-heading/bg-main, button_text_color/button_background_color, and button_hover_text_color/button_hover_background_color.
4. "settings.system_colors": exactly 4 items with _id: "primary", "secondary", "text", "accent".
5. "settings.custom_colors": include all 40 semantic tokens:
   bg-main, bg-sec, bg-tint, bg-surface, bg-dark, bg-dark-2, overlay,
   text-heading, text-body, text-muted, text-dim, text-on-dark, text-on-dark-muted, text-on-primary,
   link, link-hover,
   border-subtle, border-main, border-input, border-dark, focus-ring,
   primary-hover, primary-active, primary-subtle,
   accent-text, accent-subtle, accent-on-dark,
   disabled-bg, disabled-text,
   success, success-bg, error, error-bg, warning, warning-bg, info, info-bg,
   rating (#F5B301), whatsapp (#25D366), text-on-whatsapp (#1A1E1C),
   PLUS 11-step perceptual ramps (50,100,200,300,400,500,600,700,800,900,950) for primary-*, accent-*, and neutral-*.
6. "settings.system_typography": exactly 4 items (_id: "primary", "secondary", "text", "accent") using Elementor's keys:
   typography_typography: "custom", typography_font_family, typography_font_weight,
   typography_font_size / _tablet / _mobile ({ "unit": "px", "size": N, "sizes": [] }),
   typography_line_height ({ "unit": "em", "size": N, "sizes": [] }),
   typography_letter_spacing ({ "unit": "px", "size": N, "sizes": [] }).
   Use real Google Fonts with a distinctive pairing (avoid lazy Inter/Roboto defaults).
7. "settings.custom_typography": all 17 roles:
   display, h3, h4, h5, h6, body-lg, small, caption, eyebrow (typography_text_transform: "uppercase"),
   special (Instrument Serif, typography_font_style: "italic"), script (Caveat), quote (typography_font_style: "italic"),
   stat, price, nav, label, mono (JetBrains Mono).
8. Include direct Elementor keys in "settings":
   template ("default"), body_background_background ("classic"), body_background_color, body_background_mobile_browser_color,
   page_background_background ("classic"), page_background_color, body_color, body_typography_*,
   h1_color, h1_typography_*, h2_color, h2_typography_*, link_normal_color, link_hover_color,
   button_typography_*, button_background_background ("classic"), button_background_color, button_text_color,
   button_border_border ("solid"), button_border_width, button_border_color, button_border_radius, button_padding,
   button_box_shadow_box_shadow_type (""),
   button_hover_background_background ("classic"), button_hover_background_color, button_hover_text_color,
   button_hover_border_border ("solid"), button_hover_border_width, button_hover_border_color,
   button_hover_transition_duration ({ "unit": "s", "size": 0.2, "sizes": [] }),
   container_width ({ "unit": "px", "size": 1160, "sizes": [] }),
   space_between_widgets ({ "unit": "px", "size": 20, "sizes": [] }),
   colors_enable_styleguide_preview ("yes"), typography_enable_styleguide_preview ("yes"),
   default_generic_fonts ("Sans-serif"), viewport_md (768), viewport_lg (1025).
9. BUTTON HOVER RULE: Derive button_hover_background_color from the SAME hue as button_background_color (slightly darker/richer so button_hover_text_color stays identical to button_text_color).
10. "settings.__globals__": bind body_background_color, body_color, body_typography_typography, link_normal_color, link_hover_color, h1_color, h1_typography_typography, h2_color, h2_typography_typography, and button_typography_typography.
    DO NOT include button_background_color, button_text_color, button_border_color, or any button_hover_* color inside __globals__.
11. "metadata": { "title", "industry", "description", "type": "kit", "version": "0.4", "design_system": "Elementor Universal Design System v1.0.0", "theme_mode": "light" or "dark" }.

Output ONLY raw, valid JSON with zero explanation and no markdown code fences.
```

### Option B: Quick Minimal Prompt (Fast Draft)

```text
Generate a valid, minimal Elementor Site Settings JSON for Faceless Kit (no credit fields needed).
Brand: [Describe your brand + light/dark mode]

Return ONLY raw JSON (no markdown fences, no commentary) with:
- "content": []
- "settings":
  - "system_colors": primary, secondary, text, accent (6-digit #RRGGBB HEX)
  - "custom_colors": bg-main, bg-sec, bg-surface, text-heading, text-body, link, link-hover, border-subtle
  - "system_typography": primary (H1), secondary (H2), text (Body), accent (Button) using real Google Fonts & Elementor typography_* keys
  - "body_background_background": "classic", "body_background_color", "body_color", "h1_color", "h2_color", "link_normal_color", "link_hover_color"
  - "button_background_background": "classic", "button_background_color", "button_text_color", "button_border_radius", "button_padding"
  - "button_hover_background_background": "classic", "button_hover_background_color" (same hue, darker/richer), "button_hover_text_color" (same as button_text_color)
  - "container_width": { "unit": "px", "size": 1160, "sizes": [] }, "space_between_widgets": { "unit": "px", "size": 20, "sizes": [] }
  - DO NOT put button color keys in "__globals__".
- "metadata": { "title", "industry", "description", "theme_mode" }
```

---

## 12. How to Import & Edit in WordPress

1. Save the JSON output as a `.json` file (e.g., `my-brand-kit.json`) or copy the raw text.
2. Make sure **Elementor** and **Faceless Kit (`v1.0.0`)** are installed and active.
3. Open **Elementor → Faceless Kit** in your WordPress dashboard.
4. On the **Apply Style** tab, upload your `.json` file or paste the raw JSON—check the live inspection summary (colors, fonts, button normal/hover preview).
5. Click **Apply Style** to save it globally into Elementor (your previous style is automatically saved to **Rewind**).
6. Use the **Edit Style** tab anytime to tweak colors, fonts, text sizes, button hover styles, or container width with live preview and Undo/Redo.
7. Use the **Rewind** tab to jump back to any of your last **10 saved versions** or restore your original site style.

---

## 13. Troubleshooting

| Issue | Cause | Fix |
| :--- | :--- | :--- |
| **"Could Not Read" / Invalid JSON** | Markdown backticks (```` ```json ````), trailing commas, or comments | Strip fences/comments and validate in a JSON linter |
| **Plugin rejects incomplete file** | Missing `system_colors` or `system_typography` | Ensure both arrays exist and are non-empty (at root or inside `settings`) |
| **Button still shows Accent color** | Old cached Elementor CSS or older plugin version | Update to Faceless Kit `v1.0.0`, re-apply your style, and ensure no button colors are in `__globals__` |
| **Hover color looks wrong** | `button_hover_background_color` copied from a different hue | Set hover to a slightly darker/richer shade of `button_background_color` |
| **Fonts don't look right** | Non-Google font name or typo | Use exact Google Fonts family names (e.g., `Fraunces`, `DM Sans`, `Playfair Display`) |

---

## Links

- **Web App & Themes:** [https://facelesskit.site](https://facelesskit.site)
- **Author:** [LM Designers](https://lmwebdesigners.com)
- **GitHub:** [github.com/DrSmoK3y](https://github.com/DrSmoK3y/)
