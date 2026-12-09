<p align="center">
  <img src="docs/banner.png" alt="zomatoClone – a responsive clone of a food-delivery homepage" width="100%" />
</p>

<h1 align="center">🍽️ zomatoClone</h1>

<p align="center">
  A front-end clone of the Zomato homepage, built with plain <b>HTML</b>, <b>CSS</b> and <b>JavaScript</b> to practise real-world layouts.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript" />
</p>

> This is a learning project. It isn't affiliated with or endorsed by Zomato; the brand name and images belong to their owners.

---

## ✨ Sections

- 🏙️ **Hero** – full-width background image, logo, tagline and a combined **location + restaurant / cuisine / dish search bar**
- 🛵 **Service cards** – *Order Online*, *Dining* and *Nightlife and Clubs*
- 📚 **Collections** – curated restaurant lists shown as image cards
- 📍 **Popular localities** – a grid of Pune neighbourhoods (Baner, Hinjewadi, Pimple Saudagar, Warje and more)
- 📱 **Get the app** – app promo section with store badges
- ➕ **Explore options** – accordions for *Top restaurant chains*, *Cities we deliver to* and *Popular cuisines near me*, with an animated arrow icon
- 🔗 **Footer** – multi-column links (About Zomato, Zomaverse, For Restaurants, For Enterprises, Learn more) and social icons

## 🛠️ Tech Stack

| Area      | Technology |
| --------- | ---------- |
| Markup    | Semantic HTML5 |
| Styling   | CSS3 – Flexbox and Grid, one stylesheet per section |
| Behaviour | Vanilla JavaScript (accordion toggle) |
| Icons     | [Feather Icons](https://feathericons.com/) |

## 📂 Project Structure

```
zomatoClone/
├── index.html
├── images/                  # favicon, logo, flag
├── scripts/
│   ├── index.js
│   └── accordion.js         # expand/collapse + icon animation
└── styles/
    ├── index.css            # fonts and global styles
    ├── main.css
    ├── top.css              # hero
    ├── nav.css
    ├── options.css          # service cards
    ├── collections.css
    ├── localities.css
    ├── app-section.css
    ├── explore-options.css  # accordions
    └── footer.css
```

## 🚀 Getting Started

No build tools needed.

```bash
git clone https://github.com/pranit9604/zomatoClone.git
cd zomatoClone
```

Then open `index.html` in your browser, or serve the folder with the VS Code **Live Server** extension.
Most images load from Zomato's public CDN, so you need an internet connection to see them.

## 📚 What I Practised

- Breaking a large page into small, section-based stylesheets
- Building responsive card grids with Flexbox and CSS Grid
- Writing a reusable accordion with plain JavaScript
- Matching spacing, typography and colours from a real production site

## 👤 Author

**Pranit Kakan** – [@pranit9604](https://github.com/pranit9604)

If you like this project, please give it a ⭐!
