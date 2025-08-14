# Tailwind CSS v4 + Webpack + PostCSS

A minimal development setup for **Tailwind CSS v4** with **Webpack** and **PostCSS**, supporting:
- Separate CSS output
- Minified production builds
- HTML auto-reload during development

---

## 🚀 Features
- **Tailwind CSS v4** with `@tailwindcss/postcss`
- **PostCSS** processing
- **Webpack** bundling
- **MiniCssExtractPlugin** for separate CSS file
- **CssMinimizerPlugin** + **TerserPlugin** for production minification
- **HtmlWebpackPlugin** for HTML template handling
- **webpack-dev-server** with live reload

---

## 📦 Installation

```bash
npm install
```

---

## 📂 Project Structure

```
project/
├── src/
│   ├── index.js        # JS entry file
│   ├── styles.css      # Tailwind CSS entry
│   └── index.html      # HTML template
├── postcss.config.js   # PostCSS configuration
├── webpack.config.js   # Webpack configuration
├── package.json
└── dist/               # Build output (auto-generated)
```

---

## 🛠 Usage

### Development (with live reload)
```bash
npm run serve
```
- Runs `webpack-dev-server`  
- Auto reloads on HTML/JS changes  
- Injects updated CSS without full page refresh  

### Watch mode (no dev server)
```bash
npm start
```

### Production build (minified)
```bash
npm run build
```
- Outputs hashed, minified JS & CSS in `dist/`

---

## 🎨 Adding Tailwind CSS
Edit `src/styles.css`:
```css
@import "tailwindcss";
```
Then use Tailwind classes directly in your HTML and JS-rendered markup.

---

## 🔧 Customizing Tailwind
Tailwind v4 supports **CSS-first configuration**. You can customize themes directly in your CSS:
```css
@import "tailwindcss";

@theme {
  --color-brand: #1e40af;
}
```

---

## 📄 License
[MIT](LICENSE)
