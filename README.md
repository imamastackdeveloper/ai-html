# MERN Bootcamp — Week 1 Technical Assignment
## HTML Layout Structure

---

## 🧱 Layout 1 — Survey Form
**File:** `survey-form.html`

### How I Built It

I wrapped everything inside a `<form id="survey-form">` tag. Each input field was placed inside a `<div class="form-group">` to keep things organized and easy to style later.

**Fields I used:**
- `<input type="text">` — for the Name field (with `required`)
- `<input type="email">` — for the Email field (with `required`)
- `<input type="number">` — for Age, with `min="1"` and `max="120"`
- `<select id="dropdown">` — dropdown for current role (Student, Developer, etc.)
- `<input type="radio">` — three radio buttons for recommending freeCodeCamp (Definitely / Maybe / Not sure), all sharing the same `name="recommend"` so only one can be selected at a time
- `<select id="like">` — second dropdown for what the user likes most in FCC
- `<input type="checkbox">` — five checkboxes for improvement suggestions, each with its own `id` and matching `<label for="">`
- `<textarea>` — for open-ended comments, set to 5 rows
- `<input type="submit">` — submit button

**Key things I made sure to do:**
- Every `<input>` has an `id` that matches its `<label for="">` for proper accessibility
- Radio buttons all share `name="recommend"` so they work as a group
- Checkboxes all share `name="improve"` but each has a unique `value`
- Used `required` on Name, Email, and Age fields

---

## 🛍️ Layout 2 — Timeless Watches Product Page
**File:** `product-page.html`

### How I Built It

I split the page into three semantic sections: `<header>`, `<main>`, and inside main a `<section class="product-section">`.

#### Header / Navigation
- Used `<h1 class="site-logo">` for the brand name *TIMELESS WATCHES*
- Added `<input type="search">` for the search bar
- Built the nav with `<nav>` > `<ul>` > `<li>` > `<a>` for the five links: Shop, New Arrivals, Brands, About, Contact

#### Product Gallery
- A main `<img>` for the large hero product image
- A `<div class="product-thumbnails">` with 5 smaller `<img>` tags for the thumbnail row at the bottom
- All images have descriptive `alt` attributes

#### Product Details
- `<p class="brand-name">` — PRESTIGE TIME CO.
- `<h2 class="product-name">` — Elegant Luxury Watch
- Star rating using `&#9733;` HTML entities with a score and review count in `<span>` tags
- Pricing used three `<span>` tags: current price, original price wrapped in `<s>` for strikethrough, and a discount badge
- Product description in a `<p>` tag
- Quantity selector built with a `-` button, `<input type="number">`, and a `+` button, all wrapped in a `<div>`
- `<button type="button">` for the *Add to Bag* CTA

#### Offer Banner
- `<h3>` for the *Limited Time Offer!* heading
- `<p>` for the offer description
- `<input type="email">` + `<button>` for the newsletter signup

---

## 🎯 Concepts Applied

| Concept | Where |
|---|---|
| Semantic elements (`<header>`, `<main>`, `<section>`, `<nav>`) | Product Page |
| Form inputs (`text`, `email`, `number`, `radio`, `checkbox`) | Survey Form |
| `<label for="">` linked to input `id` for accessibility | Both |
| Radio button grouping via shared `name` attribute | Survey Form |
| `<select>` dropdowns with `<option>` tags | Survey Form |
| Heading hierarchy (`<h1>` → `<h2>` → `<h3>`) | Both |
| Navigation with `<ul>` / `<li>` / `<a>` | Product Page |
| HTML entities for star icons (`&#9733;`) | Product Page |
| `<s>` tag for strikethrough original price | Product Page |
| `alt` text on all images | Product Page |

---

## ✅ Requirements Met

- [x] Pure HTML only — no CSS used
- [x] Two separate HTML files produced
- [x] Survey Form layout recreated
- [x] Product Page layout recreated
- [x] Semantic HTML used throughout
- [x] Accessibility best practices followed (`label`, `alt`, `required`)
