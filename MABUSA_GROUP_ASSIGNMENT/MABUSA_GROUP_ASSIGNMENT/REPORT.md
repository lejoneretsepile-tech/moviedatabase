# KaziFlix — Web Design Group Report

**Module:** Web Design
**Institution:** Limkokwing University of Creative Technology
**Project:** An original online video streaming platform concept
**Platform name:** KaziFlix

> This report accompanies the hosted website and the source-code ZIP. It maps our work to the marking rubric, explains where Bootstrap is used, lists our attributions, and records how we tested the site.

---

## 1. Project concept and target audience

### 1.1 The idea

KaziFlix is an original subscription streaming platform concept. It brings **feature films, returning series, documentaries and short educational courses** together in one library, so a viewer can move from a Friday-night thriller to a ten-minute lesson on numbers without leaving the site.

The name is a blend of *kinema* (movement / cinema) and *aura* — a place where stories and learning sit side by side. Everything on the platform is our own invention: the name, the logo (a green rounded play mark), the colour palette, the categories, the interface and all 16 titles.

### 1.2 Colour scheme and identity

| Colour | Hex | Meaning |
|---|---|---|
| Soft green (primary accent) | `#4f9b78` | growth and learning |
| Light grey | `#edeff2` | calm, readable text |
| Dark slate | `#334155` | the "cinema" feel |
| Deep navy (page background) | `#0d1520` | dark viewing environment |

The palette is defined once in `css/style.css` as CSS custom properties, so the whole identity can be re-themed from a handful of lines.

### 1.3 Target audience

We identified four audience types, described on the About page:

1. **Learners and students** — short, structured courses that fit around a timetable.
2. **Evening viewers** — people who want something good without scrolling for twenty minutes first.
3. **Curious minds** — documentary viewers who care about nature, technology and history.
4. **Shared households** — more than one person using one screen, with different tastes.

### 1.4 User journey

`Discover → open a title → watch the trailer or add it to My List → find more on Browse → keep it in My List`.

The site map is laid out visually on the About page as a five-step timeline.

---

## 2. Site map and file structure

```
MABUSA_GROUP_ASSIGNMENT/
├── index.html          Discover / Home — hero banner, Top 8 chart, category rows
├── browse.html         Browse / Catalogue — 16 titles, search, filters, sorting
├── watchlist.html      My List — saved titles restored from localStorage
├── signin.html         Sign in / Sign up — account form with validation
├── about.html          About & Help — concept, site map, FAQ, contact, credits
├── css/
│   └── style.css       the single external stylesheet (16 labelled sections)
├── js/
│   ├── movies.js       the catalogue data (array of objects) + credits
│   ├── app.js          rendering, search/filter, My List, fetch, UI behaviour
│   └── forms.js        form validation and the password strength meter
├── data/
│   └── trending-now.json   the JSON the home page fetches
├── images/             16 poster images + 3 hero banners
├── mabusa_presentation.md      presentation guide — HTML
├── willo_presentation.md       presentation guide — CSS
├── other_girl_presentation.md  presentation guide — JavaScript
└── REPORT.md           this document
```

---

## 3. Pages and features

### 3.1 Home / Discover (`index.html`)
- Rotating **hero banner** showing one of three featured titles, with its own artwork, description and action buttons.
- **Top 8 this week** chart, retrieved with the Fetch API from `data/trending-now.json`.
- Five category rows — *Trending Now, New Releases, Popular on KaziFlix, Documentaries, Learning & Educational* — plus a randomised *Recommended for you* row. Every row is generated from data, with horizontal scroll and arrow controls.
- A Bootstrap "why KaziFlix" strip (`row g-4` / `col-md-6 col-lg-3`).

### 3.2 Browse / Catalogue (`browse.html`)
- **16 titles across at least three categories**, each showing a poster, title, genre, year/duration and a short description.
- **Search** that matches titles *and* descriptions, debounced by 220ms.
- **Four filters/sorts**: genre chips (13 genres), content type, release year (built automatically from the data), and sort (best match, newest, oldest, A–Z).
- A live result count and a friendly "no titles matched" empty state.

### 3.3 Title details (`modal`, available from every page)
- Selecting any title opens a modal (Bootstrap) with poster, type, genre, year, duration, rating, match score, description and cast.
- **Watch Now** embeds a real, openly licensed trailer.
- The trailer's **attribution** is printed under the player.

### 3.4 My List (`watchlist.html`)
- Add and remove titles from any card or from the modal.
- The list is stored in `localStorage` under the key `kinora_mylist` and survives a page refresh.
- Summary statistics, a "clear list" action, a dedicated **empty state**, and toasts for add/remove/clear feedback.

### 3.5 Sign in / Sign up (`signin.html`)
- An account form with a welcome note, tappable tabs for sign in / sign up, and clearly labelled fields.
- Labelled fields with HTML constraints (`required`, `type="email"`, `minlength`, `maxlength`) plus JavaScript validation, a password strength meter and success/error messages. On a successful sign in or sign up the visitor is taken through to the home page.

### 3.6 About & Help (`about.html`)
- The concept and the target audience.
- The **site map** as a five-step timeline with working links.
- A six-item **Bootstrap accordion FAQ**.
- A **contact form** with four validated fields.
- A **credits and attributions** section.

---

## 4. How each course topic is demonstrated

| Topic | Where it is demonstrated |
|---|---|
| **A. HTML5 & semantic structure** | `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>` on every page; one `<h1>` per page; meaningful `<title>`s; alt text on every image; skip link. |
| **B. CSS styling & layout** | Single external `css/style.css`; CSS variables for the palette; box model (`border-box`); typography; Flexbox rows; CSS Grid catalogue; hover/focus states; four media queries; no horizontal overflow. |
| **C. Bootstrap & responsive design** | Navbar, modal, accordion, alerts, spinner, grid rows/columns and spacing/display utilities (see section 5). |
| **D. JS basics, search, filters** | `var`/data types/operators, `for` loops, `if`/`else`, ten-plus functions, seven event types, live search across title + description, four filters. |
| **E. Arrays, objects, dynamic content** | `CATALOGUE` array of 16 objects; cards built by looping and rendering, never hand-written in HTML. |
| **F. Forms & validation** | Labelled fields with HTML constraints in `signin.html`; JavaScript validation, strength meter and success/error messages in `js/forms.js`; no sensitive data requested. |
| **G. DOM, localStorage, interaction** | Add/remove My List written to `localStorage` and restored on load; add/remove/empty feedback; DOM creation, `classList`, `closest()`. |
| **H. Fetch / JSON + error handling** | `loadChart()` fetches `data/trending-now.json` with a skeleton loading state, a success status line, a `.catch()` error message and an offline fallback. |
| **I. Media & links** | 16 poster images (≥6 required) and 12 Creative Commons trailer embeds (≥2 required), all with alt text/titles and full attribution. |

---

## 5. Where Bootstrap is used and how it supports the responsive layout

Bootstrap 5.3.3 is loaded from a CDN in the `<head>` of every page, **before** our stylesheet. Our CSS is loaded last so that, with equal specificity, it overrides Bootstrap (the CSS cascade). Bootstrap gives us proven, responsive structure; our stylesheet gives the site its identity.

### 5.1 Bootstrap components used (the brief asks for at least 3)

1. **Navbar** — `navbar`, `navbar-expand-lg`, `navbar-toggler`, `collapse navbar-collapse`. This is what turns the menu into a **hamburger button that expands on small screens** and collapses into a horizontal bar on large screens. `data-bs-toggle` / `data-bs-target` do the work; we restyle the collapsed panel in the 991.98px media query.
2. **Modal** — the title details pop-up uses the Bootstrap modal classes and JavaScript API (`new bootstrap.Modal(...)`, `.show()`), including the standard `.modal-backdrop`.
3. **Accordion** — the FAQ on the About page (`accordion` / `accordion-item` / `accordion-button` with `data-bs-toggle="collapse"`).
4. **Alert** — the info tip on Browse and the success/error banners in the forms use `.alert`.
5. **Spinner** — the loading indicator on the chart uses `spinner-border`.

### 5.2 Bootstrap grid and utilities

- The grid system (`row`, `g-4`, `col-md-6`, `col-lg-3`, `col-6`, `col-lg-4`) lays out the "why KaziFlix" strip, the About stat strip, the team cards and the footer. The `col-md-*` / `col-lg-*` classes mean the layout **reflows automatically** — four across on desktop, two on tablet, one or two on mobile.
- Utilities used: `d-flex`, `flex-wrap`, `gap-2`, `align-items-center`, `justify-content-between`, `text-center`, `mx-auto`, `mb-4`, `ms-auto`, `w-100`, `h-100`.

### 5.3 How this supports responsive design

Because Bootstrap's grid is mobile-first and breakpoint-based, the columns stack on small screens and spread out on larger ones without any additional CSS from us. Combined with our own media queries and the `auto-fill`/`minmax` CSS Grid on the catalogue, the result is a layout that is usable and free of horizontal overflow from a 320px phone up to a wide desktop.

---

## 6. The Fetch / JSON feature and its fallback

The home page displays a "Top 8 this week" chart. The data is retrieved from a **local JSON file** (`data/trending-now.json`) using the **Fetch API**:

```
fetch("data/trending-now.json")
  .then(res => { if (!res.ok) throw new Error(...); return res.json(); })
  .then(data => { paintChart(data); showSuccessStatus(); })
  .catch(err => { showWarning(err); paintChartFallback(); });
```

We implemented three states:

1. **Loading** — skeleton placeholder cards and a spinner with "Loading this week's chart…".
2. **Success** — the chart renders with a status line showing the generation date and region.
3. **Failure** — a helpful warning ("Could not load the live chart … Showing our saved offline list instead.") and an alternative chart built from the in-file `CATALOGUE` array, labelled "offline copy".

**Documented limitation and fallback:** when a page is opened directly from a hard drive using a `file://` URL, most browsers block reading local JSON files for security reasons, so the request fails. We handle this explicitly in the `.catch()` block, and we also guard against environments where `fetch` itself is unavailable (`if (typeof fetch !== "function")`). Once the site is **hosted over HTTP(S)** — as required for submission — the fetch succeeds normally. In both cases the user always sees a chart, so the taught concept is demonstrated even when the network request cannot be made.

---

## 7. Attribution and references

### 7.1 Sample trailers (third-party content)

All trailer videos are real, openly licensed short films. They are embedded from YouTube's privacy-friendly `youtube-nocookie.com` domain and credited both inside the title modal and in the About page credits section.

| Title in the modal credit | Author | Licence |
|---|---|---|
| Big Buck Bunny | Blender Foundation | CC BY 3.0 |
| Sintel | Blender Foundation | CC BY 3.0 |
| Elephants Dream | Blender Foundation | CC BY 2.5 |
| Tears of Steel | Blender Foundation | CC BY 3.0 |
| Cosmos Laundromat | Blender Foundation | CC BY 4.0 |
| Spring | Blender Animation Studio | CC BY 4.0 |
| Agent 327 | Blender Animation Studio | CC BY 4.0 |
| Caminandes 2 | Blender Foundation | CC BY 4.0 |
| Sprite Fright | Blender Animation Studio | CC BY 4.0 |
| Wing It! | Blender Animation Studio | CC BY 4.0 |
| CHARGE | Blender Animation Studio | CC BY 4.0 |
| HERO | Blender Foundation | CC BY 4.0 |

### 7.2 Poster and hero artwork

All 16 poster images and 3 hero banners are licence-free images used for this project. They contain no third-party film imagery, logos or trademarks, so there is no copyright conflict.

### 7.3 Code libraries and typefaces

- **Bootstrap 5.3.3** — MIT licence (grid, navbar, modal, accordion, alerts, form utilities).
- **Font Awesome 6.5.2** — icons, used under its free licence (CC BY 4.0 for the icons).
- **Plus Jakarta Sans** — Google Fonts, SIL Open Font Licence.

### 7.4 Content note

Every film, series, documentary and course title in the catalogue is fictional and invented by the group. No real titles, logos or trademarks are reproduced.

---

## 8. Testing evidence

We tested the site in two ways.

### 8.1 Manual browser testing

| Test | Method | Result |
|---|---|---|
| All five pages load | open each page |  pass |
| Navigation links | click every nav and footer link |  all resolve |
| Trailer playback | click Watch Now, check the iframe loads |  12 trailers verified |
| My List persists | add titles, refresh the page |  list restored |
| My List clears | click "Clear list" |  empty state shown |
| Search | type "ocean", "zzzzzz" |  filters correctly / shows empty state |
| Filters | genre chips, type, year, sort |  counts correct |
| Form validation | submit empty, then valid |  errors then success |
| Responsive layout | 320 / 375 / 768 / 1440px widths |  no horizontal overflow |
| Fetch fallback | open via `file://` |  warning + offline chart |

### 8.2 Automated smoke test

We wrote a headless test using **jsdom** that loads each page, runs the scripts, and asserts on the result. It covers 81 checks, including:

- the hero renders its title, dots and background;
- six category rows and 30+ cards are generated;
- the chart renders eight cards on success, and eight fallback cards + a warning on failure;
- the browse grid has 16 cards, search returns 1 result for "ocean", "zzzzzz" shows the empty state, and the genre/type filters return the correct counts;
- the bookmark writes to `localStorage`, shows a toast, updates the nav counter and flips the icon;
- the modal fills correctly and the trailer iframe uses `youtube-nocookie`;
- the watchlist renders saved titles and handles **corrupted stored data** without crashing;
- the sign-up form flags name, email, password and mismatch errors, and accepts a valid submission;
- **data integrity**: every title has a poster that exists on disk, every trailer has an attribution entry, there are at least 3 genres and 3 types, and no duplicate IDs.

**Result: 81 passed, 0 failed.**

---

## 9. Contribution log

| Member | Responsibility | Main files |
|---|---|---|
| **Mabusa** | HTML5 structure, semantic markup, navigation, accessibility, the shared page skeleton and all five page structures | `index.html`, `browse.html`, `watchlist.html`, `signin.html`, `about.html` |
| **Willo** | CSS styling, layout (Flexbox & Grid), animations, responsive design, Bootstrap theming | `css/style.css` |
| **Third member** | JavaScript: catalogue data, dynamic rendering, search & filters, My List with `localStorage`, Fetch/JSON, form validation, title modal | `js/movies.js`, `js/app.js`, `js/forms.js`, `data/trending-now.json` |
| **All** | Concept, content writing, poster artwork, testing, report | — |

> Replace the display names with the correct group member names before submitting.

---

## 10. Hosting

The website is a static site and is hosted on a free static host (GitHub Pages / Netlify / Vercel). The submission contains:

1. the **public URL** (submitted through Google Classroom); and
2. a **ZIP of the source code** as a backup.

**Hosting checklist:**
- [ ] All pages open from the public URL.
- [ ] All images, CSS, JS and JSON assets load (check DevTools → Network for 404s).
- [ ] The URL was tested in a **private / incognito** window that is not signed in.
- [ ] The fetch feature works over HTTPS (not just `file://`).
- [ ] The site will remain online and unchanged until marking is complete.

---

## 11. Known limitations

- The sign-in / sign-up and contact forms have no back-end — they validate in the browser and then move the visitor on to the home page. No sensitive data (passwords, card details, ID numbers) is ever requested.
- The catalogue is fictional sample data created for this project.
- When opened directly from disk (`file://`), the browser may block the local JSON fetch; the site falls back to its offline chart.
