<p align="center">
    <img src="assets/logo.svg" height="160">
</p>

<h1 align="center">Github Random Dev Quote Api</h1>


# 🎨 Random Dev Quote API (`random-dev-quote-api`)

A lightweight, serverless **Dynamic Developer Quote Card & API** designed for GitHub Profile `README.md` files, portfolios, and websites.

Every time a user visits or refreshes a profile or webpage where this card is embedded, the API dynamically generates a fresh, inspiring programming quote rendered as a crisp SVG image—with **100% custom hex color support** to match any theme.

---

## ✨ Key Features

- **🔄 Auto-Refresh on Every Visit:** Generates a new random developer quote every time the page or GitHub profile is refreshed—no manual commits or GitHub Actions required.
- **🎨 Full Hex Color Customization:** Customize background, card surface, border, quote icon, text, and author colors using simple URL query parameters (e.g., `?bg=0d1117&accent=38bdf8`).
- **⚡ Zero-Maintenance & Serverless:** Built to run effortlessly on free serverless platforms like Vercel or Cloudflare Workers.
- **🖼️ Crisp Vector Output (SVG):** Scales cleanly across all screen sizes and supports both dark and light GitHub themes.

---

## 🚀 How It Works

1. A user embeds the generated API endpoint inside their GitHub `README.md` using standard Markdown image syntax.
2. When someone opens or refreshes that GitHub profile, GitHub requests the SVG from the API endpoint.
3. The server picks a random quote, applies the custom hex colors passed in the URL parameters, and returns a dynamically rendered SVG card.

---

<!-- ## 🤝 Contributing

Contributions are warmly welcome! Whether you want to add new developer quotes, design new card layouts, improve caching headers, or optimize SVG text wrapping, your help makes this project better for everyone.

### Ways You Can Contribute:
- **💬 Add New Quotes:** Expand the quote collection with inspiring, accurate, and well-attributed programming quotes.
- **🎨 Add Themes & Layouts:** Create built-in theme presets or new horizontal/vertical card styles.
- **🛠️ Improve Core Logic:** Enhance SVG rendering, multi-line text wrapping, or API performance.
- **📖 Improve Documentation:** Help make setup and deployment guides clearer for beginners.

### Quick Contribution Steps:
1. **Fork** this repository.
2. Create a new branch (`git checkout -b feature/your-feature-name`).
3. Make your changes and test locally.
4. **Commit** your changes (`git commit -m "feat: add new developer quotes"`).
5. **Push** to your branch (`git push origin feature/your-feature-name`) and open a **Pull Request**. -->


<p align="center">
    <h3>Made with JavaScript
        <img
            src="./assets/javascript-icon.svg"
            alt="TypeScript"
            width="25"
            style="vertical-align: middle;">
    </h3>
</p>