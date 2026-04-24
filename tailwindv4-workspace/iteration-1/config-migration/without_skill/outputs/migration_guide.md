# Migrating Custom Colors to Tailwind CSS v4

In Tailwind CSS v4, the configuration has shifted from JavaScript-based `tailwind.config.js` to a **CSS-first** approach. Customizations are now defined using standard CSS variables within a `@theme` block in your main CSS entry file.

## Before (Tailwind v3)
In Tailwind v3, you would define your custom primary color in `tailwind.config.js`:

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

## After (Tailwind v4)
In Tailwind v4, you define the custom color directly in your CSS file using the `@theme` directive.

### 1. Update your CSS file
Add the following to your main CSS file (e.g., `app.css` or `globals.css`):

```css
@import "tailwindcss";

@theme {
  --color-primary: #123456;
}
```

### 2. How it works
- **Automatic Utility Generation:** Tailwind v4 automatically detects any variable starting with `--color-` inside the `@theme` block and generates the corresponding utility classes like `bg-primary`, `text-primary`, and `border-primary`.
- **Naming Convention:** The part of the variable name after `--color-` becomes the utility suffix. For example, `--color-brand-blue` would generate `bg-brand-blue`.
- **Standard CSS:** These are standard CSS variables, meaning you can also use them in your own custom CSS via `var(--color-primary)`.

### 3. Usage in HTML
The usage remains identical to previous versions:

```html
<div class="bg-primary text-white">
  This div uses the custom primary color #123456.
</div>
```

## Benefits of the New Approach
- **No JS Config:** You can often eliminate `tailwind.config.js` entirely, keeping your styling configuration where your styles live.
- **Better Performance:** CSS variables are native to the browser, leading to faster build times and better integration with browser dev tools.
- **Native Theming:** You can easily override these variables in different contexts (like dark mode or tenant-specific themes) using standard CSS selectors.
