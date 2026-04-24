---
name: tailwindv4
description: Assistant for implementing and upgrading to Tailwind CSS v4. Use this skill when the user wants to migrate from Tailwind v3, configure a new v4 project, or use v4-specific features like CSS-first configuration, the `@theme` block, and new directives like `@utility` and `@plugin`.
---

# Tailwind CSS v4

Tailwind CSS v4 features a new high-performance engine (Lightning CSS) and a CSS-first configuration model.

## Core Directives
- `@import "tailwindcss";`: Replaces the v3 `@tailwind base; @tailwind components; @tailwind utilities;` directives.
- `@theme { ... }`: The primary way to define your theme variables and design tokens.
- `@utility <name> { ... }`: Define custom utility classes that support variants.
- `@plugin "<path or name>";`: Register plugins directly in CSS.
- `@config "<path>";`: Reference a legacy `tailwind.config.js` if necessary.

## Migration Path from v3 to v4

### Automated Migration
The recommended way to upgrade is using the CLI tool:
```bash
npx @tailwindcss/upgrade
```
This tool handles:
- Updating dependencies (`tailwindcss`, `@tailwindcss/postcss`, etc.).
- Converting `@tailwind` directives to `@import`.
- Moving `tailwind.config.js` theme configurations into `@theme` blocks.

### Manual Migration Steps
1. **Update Dependencies:**
   Install the v4 packages (e.g., `tailwindcss`, `@tailwindcss/postcss`).
2. **Update Entry CSS:**
   Replace old directives with `@import "tailwindcss";`.
3. **Migrate Config to CSS:**
   Instead of `tailwind.config.js`, use the `@theme` block in your CSS:
   ```css
   @theme {
     --font-display: "Satoshi", "sans-serif";
     --color-brand: #3b82f6;
   }
   ```
   Tailwind v4 automatically maps these variables to utilities like `font-display` and `text-brand`.

## Defining Custom Utilities
Use the `@utility` directive for classes that need to support variants (hover, focus, etc.):
```css
@utility custom-shadow {
  box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1);
}
```

## Troubleshooting
- **Node Version:** Requires Node.js 20+.
- **Browser Support:** Targeted at modern browsers (Safari 16.4+, Chrome 111+, Firefox 128+).
- **Deprecated Config:** Many v3 options like `corePlugins` or `separator` are no longer needed or supported in the JS config when used with v4.
