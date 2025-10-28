# TrendyMake Shopify Theme

A minimal Shopify Liquid theme ready for upload.

## 📦 How to Package & Upload

### Option 1: Manual ZIP (Easiest)
1. Download this entire folder to your computer
2. Select all the theme folders (`assets`, `config`, `layout`, `locales`, `sections`, `snippets`, `templates`)
3. Right-click → "Compress" or "Send to > Compressed (zipped) folder"
4. Name it `trendymake-theme.zip`
5. Go to Shopify Admin → Online Store → Themes → Add theme → Upload ZIP file
6. Upload your `trendymake-theme.zip`

### Option 2: Command Line (if you have Shopify CLI)
```bash
# Install Shopify CLI
npm install -g @shopify/cli @shopify/theme

# Package the theme
shopify theme package

# Upload directly (or use the generated .zip in Admin)
shopify theme push
```

## 📁 Theme Structure

```
├── assets/          # CSS, JS, images
├── config/          # Theme settings
├── layout/          # Base templates
├── locales/         # Translations
├── sections/        # Reusable sections
├── snippets/        # Reusable components
└── templates/       # Page templates
```

## ✨ Features

- Clean, minimal design
- Responsive layout
- Product pages with cart functionality
- Collection pages
- Featured collection section
- Newsletter signup
- Customizable colors & fonts via theme settings

## 🎨 Customize

After uploading:
1. Go to Online Store → Themes → Customize
2. Edit colors, fonts, and content in the theme editor
3. Add your products and collections
4. Publish when ready

## 📝 Requirements

- Shopify store (any plan)
- Products & collections (optional)

---

**Note:** This is a minimal theme. For advanced features, consider using Shopify's Dawn theme as a base or hire a Shopify developer.
