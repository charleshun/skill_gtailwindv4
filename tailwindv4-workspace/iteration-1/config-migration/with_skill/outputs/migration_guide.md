# Migrating Custom Colors to Tailwind v4

In Tailwind CSS v4, the configuration has shifted from a JavaScript-based `tailwind.config.js` to a **CSS-first configuration** model. Instead of defining your theme in a JS object, you now use the `@theme` block directly in your CSS.

## Comparison

### Tailwind v3 (Legacy JS Config)
In `tailwind.config.js`, you would typically extend the theme like this:

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#123456',
      },
    },
  },
}
```

### Tailwind v4 (New CSS Config)
In Tailwind v4, you define the color as a CSS variable inside a `@theme` block in your main CSS file:

```css
/* app.css */
@import "tailwindcss";

@theme {
  --color-primary: #123456;
}
```

## Key Benefits
1.  **Automatic Utility Generation**: By defining `--color-primary`, Tailwind automatically creates utilities like `bg-primary`, `text-primary`, `border-primary`, and `ring-primary`.
2.  **CSS Variables**: Your theme tokens are now standard CSS variables, making them easier to use in plain CSS or with other tools.
3.  **No JS Boilerplate**: You no longer need a separate configuration file for basic theme extensions.

## Implementation Steps
1.  Open your main CSS entry point.
2.  Ensure you have `@import "tailwindcss";` at the top.
3.  Add the `@theme` block.
4.  Define your custom color using the `--color-<name>` naming convention.
