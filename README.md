# Archives de Canada 🇨🇦

[![Version](https://img.shields.io/badge/version-5.0-23698f.svg?style=flat-square)](https://github.com/breaultalex44-cmd/ArchivesdeCanada)
[![License](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/status-active-success.svg?style=flat-square)](https://github.com/breaultalex44-cmd/ArchivesdeCanada)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](#-contributing)

> **National Directory of Global Journalism & Media // Répertoire national du journalisme et des médias mondiaux**

**Archives de Canada** is a lightweight, multilingual web directory of Canadian and international news outlets. It pairs a searchable media directory with **World Direct Hub v5**, a workspace for opening news links inside the app.

---

## ✨ Key Features

- 📰 **Curated media directory:** 39 news organizations from Canada, the United States, Europe, North and South America, Africa, Asia, Oceania, and international networks.
- 🌐 **Nine interface languages:** English, French (Québec), French (France), Spanish, Italian, German, Chinese, Japanese, and Russian. French (Québec) is the default. Outlet descriptions appear in their original English or French.
- ⚡ **World Direct Hub v5:** Load news links in a built-in viewer, with quick-launch buttons and a history of your last eight links.
- ⭐ **Favourites:** Star outlets, and move your list between devices with JSON export and import.
- ❄️ **Winter theme:** Frosty blues, a snowy mountain banner, and light snowfall that turns off for visitors who prefer reduced motion.
- 🌙 **Light and dark modes:** Light by default, with a winter-night dark mode. Your choice is remembered.
- 📱 **Responsive layout:** Designed for phones, tablets, and desktops.
- 🔒 **No accounts, analytics, or backend:** Favourites, link history, language, and theme are saved only in your browser.

> **Privacy note:** Fonts and icons load from Google Fonts and cdnjs, and World Direct loads pages from the news sites themselves, starting with CBC News. Those services have their own privacy policies.

---

## 🛠 Tech Stack

| Component | Technology |
| :--- | :--- |
| **Markup** | HTML5 |
| **Styling** | Plain CSS with custom properties (no framework) |
| **Logic** | Vanilla JavaScript (no build step) |
| **Typography** | Google Fonts (*Cinzel*, *Newsreader*, *Inter*) |
| **Icons** | Font Awesome 6.4.0 Free (cdnjs) |
| **Storage** | Browser `localStorage` |

---

## 📁 Repository Structure

```
ArchivesdeCanada/
├── index.html    # Page structure
├── styles.css    # Winter theme, layout, and dark mode
├── script.js     # Translations, outlet list, and app logic
├── README.md     # Project documentation
└── LICENSE       # Open-source license (MIT)
```

---

## 🚀 Quick Start

There is nothing to install or build. Keep `index.html`, `styles.css`, and `script.js` in the same folder.

1. Clone the repository:
   ```bash
   git clone https://github.com/breaultalex44-cmd/ArchivesdeCanada.git
   cd ArchivesdeCanada
   ```
2. Open `index.html` in any modern web browser.

To run it from a local server instead:

```bash
# Python 3
python -m http.server 8000
```

Then go to `http://localhost:8000`.

---

## 📖 Usage Guide

### Searching and filtering

- **Search bar:** Search by outlet name, country, region, or description.
- **Region buttons:** Show outlets from one region at a time.
- **Favourites button:** Show only the outlets you have starred.

### Opening news in World Direct

1. Go to the **World Direct Hub** section, or select ⚡ on any outlet card.
2. Enter a news article URL, or choose a **Global Outlets Quick Launch** button.
3. Select **Execute News** to load the link in the viewer.
4. If the page stays blank or shows an error, select **Open Direct** to open it in a new tab. Many news sites block being displayed inside other pages.

### Exporting and importing favourites

1. Open **Favourites** from the header.
2. Select **Export** to download `archives_de_canada_favourites.json`.
3. On another device, select **Import** and choose that file. Imported outlets are added to any you have already starred.

---

## ⚙️ Customization

### Add a news outlet

Add an entry to the `mediaOutlets` array in `script.js`:

```javascript
{
    id: "your-outlet-id",          // Must be unique
    name: "Outlet Name",
    region: "Canada",              // Must match a name in the REGIONS list
    country: "Canada",
    language: "EN",
    description: "Brief summary of the news outlet's focus.",
    url: "https://example.com/news",
    iconClass: "fa-solid fa-newspaper"
}
```

### Change the colours

Edit the variables at the top of `styles.css`. Light mode is under `:root` and dark mode is under `.dark`.

### Edit a translation

Interface text for each language is in the `i18n` object in `script.js`. Region names are in `regionTranslations`.

---

## 🤝 Contributing

Contributions, issue reports, and outlet suggestions are welcome!

1. Fork the project.
2. Create a feature branch (`git checkout -b feature/NewMediaOutlet`).
3. Commit your changes (`git commit -m 'Add new regional media source'`).
4. Push to the branch (`git push origin feature/NewMediaOutlet`).
5. Open a pull request.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<p align="center">
  <i>Archives de Canada • Preserving bilingual press access and open global journalism.</i>
</p>

