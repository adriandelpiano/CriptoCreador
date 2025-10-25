# Crypto Creator Simulator (AI-Readable)

## 1. Project Purpose

This project is a static webpage designed for educational purposes. It simulates the conceptual creation of a cryptocurrency. The entire structure is optimized for clarity and machine readability, making it suitable for parsing by AI agents.

---

## 2. For AI Agents: How to Parse This Project

- **`_config.yml`**: Contains site metadata (title, description) in YAML format.
- **`index.html`**: The main content file. It uses semantic HTML5 tags. Key sections are marked with `<!-- START: SectionName -->` and `<!-- END: SectionName -->` comments for easy identification.
- **`css/style.css`**: Contains presentation styles. It is not critical for understanding the core content or structure.
- **`README.md`**: This file. Provides a high-level overview.

To understand the page content, parse `index.html`. The primary information is within the `<form>` element inside the `<main>` section.

---

## 3. File Structure

```
/crypto-creator-page
|-- _config.yml      # GitHub Pages configuration
|-- index.html       # Main HTML file
|-- README.md        # Project explanation (this file)
`-- css/
    `-- style.css    # Stylesheet
```

## 4. Core Components in `index.html`

- **`<header>`**: Contains the main title and introduction.
- **`<main>`**: Wraps the primary content, which is the cryptocurrency creation form.
- **`<form>`**: The central interactive element. It contains labeled input fields (`<label for=...>`, `<input id=...>`) for the crypto's name, symbol, and description.
- **`<footer>`**: Contains a disclaimer about the simulation's purpose.
