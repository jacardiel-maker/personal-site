# Code Explanation: Whispers of Healers' Journal

## 1. Overview

**Whispers of Healers' Journal** is a five-page e-Portfolio built with plain HTML, CSS, and JavaScript. Hindi ito gumagamit ng framework gaya ng React o Vue.

The project files are:

- `index.html` - contains all page content and page structure.
- `css/style.css` - contains all visual styles, themes, layouts, and animations.
- `js/script.js` - contains the painted background, page navigation, tabs, filters, dialogs, and other interactions.
- `js/zoom.js` - handles the photo and group-image zoom dialog.
- `images/` - contains member photos, group photos, backgrounds, and mood-board images.
- `package.json` - provides the local preview command.
- `readme.md` - contains setup and editing instructions.

---

## 2. How `index.html` Works

`index.html` is the main file of the website. It contains the entire document, including the header, all five pages, and the footer.

### Document setup

The top of the file contains:

```html
<!DOCTYPE html>
<html lang="en">
```

This declares an HTML5 document with English as its language.

The `<head>` section includes:

- Character and mobile viewport settings.
- The page title and description.
- A script that restores the user's saved day/night theme before the page is painted.
- Google Fonts.
- The stylesheet at `css/style.css`.

### Fixed visual elements

Before the main pages, the file creates the fixed background elements:

- `<canvas id="world">` - draws the animated painted world.
- `.backdrop` - displays optional photographic page backgrounds.
- `.veil` - softly tints the content over the background.
- `<canvas id="particles">` - draws leaves during the day and fireflies at night.

These elements remain behind the main content as the visitor changes pages or scrolls.

### Header and navigation

The header contains:

- The journal brand and home link.
- Links to Home, Goals & Philosophy, Reflections, Best Works, and Privacy & Ethics.
- A day/night theme button.
- A mobile menu button.

Links use hashtags:

```html
<a href="#goals">Goals &amp; Philosophy</a>
```

JavaScript reads the URL hash and shows the matching page instead of loading a separate HTML file.

### Page structure

Each main page is a `<section>` with a `data-view` attribute:

```html
<section class="view" data-view="goals" hidden>
```

The available page values are:

- `home`
- `goals`
- `reflections`
- `works`
- `privacy`

The `hidden` attribute initially hides pages that are not currently open.

### The five main pages

#### Home

The Home page includes:

- The website title and introduction.
- The group summary.
- A Group 5 movie-card-style section.
- Ten member profiles.
- A mood board inspired by credited Studio Ghibli scenes.
- A complete written explanation of the website.
- Links to the remaining pages.

Each member card is linked to a profile and reflection section using an ID such as:

```html
href="#member-alcantara"
```

#### Goals & Philosophy

This page presents:

- Short-term semester goals.
- Long-term goals after college.
- The group's technology and nursing philosophy.

#### Reflections

This page is organized with accessible tabs. It contains reflections under:

- Daily Communication.
- Hobbies & Talents.
- Professional Development.

Each reflection entry includes:

- The member's name.
- A writing date.
- A list of tools used.
- The reflection text.

Some unfinished cards use a `.draft` class so JavaScript can count only completed entries.

#### Best Works

The Best Works page lists projects using `.work` cards. It contains:

- Work title.
- Member name.
- Software used.
- Creation date.
- An explanation of why the work is included.
- An image or video cover.

The card also contains a hidden `<template>` element that holds the detailed pop-up content.

#### Privacy & Ethics

This page contains:

- The group's consent statement.
- Individual member signatures.
- Rules for consent and responsible publishing.
- No-sensitive-data guidelines.
- Copyright and credit rules.
- Website publication information.
- Credits for fonts and visual resources.

### Footer

The footer appears on every page and contains:

- A short course and school description.
- Links to all pages.
- The group email address.
- A copy-email button.
- Social media links.
- The copyright notice.

---

## 3. How `css/style.css` Works

The stylesheet controls every visual aspect of the website.

### CSS variables

The `:root` section defines reusable values for:

- Colors.
- Text styles.
- Paper and sticky-note colors.
- Ink outlines.
- Shadows.
- Page backgrounds.
- Theme icons.
- Day/night particles.
- Font families.

Example:

```css
:root {
  --paper: #fffaf0;
  --ink: #29291f;
  --accent: #1f6f8c;
}
```

Changing a variable here can update many parts of the website at once.

### Day and night themes

The stylesheet supports two night methods:

1. Automatic night mode from `prefers-color-scheme: dark`.
2. Manual night mode through `:root[data-theme="dark"]`.

The manual theme is also used by JavaScript when the visitor presses the sun/moon button.

The theme variables change colors, header appearance, shadows, and particles, while paper sections remain readable.

### Base layout

The base section defines:

- Box sizing.
- Scroll behavior.
- Body colors and fonts.
- Heading fonts.
- Focus outlines.
- The maximum content width.
- Mobile-safe spacing.

The `.wrap` class centers content and limits its maximum width.

### Visual components

The stylesheet includes reusable classes for:

- `.paper` - slightly textured paper cards.
- `.taped` - pages with washi-tape decoration.
- `.polaroid` - photo cards with a simple printed-photo frame.
- `.sticky-note` - colored notes with rotation and shadows.
- `.film-card` - the movie-inspired Group 5 presentation.
- `.entry` - individual reflection cards.
- `.work` - project cards.
- `.btn` - navigation and action buttons.
- `.dialog` - pop-up detail windows.

### Fixed animated layers

`.world`, `.backdrop`, `.veil`, and `.particles` are fixed to the browser screen. This allows the artwork to remain behind the changing page content.

The backdrop uses a dual-slide system to create a smooth fade when a page with a background changes.

### Responsive design

Media queries adapt:

- Navigation into a menu on smaller screens.
- Grid columns into one or two columns.
- Typography to fit the screen.
- Member galleries.
- Film cards.
- Page-turn controls.
- Header spacing.

The layout is designed for both desktop and mobile devices.

### Reduced motion

The stylesheet includes a `prefers-reduced-motion` check. When the visitor enables reduced motion:

- Animations are removed or shortened.
- Animated title-letter effects are disabled.
- Dialog and reveal animations are simplified.

---

## 4. How `js/script.js` Works

`js/script.js` is wrapped in an immediately invoked function:

```javascript
(function () {
  "use strict";
  // Website code
})();
```

This keeps most variables out of the global scope and prevents naming conflicts.

### 4.1 Painted animated world

The `world` object manages `<canvas id="world">`.

It contains:

- **`PAL`** - color palettes for tide, dawn, twilight, moonlit, starry, and night scenes.
- **`LAYOUT`** - the positions of clouds, islands, cottages, trees, and shores.
- Helper functions for drawing skies, mountains, hills, sea, land, clouds, flowers, and cottages.

Each page has a `data-scene` value:

```html
<div class="sky hero" data-scene="tide">
```

When JavaScript opens a page, it passes that value to:

```javascript
world.setScene(sceneKey, true);
```

The canvas is rebuilt when the browser resizes so the artwork fits the current viewport.

### 4.2 Optional film still backgrounds

The `backdrop` object uses `<img>` elements inside `.backdrop-slide`.

It:

1. Reads `data-still` from the current page's `.sky`.
2. Loads the background image.
3. Crossfades between two backdrop layers.
4. Falls back to the painted canvas if an image is missing.

Some browsers block background color sampling for local `file://` pages. The tint system works reliably when the site is served through a local server or a hosting provider.

### 4.3 Leaves and fireflies

The `particles` object creates movement on another canvas.

- In day mode, it draws drifting leaves.
- In night mode, it draws glowing fireflies.
- The current theme determines which particle style appears.

Particle positions respond to the window size and are stopped while the page is hidden for better performance.

### 4.4 Animated title letters

The `letterDrop` function breaks `.anime-title` text into separate `<span>` elements.

Each letter receives an animation delay, making the title appear one letter at a time. If the visitor prefers reduced motion, the effect is skipped.

### 4.5 Mobile menu

The menu script:

- Opens and closes `#site-nav`.
- Updates `aria-expanded`.
- Closes the menu after a link is selected.
- Closes the menu when the Escape key is pressed.

### 4.6 Reflection completion counts

The script determines the number of completed reflection entries:

```javascript
function finished(scope) {
  return Array.prototype.filter.call(
    scope.querySelectorAll(".entry"),
    function (entry) {
      return !entry.querySelector(".draft");
    }
  ).length;
}
```

The stamp on each reflection tab shows how many of the ten members have completed that topic.

It also builds a tool collection from `data-tools` attributes and uses this information for filtering.

### 4.7 Live statistics

The script calculates:

- Member count from `.member`.
- Reflection count from `.entry`.
- Work count from `.work`.
- Unique tool count from `data-tools`.

Elements with `data-count` receive their value dynamically. For example:

```html
<b data-count="members">10</b>
```

The count-up effect is used on the Home page's field-notes card.

### 4.8 Reading progress

The reading-progress script calculates how far the visitor has scrolled:

```javascript
var progress = Math.min(1, window.scrollY / scrollable);
```

It updates a thin progress line inside the fixed header.

### 4.9 Hash-based page router

This is the main navigation system.

The script reads the URL hash:

```javascript
function hashName() {
  var value = window.location.hash.replace("#", "").toLower;
  return viewNames.indexOf(value) >= 0 ? value : "home";
}
```

When the hash changes:

1. The script finds the matching `.view`.
2. It hides every other page.
3. It shows the selected page.
4. It updates the active navigation link.
5. It updates the document title and meta description.
6. It changes the painted scene and optional background.
7. It scrolls back to the top.
8. It moves keyboard focus to the page heading.
9. It restarts relevant page animations.

The browser's Back and Forward buttons work because navigation is based on hashes.

### 4.10 Internal links

The script handles links with `data-jump`. These links can move to a named member or other element within the current page instead of switching to a separate hash-based page.

Example:

```html
<a href="#member-alcantara" data-jump="#member-alcantara">
```

### 4.11 Day/night theme

The theme code reads:

- A saved `whj-theme` value.
- The visitor's system color scheme.

When the theme button is clicked:

1. It determines whether the current theme is dark or light.
2. It saves the opposite theme in `localStorage`.
3. It updates `data-theme` on the `<html>` element.
4. It changes the button label.
5. It rebuilds the particles and canvas for the new theme.

The saved preference remains available on later visits.

### 4.12 Reflection tabs

The reflection tabs use ARIA roles:

- `role="tab"`
- `role="tabpanel"`
- `aria-selected`
- `aria-controls`

When a tab is selected:

- The active tab receives `aria-selected="true"`.
- The matching panel is shown.
- Other panels are hidden.
- The keyboard arrow keys move between tabs.

### 4.13 Scroll reveal animations

The script uses `IntersectionObserver` to add an `.is-visible` class to elements as they enter the viewport.

This is used for:

- Member cards.
- Scrapbook pieces.
- Page sections.
- Reflective cards.

If the browser has no `IntersectionObserver` support or the visitor enables reduced motion, elements remain visible without reveal animation.

### 4.14 Missing and loaded images

For images inside `.photo-slot` or `.inspo-photo`, the script adds `.is-missing` when loading fails.

The CSS placeholder remains visible when the image is missing. It disappears or is hidden when the image loads successfully.

This lets the template be previewed before all final photos are available.

### 4.15 Best Works filter

The script turns the `data` in each member-work card into buttons and sections instead of manually repeating them in HTML.

Each member section contains:

- A member name.
- One or more work cards.
- A cover image or video.
- A hidden detail template.

Filter buttons:

- Set `aria-pressed`.
- Show or hide member sections.
- Expand one section while collapsing the others.
- Respect the `All members` option.

### 4.16 Best Works pop-up

The dialog script:

1. Finds a clicked `.open-work` button.
2. Finds the nearest work card.
3. Copies the title and hidden template content into the dialog.
4. Opens the dialog.
5. Restores focus to the opener when the dialog closes.

The dialog closes when:

- The close button is clicked.
- The backdrop is clicked.
- The Escape key is pressed.

### 4.17 Copy-email button

The copy-email button reads text from `#contact-email`.

It:

1. Tries to use `navigator.clipboard.writeText()`.
2. Falls back to selecting the email text if clipboard access is unavailable.
3. Displays a short status message such as “Email copied.”

### 4.18 Back-to-top and scroll events

The script listens for scrolling and:

- Updates reading progress.
- Runs effects on `requestAnimationFrame`.
- Handles the back-to-top paper-plane button.

The back-to-top button scrolls to the top using the browser's smooth-scroll behavior unless reduced motion is enabled.

---

## 5. How `js/zoom.js` Works

`js/zoom.js` creates the photo zoom dialog separately from `script.js`.

It creates a `<dialog>` element containing:

- A close button.
- A large image.
- A photo caption.

The script attaches click and keyboard handlers to:

- Member photos.
- The Home group photo.
- The Group 5 film-card group photo.

A photo can be opened by:

- Clicking it.
- Pressing Enter while it is focused.
- Pressing the Space key while it is focused.

The dialog uses the original image's `alt` text as the large-photo caption.

It closes on:

- The close button.
- Clicking the dialog.
- Pressing Escape.

---

## 6. The Build and Run Process

The project requires no build step.

From the project directory, it can be previewed with:

```powershell
npm start
```

This runs:

```json
"start": "npx serve . -l 3000"
```

The site is then available at:

```text
http://localhost:3000
```

It can also be published to a static hosting platform because the project contains only HTML, CSS, JavaScript, and static media.

---

## 7. Main JavaScript/HTML Relationships

| HTML element or attribute | JavaScript purpose |
|---|---|
| `.view[data-view]` | Identifies and switches pages. |
| `data-nav` | Marks links for active navigation states. |
| `.sky[data-scene]` | Chooses the painted canvas scene. |
| `.sky[data-still]` | Chooses an optional page background. |
| `[data-count]` | Receives calculated member, work, reflection, or tool counts. |
| `[data-count-for]` | Displays the reflection completion count for a tab. |
| `[data-tools]` | Supplies tool names for reflection filtering and statistics. |
| `[role="tab"]` | Creates the reflection tab interface. |
| `.work` | Provides Best Works card information. |
| `template.work-detail` | Supplies detailed work-dialog content. |
| `[data-copy]` | Identifies a copy-email button. |
| `.member-shot, .hero-shot` | Identifies photos that can be enlarged. |

---

## 8. Editing Guide

To change a page's title or content, edit the matching section in `index.html`.

To change colors or typography, edit the `:root` variables near the beginning of `css/style.css`.

To change a page's animated background, change the `data-scene` value on the page's `.sky` element.

To change a page's photographic background, place the image in `images/` and update `data-still`.

To add a reflection, copy an existing `<article class="entry">` and update:

- Member name.
- Date.
- Tools.
- Reflection text.

To add a work, copy an existing `.work` card and update:

- Title.
- Member.
- Software.
- Date.
- Cover image or video.
- Hidden detail template.

To publish, upload the project files to a static hosting service while keeping the same relative folder structure.
