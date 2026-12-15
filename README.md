# Flexbox Cheat Sheet: All Properties with Examples 📋

![Flexbox Cheat Sheet: All Properties with Examples](cover.png)

> All flex container and item properties in one place, what flex: 1 really means and ready recipes for everyday layouts.

📖 Read on the blog: [blog.zimin.dev/flexbox-cheat-sheet-all-properties-with-examples](https://blog.zimin.dev/flexbox-cheat-sheet-all-properties-with-examples/)

▶️ Live demo: [zimindev.github.io/blog-css-flexbox-cheat-sheet](https://zimindev.github.io/blog-css-flexbox-cheat-sheet/)

Hi, friends! Save this page: all of Flexbox in one place, without long theory.

## Container properties

```css
.container {
  display: flex;

  flex-direction: row;          /* row-reverse | column | column-reverse */
  flex-wrap: nowrap;            /* wrap | wrap-reverse */

  justify-content: flex-start;  /* along the main axis:
                                   center | flex-end | space-between |
                                   space-around | space-evenly */

  align-items: stretch;         /* across: flex-start | center |
                                   flex-end | baseline */

  align-content: normal;        /* rows, when there are several */
  gap: 16px;                    /* space between items */
}
```

Remember: with `flex-direction: column` the axes swap, so `justify-content` works vertically.

## Item properties

```css
.item {
  flex-grow: 0;      /* share of the free space */
  flex-shrink: 1;    /* may it shrink */
  flex-basis: auto;  /* starting size */
  align-self: auto;  /* own alignment across */
  order: 0;          /* visual order */
}
```

## The flex shorthand

- `flex: 1` is `1 1 0%`: equal shares, the content size is not counted.
- `flex: auto` is `1 1 auto`: grows from the content size.
- `flex: none` is `0 0 auto`: a fixed size.

## Recipe: perfect centring

```html
<div class="demo-box center">
  <div class="block">Centre</div>
</div>
```

```css
.center {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 160px;
}
```

## Recipe: the last item on the right

```html
<div class="demo-box bar">
  <span class="block">Logo</span>
  <span class="block">Menu</span>
  <span class="block push">Log in</span>
</div>
```

```css
.bar { display: flex; gap: 12px; }
.push { margin-left: auto; }
```

## Recipe: a field and a button

```html
<form class="demo-box search">
  <input type="search" placeholder="Search" aria-label="Search">
  <button type="button">Find</button>
</form>
```

```css
.search { display: flex; gap: 12px; }

.search input {
  flex: 1;
  min-width: 0; /* lets the field shrink on a phone */
}
```

## Recipe: a footer at the bottom

```css
body {
  display: flex;
  flex-direction: column;
  min-height: 100dvh;
}

main { flex: 1; }
```

## Be careful with order

`order` and `row-reverse` change only the picture. The Tab key and screen readers follow the HTML order.

Practice in a game: [Flexbox Froggy](https://flexboxfroggy.com/). Reference: [Flexbox on MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout).

## Code examples

The demo is in `index.html` and `style.css`. All snippets from the article as separate files:

- [01-container-properties.css](examples/01-container-properties.css)
- [02-item-properties.css](examples/02-item-properties.css)
- [03-recipe-perfect-centring.html](examples/03-recipe-perfect-centring.html)
- [04-recipe-perfect-centring.css](examples/04-recipe-perfect-centring.css)
- [05-recipe-the-last-item-on-the-right.html](examples/05-recipe-the-last-item-on-the-right.html)
- [06-recipe-the-last-item-on-the-right.css](examples/06-recipe-the-last-item-on-the-right.css)
- [07-recipe-a-field-and-a-button.html](examples/07-recipe-a-field-and-a-button.html)
- [08-recipe-a-field-and-a-button.css](examples/08-recipe-a-field-and-a-button.css)
- [09-recipe-a-footer-at-the-bottom.css](examples/09-recipe-a-footer-at-the-bottom.css)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
