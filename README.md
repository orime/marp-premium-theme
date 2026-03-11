# Marp Premium Theme 🎨✨

A beautiful, highly-optimized, and premium custom theme for **Marp** presentations, focusing on modern web aesthetics, glassmorphism, and custom grid layouts.

## 🌟 Key Features

- **Modern Typography**: Smooth sans-serif fonts (Inter/SF Pro) with refined hierarchy and spacing.
- **Glassmorphism**: Built-in support for frosted glass effects using the `.glass` CSS class.
- **Grid System**: Easy two-column layout utility with `.grid` class.
- **Enhanced Dark Mode**: Not just inverted colors—an immersive dark aesthetic with blue-purple lighting effects (`<!-- _class: invert -->`).
- **Premium Code Blocks**: Shadowed, bordered code blocks with syntax highlighting tweaks.

## 🚀 Quick Start

1. **Install dependencies**:
   ```bash
   pnpm install
   ```
2. **Preview your slides live** (hot-reloading):
   ```bash
   pnpm run watch
   ```
   > Keep your browser open to preview changes instantly in `example/slides.md`.

3. **Build to HTML**:
   ```bash
   pnpm run build
   ```

4. **Export to PDF**:
   ```bash
   pnpm run pdf
   ```

## 🪄 How to use the utilities in Markdown

You can utilize the powerful custom classes directly in your Marp markdown:

```markdown
<!-- _class: invert -->
# Deep dark slide mode here

<div class="grid">
  <div>
    Text on the left side
  </div>
  <div class="glass">
    Frosted glass container on the right side
  </div>
</div>
```

## 🛠 File Structure

- `/theme/premium.css`: The engine of this theme, holding all the custom CSS design tokens.
- `/example/slides.md`: A playground and example presentation using this theme.
- `/dist/`: Where your compiled HTML / PDF will be stored.

## 🤝 Open Source
MIT License. Feel free to use it for your presentations and customize the colors!
