# Styling

All price displays come with a ready-made design. You can adjust it with a few clicks, change details with your own CSS, or replace the design entirely. This page covers all three.

The same HTML and the same stylesheet are used everywhere: in the Gutenberg blocks, the `[whmcs]` shortcode and the Elementor widgets (since 2.10.1 the widgets render through the blocks). CSS you write once works in all of them.

---

## 1. Without code: block and widget settings

**Gutenberg blocks** (Product Price and Domain Price) support:

| Setting | Where in the block sidebar |
|---|---|
| Text and background colour | **Styles → Color** |
| Margin and padding | **Styles → Dimensions** |
| Wide and full width | Toolbar → **Align** |
| Your own CSS class | **Advanced → Additional CSS class(es)** |

A text colour chosen here is applied to the whole display, including table cells and card text. Tables and cards keep their own white background, so if you pick a light text colour, pick a matching background too or restyle the cards (see the dark cards example below).

**Elementor widgets** have the usual **Advanced** tab (margin, padding, background, border, and **CSS Classes**). Those settings apply to the widget's wrapper.

---

## 2. Your own CSS

### Where to put it

| Your setup | Where |
|---|---|
| Block theme (e.g. Twenty Twenty-Five) | **Appearance → Editor → Styles → ⋮ → Additional CSS** |
| Classic theme | **Appearance → Customize → Additional CSS** |
| Child theme | Its `style.css` |
| Elementor Pro | **Site Settings → Custom CSS**, or the widget's **Advanced → Custom CSS** |

### Scope your rules

Every display is wrapped in an element you can target:

| Output | Wrapper classes |
|---|---|
| Product, table style | `.whmcs-product-display .whmcs-product-display--table` |
| Product, cards style | `.whmcs-product-display .whmcs-product-display--cards` |
| Product, pricing grid style | `.whmcs-product-display .whmcs-product-display--grid` |
| Domain, table style | `.whmcs-domain-display .whmcs-domain-display--table` |
| Domain, badge style | `.whmcs-domain-display .whmcs-domain-display--badge` |
| Domain, inline style | `.whmcs-domain-display .whmcs-domain-display--inline` |

Blocks also get `wp-block-whmcs-price-product` or `wp-block-whmcs-price-domain`, plus any class you add under **Advanced → Additional CSS class(es)**.

Start your selectors with the wrapper. That makes them more specific than the plugin's own rules, so they win no matter which stylesheet loads first:

```css
/* Every product display on the site */
.whmcs-product-display .whmcs-product-card { border-radius: 4px; }

/* Only blocks you gave the class "pricing-dark" */
.pricing-dark .whmcs-product-card { background: #111827; }
```

To style **one shortcode** differently, put it in a Group block (or a `<div>`) with your own class and target that class.

---

## 3. HTML reference

The examples below show the HTML for each style, with sample prices. Attributes that only matter to screen readers are shortened.

### Product: table

```html
<div class="whmcs-product-display whmcs-product-display--table">
  <table class="whmcs-product-table">
    <thead>
      <tr><th scope="col">Name</th><th scope="col">Price</th><th scope="col">Setup Fee</th></tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">Web Hosting</th>
        <td>990.00 kr</td>
        <td>100.00 kr</td>
      </tr>
    </tbody>
  </table>
</div>
```

The product name is the row header (`<th scope="row">`), so style rows with `tbody th` as well as `td`.

### Product: cards

```html
<div class="whmcs-product-display whmcs-product-display--cards">
  <div class="whmcs-product-cards">
    <article class="whmcs-product-card" aria-labelledby="…">
      <div class="whmcs-product-card__name">
        <h3 class="whmcs-product-card__title">Web Hosting</h3>
      </div>
      <div class="whmcs-product-card__setupfee">
        <span class="whmcs-product-card__setupfee-label">Setup Fee:</span>
        <span class="whmcs-product-card__setupfee-value">100.00 kr</span>
      </div>
      <div class="whmcs-product-card__description">
        <p class="whmcs-product-card__description">10 GB SSD</p>
      </div>
      <div class="whmcs-product-card__price">
        <span class="whmcs-product-card__price-value">990.00 kr</span>
      </div>
    </article>
    <!-- one <article> per product -->
  </div>
</div>
```

Each field has its own `<div class="whmcs-product-card__{field}">` wrapper, in the order chosen under **Display Columns** (the setup fee always comes before the description). The title is an `<h3>` by default; see [Accessibility](Accessibility) to change the level.

### Product: pricing grid

```html
<div class="whmcs-product-display whmcs-product-display--grid">
  <div class="whmcs-product-grid">
    <div class="whmcs-product-grid-item" role="group" aria-label="Web Hosting">
      <div class="whmcs-product-grid-item__field">
        <span class="whmcs-product-grid-item__label">Name</span>
        <span class="whmcs-product-grid-item__value">Web Hosting</span>
      </div>
      <div class="whmcs-product-grid-item__field">
        <span class="whmcs-product-grid-item__label">Price</span>
        <span class="whmcs-product-grid-item__value">990.00 kr</span>
      </div>
    </div>
  </div>
</div>
```

### Price with per-period breakdown

With **Per-Period Breakdown** on, a price becomes two parts:

```html
<span class="whmcs-price-full">990.00 kr<span aria-hidden="true">/yr</span><span class="whmcs-price-sr"> per year</span></span>
<span class="whmcs-price-per"><span class="whmcs-price-sr">equivalent to </span>82.50 kr<span aria-hidden="true">/mo</span><span class="whmcs-price-sr"> per month</span></span>
```

Both parts are `display: block` by default, so the breakdown sits on its own line. In domain tables they are inline.

### Billing period switcher

With the [Billing Period Switcher](Billing-Period-Switcher) on, the cards or grid are wrapped like this:

```html
<div class="whmcs-cycle-switch" data-whmcs-selected="1y" …>
  <fieldset class="whmcs-cycle-toggle">
    <legend class="whmcs-price-sr">Billing period</legend>
    <label class="whmcs-cycle-toggle__option">
      <input type="radio" class="whmcs-cycle-toggle__input" value="1m">
      <span class="whmcs-cycle-toggle__label">Monthly</span>
    </label>
    <label class="whmcs-cycle-toggle__option">
      <input type="radio" class="whmcs-cycle-toggle__input" value="1y" checked>
      <span class="whmcs-cycle-toggle__label">Annually</span>
    </label>
  </fieldset>
  <p class="whmcs-price-sr" aria-live="polite"></p>
  <div class="whmcs-product-cards">
    … <span class="whmcs-price-cycle" data-whmcs-cycle="1m">99.00 kr</span>
      <span class="whmcs-price-cycle" data-whmcs-cycle="1y">990.00 kr</span> …
  </div>
</div>
```

### Domain: table

One transaction type gives a single highlighted price:

```html
<div class="whmcs-domain-display whmcs-domain-display--table">
  <div class="whmcs-price">129.00 kr</div>
</div>
```

**Show all transaction types** gives a table:

```html
<div class="whmcs-domain-display whmcs-domain-display--table">
  <table class="whmcs-domain-table">
    <thead><tr><th scope="col">Register</th><th scope="col">Renew</th><th scope="col">Transfer</th></tr></thead>
    <tbody><tr><td>129.00 kr</td><td>149.00 kr</td><td>129.00 kr</td></tr></tbody>
  </table>
</div>
```

An empty TLD shows every TLD in a table inside `<div class="whmcs-domain-all">`.

### Domain: badge

```html
<!-- One transaction type -->
<div class="whmcs-domain-badge whmcs-domain-badge--single">
  <span class="whmcs-domain-badge__tld">.se</span>
  <span class="whmcs-domain-badge__label">Register</span>
  <span class="whmcs-domain-badge__price">129.00 kr</span>
</div>

<!-- All transaction types -->
<div class="whmcs-domain-badges" role="list" aria-label=".se domain prices">
  <div class="whmcs-domain-badges__tld" aria-hidden="true">.se</div>
  <div class="whmcs-domain-badge" role="listitem">
    <span class="whmcs-domain-badge__label">Register</span>
    <span class="whmcs-domain-badge__price">129.00 kr</span>
  </div>
  <!-- Renew, Transfer -->
</div>
```

### Domain: inline

```html
<!-- One transaction type -->
<span class="whmcs-domain-inline whmcs-domain-inline--single"><strong>.se</strong> — 129.00 kr</span>

<!-- All transaction types -->
<div class="whmcs-domain-inline">
  <strong class="whmcs-domain-inline__tld">.se</strong>
  <span class="whmcs-domain-inline__item">Register: <strong>129.00 kr</strong></span>
  <!-- Renew, Transfer -->
</div>
```

Inline text and badge headings follow your theme's text colour.

### Shared elements

| Class | Element |
|---|---|
| `.whmcs-price-unavailable` | "Pricing unavailable" shown when WHMCS can't be reached |
| `.whmcs-price-unavailable.whmcs-price-fallback` | Your **Fallback Price** text (Settings → Advanced) |
| `.whmcs-price-promo` | The promo code notice below a display (Settings → Notifications) |
| `.whmcs-price-sr` | Text for screen readers only. Never make it visible. |

---

## 4. Examples

Copy any of these into your Additional CSS and change the values.

### Your brand colour

The default accent is a blue-purple gradient (`#4c5fd5` → `#764ba2`). Replace it everywhere:

```css
/* Table headers */
.whmcs-product-display .whmcs-product-table thead,
.whmcs-domain-display .whmcs-domain-table thead {
	background: #0f766e;
}

/* Card price: the default is gradient text, so reset the text fill too */
.whmcs-product-display .whmcs-product-card__price-value {
	background: none;
	-webkit-text-fill-color: currentColor;
	color: #0f766e;
}

/* Card hover border */
.whmcs-product-display .whmcs-product-card:hover {
	border-color: #0f766e;
}

/* Domain badges and the single domain price */
.whmcs-domain-display .whmcs-domain-badge {
	background: #0f766e;
}
.whmcs-domain-display .whmcs-price {
	color: #0f766e;
	border-color: #0f766e;
}

/* Billing period switcher */
.whmcs-cycle-toggle__input:checked + .whmcs-cycle-toggle__label {
	background: #0f766e;
}
.whmcs-cycle-toggle__input:focus-visible + .whmcs-cycle-toggle__label {
	outline-color: #0f766e;
}
```

Check that white text on your colour still has a contrast of at least 4.5:1 (for example with the [WebAIM contrast checker](https://webaim.org/resources/contrastchecker/)).

### Dark cards

```css
.whmcs-product-display .whmcs-product-card {
	background: #111827;
	color: #f9fafb;
	box-shadow: none;
	border-color: #374151;
}
.whmcs-product-display .whmcs-product-card__title {
	color: #f9fafb;
}
.whmcs-product-display .whmcs-product-card__description {
	color: #d1d5db;
}
/* The breakdown colour is set with !important, and in cards also as text fill */
.whmcs-product-display .whmcs-product-card__price-value .whmcs-price-per {
	color: #d1d5db !important;
	-webkit-text-fill-color: #d1d5db !important;
}
.whmcs-product-display .whmcs-product-card__price-value {
	background: none;
	-webkit-text-fill-color: currentColor;
	color: #a5b4fc;
}
```

### Highlight one plan

Make the middle card stand out and add a label:

```css
.whmcs-product-display .whmcs-product-card:nth-child(2) {
	border-color: #4c5fd5;
	transform: scale(1.04);
	position: relative;
}
.whmcs-product-display .whmcs-product-card:nth-child(2)::before {
	content: "Most popular";
	position: absolute;
	top: -12px;
	left: 50%;
	transform: translateX(-50%);
	padding: 2px 12px;
	border-radius: 999px;
	background: #4c5fd5;
	color: #fff;
	font-size: 12px;
	font-weight: 700;
	white-space: nowrap;
}
```

Text added with `::before` isn't reliably announced by screen readers. If the label matters, put it in the product name or description in WHMCS instead.

### Fixed number of columns

Cards fill the row automatically (at least 280 px each). For exactly three columns on wide screens:

```css
@media (min-width: 900px) {
	.whmcs-product-display .whmcs-product-cards {
		grid-template-columns: repeat(3, 1fr);
	}
}
```

The pricing grid uses `.whmcs-product-grid` the same way.

### Plain table

Remove the shadow, rounded corners and gradient header to blend in with the theme:

```css
.whmcs-product-display .whmcs-product-table {
	box-shadow: none;
	border-radius: 0;
	background: transparent;
	color: inherit;
}
.whmcs-product-display .whmcs-product-table thead {
	background: none;
	color: inherit;
	border-bottom: 2px solid currentColor;
}
.whmcs-product-display .whmcs-product-table tbody th {
	color: inherit;
}
```

### Breakdown on the same line

```css
.whmcs-product-display .whmcs-price-full,
.whmcs-product-display .whmcs-price-per {
	display: inline;
}
.whmcs-product-display .whmcs-price-per {
	margin-left: 0.4em;
}
```

### Square switcher

```css
.whmcs-cycle-toggle {
	border-radius: 6px;
	margin-left: 0; /* left-aligned instead of centred */
}
.whmcs-cycle-toggle__label {
	border-radius: 4px;
}
```

### Hide the setup fee label in cards

```css
.whmcs-product-display .whmcs-product-card__setupfee-label {
	display: none;
}
```

---

## 5. Replace the design entirely

To start from scratch, turn off the default stylesheets. Add this to your theme's `functions.php` or a small plugin:

```php
add_filter( 'whmcs_price_load_default_styles', '__return_false' );
```

This removes the default CSS from blocks, shortcodes and Elementor widgets, on the site and in the editors (since 2.10.1). The HTML stays the same, so every class on this page is still there to style.

Two rules in the default stylesheet are needed for things to work, so copy them into your own CSS:

```css
/* Screen-reader-only text, e.g. "per month" behind "/mo" */
.whmcs-price-sr {
	border: 0;
	clip: rect(1px, 1px, 1px, 1px);
	clip-path: inset(50%);
	height: 1px;
	margin: -1px;
	overflow: hidden;
	padding: 0;
	position: absolute !important;
	width: 1px;
	word-wrap: normal !important;
}

/* Billing period switcher: show only the selected cycle */
.whmcs-cycle-toggle[hidden] { display: none; }
.whmcs-cycle-switch[data-whmcs-selected="1m"] [data-whmcs-cycle]:not([data-whmcs-cycle="1m"]),
.whmcs-cycle-switch[data-whmcs-selected="3m"] [data-whmcs-cycle]:not([data-whmcs-cycle="3m"]),
.whmcs-cycle-switch[data-whmcs-selected="6m"] [data-whmcs-cycle]:not([data-whmcs-cycle="6m"]),
.whmcs-cycle-switch[data-whmcs-selected="1y"] [data-whmcs-cycle]:not([data-whmcs-cycle="1y"]),
.whmcs-cycle-switch[data-whmcs-selected="2y"] [data-whmcs-cycle]:not([data-whmcs-cycle="2y"]),
.whmcs-cycle-switch[data-whmcs-selected="3y"] [data-whmcs-cycle]:not([data-whmcs-cycle="3y"]) {
	display: none;
}
```

Without the first rule, screen-reader text such as "per year" shows up on the page. Without the second, all billing cycles show at once.

---

## Things to know

- **Gradient price text.** The card price uses `background-clip: text` with a transparent text fill. To give it a plain colour, set `background: none` and `-webkit-text-fill-color: currentColor` as well as `color`.
- **`!important` on the breakdown.** `.whmcs-price-per` sets its font size, weight and colour with `!important` so the gradient doesn't leak into it. Use `!important` when you override them. In cards, also set `-webkit-text-fill-color` to the same colour (see the dark cards example).
- **Don't change `display` on `.whmcs-price-cycle` with `!important`.** The switcher hides cycles with `display: none`. An `!important` display rule shows all cycles at once.
- **Keep the switcher's radio buttons.** They are hidden visually but still focusable. Style `.whmcs-cycle-toggle__label`, not the inputs, and keep a visible focus style (`:focus-visible + .whmcs-cycle-toggle__label`).
- **Contrast.** Keep at least 4.5:1 between text and background, also for the muted breakdown text and labels.
- **Motion.** Hover effects are turned off for visitors who prefer reduced motion. If you add animations, wrap them in `@media (prefers-reduced-motion: no-preference) { … }`.
- **Editor preview.** Your Additional CSS also shows in the block editor in block themes. In classic themes, add it as an editor style if you want the editor to match.

See also: [Accessibility](Accessibility), [Billing Period Switcher](Billing-Period-Switcher), [Product Pricing](Product-Pricing), [Domain Pricing](Domain-Pricing).
