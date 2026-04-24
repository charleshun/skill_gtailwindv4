# Creating a Custom 'tab-size-4' Utility in Tailwind CSS v4

In Tailwind CSS v4, the configuration has moved to a CSS-first approach. You can create custom utilities using the `@utility` directive directly in your CSS file.

### 1. Define the Utility
To create a `tab-size-4` utility, add the following to your main CSS file (e.g., `app.css`):

```css
@theme {
  /* You can also define theme variables here if needed */
}

@utility tab-size-4 {
  tab-size: 4;
}
```

### 2. Using with Variants
In Tailwind v4, any utility defined with the `@utility` directive **automatically supports all variants**, including `hover`, `focus`, and responsive breakpoints (like `md:` or `lg:`).

You don't need any additional configuration to enable variants.

**Example Usage in HTML:**
```html
<!-- The tab-size-4 utility will only apply when the element is hovered -->
<pre class="hover:tab-size-4">
    This code block will have a tab size of 4 on hover.
</pre>
```

### 3. Alternative: Functional Utility (Recommended)
If you want to support multiple tab sizes (like `tab-size-2`, `tab-size-4`, etc.), you can create a functional utility using the `*` wildcard:

```css
@utility tab-size-* {
  tab-size: --value(integer);
}
```

This allows you to use any integer value in your HTML:
```html
<pre class="tab-size-2 hover:tab-size-8">
    Dynamic tab sizes with variants!
</pre>
```
