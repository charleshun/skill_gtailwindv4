# Tailwind CSS v4 Upgrade Guide

## Recommended Upgrade Path
The recommended way to upgrade a Tailwind CSS v3 project to v4 is to use the official automated migration tool. Run the following command in your project root:

```bash
npx @tailwindcss/upgrade
```

This CLI tool automatically performs several key tasks:
- **Dependency Update:** Upgrades `tailwindcss` and related packages to v4.
- **Directive Migration:** Updates your CSS files to use the new v4 directives.
- **Configuration Migration:** Attempts to move your `tailwind.config.js` settings directly into your CSS using the `@theme` block.

## Main Change to Global CSS File
The most significant change to your global CSS file is the replacement of the v3 `@tailwind` directives with a single `@import` statement.

### Before (v3)
In Tailwind v3, you typically had these three directives:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### After (v4)
In Tailwind v4, these are replaced by a single import:
```css
@import "tailwindcss";
```

Additionally, any custom theme configurations that were previously in `tailwind.config.js` are now ideally defined within an `@theme` block directly in your CSS:

```css
@theme {
  --color-brand: #3b82f6;
  --font-display: "Satoshi", "sans-serif";
}
```
