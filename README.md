# Faceless Kit - Custom JSON Schema & AI Prompting Guide

Welcome to the official developer and AI prompting guide for **Faceless Kit** (`v1.0.0`). This document explains the exact JSON design system schema used by our WordPress plugin and web app, and provides ready-to-use prompt templates so you can instruct any AI (ChatGPT, Claude, Gemini, etc.) to generate fully custom, Elementor-compatible design system JSON kits on demand.

---

## 1. What is Faceless Kit JSON?

Faceless Kit JSON is a structured Universal Design System specification that translates brand aesthetics (colors, OKLCH ramps, Google Fonts typography hierarchies, button tokens, and layout geometry) directly into **Elementor Site Settings** (`_elementor_page_settings`) and native WordPress styles.

Every JSON kit is completely self-contained, requiring zero third-party APIs or remote dependencies once imported into WordPress.

---

## 2. Complete JSON Schema Structure

A valid Faceless Kit JSON must adhere to the following schema structure:

```json
{
  "meta": {
    "kit_name": "Cyber Sage Climate OS",
    "industry": "Sustainable Clean-Tech & Climate SaaS",
    "brand_personalities": ["Modern", "Trustworthy", "Minimal"],
    "theme_mode": "light",
    "description": "Carbon-tracking SaaS aesthetic blending forest slate, sage willow, and crisp modern grotesk typography.",
    "generated_at": "2026-12-28T00:00:00.000Z",
    "generator": "Faceless Kit Studio",
    "credit": "Designed with Faceless Kit",
    "author": "LM Designers",
    "website": "https://facelesskit.site",
    "version": "1.0.0"
  },
  "system_colors": [
    { "_id": "primary", "title": "Primary", "color": "#2D5347" },
    { "_id": "secondary", "title": "Secondary", "color": "#3C6255" },
    { "_id": "text", "title": "Text", "color": "#2E3D38" },
    { "_id": "accent", "title": "Accent", "color": "#61876E" }
  ],
  "custom_colors": [
    { "_id": "bg-main", "title": "Main Background", "color": "#F6FAF7" },
    { "_id": "bg-sec", "title": "Secondary Background", "color": "#ECF2EE" },
    { "_id": "bg-surface", "title": "Surface / Card", "color": "#FFFFFF" },
    { "_id": "text-heading", "title": "Heading Text", "color": "#14201C" },
    { "_id": "text-body", "title": "Body Text", "color": "#2E3D38" },
    { "_id": "link", "title": "Link", "color": "#2D5347" },
    { "_id": "link-hover", "title": "Link Hover", "color": "#224036" },
    { "_id": "border-subtle", "title": "Border Subtle", "color": "#DCE6DF" }
  ],
  "system_typography": [
    {
      "_id": "primary",
      "title": "Primary (H1)",
      "font_family": "Schibsted Grotesk",
      "font_weight": "700",
      "font_size_desktop_px": 56,
      "font_size_tablet_px": 44,
      "font_size_mobile_px": 34,
      "line_height_em": 1.12,
      "letter_spacing_px": -1.2
    },
    {
      "_id": "secondary",
      "title": "Secondary (H2)",
      "font_family": "Schibsted Grotesk",
      "font_weight": "600",
      "font_size_desktop_px": 40,
      "font_size_tablet_px": 32,
      "font_size_mobile_px": 26,
      "line_height_em": 1.2,
      "letter_spacing_px": -0.8
    },
    {
      "_id": "text",
      "title": "Body Text",
      "font_family": "Instrument Sans",
      "font_weight": "400",
      "font_size_desktop_px": 16,
      "font_size_tablet_px": 16,
      "font_size_mobile_px": 15,
      "line_height_em": 1.6,
      "letter_spacing_px": 0
    },
    {
      "_id": "accent",
      "title": "Accent (Button)",
      "font_family": "Instrument Sans",
      "font_weight": "600",
      "font_size_desktop_px": 15,
      "font_size_tablet_px": 15,
      "font_size_mobile_px": 14,
      "line_height_em": 1.2,
      "letter_spacing_px": 0.2
    }
  ],
  "custom_typography": [
    {
      "_id": "mono",
      "title": "Monospace / Data",
      "font_family": "JetBrains Mono",
      "font_weight": "400",
      "font_size_desktop_px": 13,
      "font_size_tablet_px": 13,
      "font_size_mobile_px": 12,
      "line_height_em": 1.5,
      "letter_spacing_px": 0
    }
  ],
  "background": {
    "background_type": "classic",
    "color": "#F6FAF7",
    "mobile_browser_color": "#F6FAF7"
  },
  "buttons": {
    "text_color": "#FFFFFF",
    "background_color": "#2D5347",
    "border_radius_px": 10,
    "padding": {
      "top": 14,
      "right": 24,
      "bottom": 14,
      "left": 24
    },
    "hover_transition_ms": 200,
    "hover_background": "#224036",
    "hover_text_color": "#FFFFFF"
  },
  "container": {
    "max_width_px": 1160,
    "gap_px": 20
  }
}
```

---

## 3. How to Prompt AI to Generate Custom Kits

You can copy and paste the prompt template below into **ChatGPT**, **Claude**, or **Gemini** to generate custom design system JSON files for any niche or brand.

### Copy-Paste AI Prompt Template:

```text
Act as a professional Design Systems Architect and WordPress Elementor expert. Generate a complete, valid JSON design system for Faceless Kit based on the following brand request:

[INSERT YOUR BRAND BRIEF HERE e.g., "A luxury boutique coffee roastery in Milan with dark wood tones, warm brass accents, and editorial serif typography in dark mode"]

Ensure the output is strictly valid JSON matching this exact schema structure:
1. "meta": containing kit_name, industry, brand_personalities array, theme_mode ('light' or 'dark'), description, author ("LM Designers"), version ("1.0.0"), and website ("https://facelesskit.site").
2. "system_colors": exactly 4 items with _id: "primary", "secondary", "text", "accent" using valid 6-digit HEX color codes.
3. "custom_colors": semantic tokens including "bg-main", "bg-sec", "bg-surface", "text-heading", "text-body", "link", "link-hover", "border-subtle".
4. "system_typography": 4 items with _id: "primary", "secondary", "text", "accent" specifying real Google Fonts (e.g. Playfair Display, Inter, Plus Jakarta Sans, Lora, Cormorant Garamond, etc.), font_weight, font_size_desktop_px, line_height_em, letter_spacing_px.
5. "background": classic background color matching bg-main.
6. "buttons": text_color, background_color, border_radius_px, padding, hover_transition_ms, hover_background, hover_text_color.
7. "container": max_width_px (1160) and gap_px (20).

Output ONLY the raw JSON block without markdown code fences or conversational filler so it can be saved directly as a .json file.
```

---

## 4. How to Use Your Custom JSON in WordPress

1. **Generate or Export JSON**: Save your AI-generated JSON into a `.json` file (e.g., `my-custom-brand.json`).
2. **Install Faceless Kit**: Upload and activate `faceless-kit.zip` on your WordPress site (requires Elementor).
3. **Apply Style**: Go to **Elementor > Faceless Kit** in your WordPress admin sidebar.
4. **Upload / Paste**: Click on the **Apply Style** tab, paste your JSON code or upload your `.json` file, and click **Apply Design System**.
5. **Live Edit & Rewind**: Use the built-in **Edit Style** tab to tweak colors, fonts, or button padding on the fly, or visit the **Rewind** tab to view your last 10 snapshots and restore backups anytime.

---

## 5. Credits & Links

- **Official Website**: [https://facelesskit.site](https://facelesskit.site)
- **Plugin Author**: [LM Designers](https://lmwebdesigners.com)
- **GitHub Repository**: [DrSmoK3y/faceless-kit](https://github.com/DrSmoK3y/)
