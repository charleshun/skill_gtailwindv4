# Creating a custom 'tab-size-4' utility in Tailwind v4

In Tailwind CSS v4, the new high-performance engine and CSS-first configuration make it simple to define custom utilities that automatically support variants like `hover`, `focus`, and responsive breakpoints.

### 1. Define the utility with `@utility`
To create the `tab-size-4` utility, add the `@utility` directive to your CSS entry point (e.g., `app.css`):

```css
@import "tailwindcss";

@utility tab-size-4 {
  tab-size: 4;
}
```

By using the `@utility` directive, Tailwind v4 handles the generation of all necessary variant classes for you.

### 2. Use the utility with variants
Once defined, you can use `tab-size-4` in your HTML just like any other Tailwind class. All standard variants will work out of the box:

```html
<!-- Base utility -->
<pre class="tab-size-4">
  This uses a tab-size of 4.
</pre>

<!-- Using with the 'hover' variant -->
<pre class="tab-size-4 hover:tab-size-2">
  Tab-size is 4, but changes to 2 on hover.
</pre>

<!-- Using with a responsive variant -->
<pre class="tab-size-2 md:tab-size-4">
  Tab-size is 2 on mobile, and 4 on medium screens and up.
</pre>
```

### Key Benefits in v4
- **CSS-First:** No need to touch a `tailwind.config.js` file for simple utilities.
- **Automatic Variants:** The `@utility` directive automatically registers all standard Tailwind variants (hover, focus, dark mode, responsive, etc.).
- **Performance:** Powered by Lightning CSS, the generation is extremely fast and efficient.
