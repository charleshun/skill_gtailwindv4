# Upgrading from Tailwind CSS v3 to v4

Tailwind CSS v4 introduces a "CSS-first" configuration model, significantly simplifying the project structure by moving most configurations from JavaScript to your global CSS file.

## 1. The Recommended Way to Upgrade

The most efficient and recommended way to upgrade is using the official automated migration tool. This tool handles the majority of the heavy lifting, including converting your existing `tailwind.config.js` into the new CSS-based `@theme` format and updating your CSS directives.

Run the following command in your project root:

```bash
npx @tailwindcss/upgrade
```

This command will:
- Update your dependencies (e.g., `tailwindcss`, `postcss`, `autoprefixer`).
- Migrate your `tailwind.config.js` settings into your CSS.
- Replace legacy `@tailwind` directives with the new `@import "tailwindcss";`.

---

## 2. The Main Change to Your Global CSS File

The most significant change in v4 is the shift from directive-based configuration to a **CSS-first configuration**.

### A. New Import Syntax
In v3, you used three separate `@tailwind` directives. In v4, these are replaced by a single `@import` statement.

**Before (v3):**
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

**After (v4):**
```css
@import "tailwindcss";
```

### B. The `@theme` Block
Instead of a `tailwind.config.js` file, you now define your theme (colors, spacing, fonts, etc.) directly in your CSS using the `@theme` block. Any CSS variable defined within this block is automatically made available as a Tailwind utility.

**Example of Configuration in v4 CSS:**
```css
@import "tailwindcss";

@theme {
  /* Adding a custom color */
  --color-brand: #3b82f6;
  --color-brand-dark: #1d4ed8;

  /* Customizing the spacing scale */
  --spacing-13: 3.25rem;

  /* Overriding default fonts */
  --font-sans: "Inter", ui-sans-serif, system-ui;
}
```

### C. Automatic Utility Generation
Tailwind v4 maps these CSS variables to utilities automatically. For example, defining `--color-brand` instantly generates:
- `bg-brand`
- `text-brand`
- `border-brand`
- `outline-brand`, and more.

### D. Layer Support
While the core structure changes, you still use `@layer` for organizing custom styles, but it is now fully compatible with native CSS cascade layers.

```css
@layer components {
  .btn-primary {
    @apply bg-brand text-white px-4 py-2 rounded;
  }
}
```

## Summary of Benefits
- **Performance:** Powered by the new Oxide engine, v4 is up to 10x faster.
- **Zero Configuration:** Most projects can completely remove `tailwind.config.js`.
- **Modern CSS Integration:** Leverages native CSS variables and cascade layers, making the development experience feel more standard.
