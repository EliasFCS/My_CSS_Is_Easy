<p align="center">
<img src="./Readme_assets/Banner.svg" alt="Banner" width="100%" height="auto" />
</p>

<br />

<div align="center">

<a href="https://developer.mozilla.org/fr/docs/Web/HTML" target="_blank" rel="noopener">
  <img src="./Readme_assets/HtmlBadge.svg" alt="HTML Badge" width="150" height="40" />
</a> 
&nbsp;&nbsp;
<a href="https://developer.mozilla.org/fr/docs/Web/CSS" target="_blank" rel="noopener">
  <img src="./Readme_assets/CssBadge.svg" alt="CSS Badge" width="140" height="40" />
</a>

</div>

<br />
<br />
<br />
<br />
<br />
<br />

<div align="center">

# Flexible Boxes

<br />

<img src="./Readme_assets/ReadmeRessource.jpg" alt="Picture of a stack of boxes" width="300" align="center" />

<br/>

*"Picture of a stack of boxes"*

</div>

<br />
<br />

<div align="center">

## {🗂️}\ Summary

<br />

<h3>
  <a href="#context" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">Context</kbd>
  </a>
</h3>

<br />

<h3>
  <a href="#guide" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">Guide</kbd>
  </a>
</h3>

<br />

<h3>
  <a href="#more-information" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">More Information</kbd>
  </a>
</h3>

<br />

<h3>
  <a href="#download" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">Download</kbd>
  </a>
</h3>

<br />

<h3>
  <a href="#future" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">Future</kbd>
  </a>
</h3>

<br />

<h3>
  <a href="#credits" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">Credits</kbd>
  </a>
</h3>

<br />
<br />

> Clickable Buttons !

</div>

<br />
<br />

<div align="center">

<h2 id="context">{📚}\ Context</h2>

</div>

<br />

> ---
>
> Modern web pages need to adapt cleanly across desktop monitors, tablets, and mobile screens. **My Css Is Easy** is a responsive layout exercise focused on structuring page sections with **`<div>`** elements, aligning content with **CSS Flexbox**, and making boxes **stack vertically** when the viewport shrinks.
>
> The goal is to build a clear page skeleton (**`HEADER`**, **`HERO`**, **`CONTENT`**, **`SIDEBAR`**, and **`FOOTER`**) where **`CONTENT`** and **`SIDEBAR`** sit side by side on wider screens and stack into a single column below **`640px`** width.
>
> **Consequently, I created a clean web layout using HTML and CSS Flexbox to make boxes stack dynamically according to the window size.**
>
> ---

<br />

<div align="center">

<img src="./Readme_assets/ReadmeRessource1.gif" alt="Layout Preview" width="400" align="center" />

<br />

*"HTML & CSS Flexbox Layout Preview"*

<br />
<br />

<h2 id="guide">{📖}\ Guide</h2>

</div>

<br />

> <a href="https://developer.mozilla.org/fr/docs/Web/HTML" target="_blank" rel="noopener">
>  <img src="./Readme_assets/HtmlBadge.svg" alt="HTML Badge" width="150" height="auto" />
> </a>
> <br>
> <br>
>
> The structure is defined in **`index.html`** using `<div>` blocks for each section and linking the external stylesheet **`style.css`**, along with the viewport meta tag (`width=device-width, initial-scale=1.0`) for proper responsive scaling.
> **`HEADER`**, **`HERO`**, and **`FOOTER`** are placed as full-width sections, while **`CONTENT`** and **`SIDEBAR`** are wrapped inside a **`.row`** container.

```html
<!DOCTYPE html>
<html>
    <head>
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <link rel="stylesheet" href="style.css">
    </head>

    <body>
      <div class="header">HEADER</div>
      <div class="hero">HERO</div>
      <div class="row">
          <div class="content">CONTENT</div>
          <div class="sidebar">SIDEBAR</div>
      </div>
      <div class="footer">FOOTER</div>
    </body>
</html>
```

<br />
<br />
<br />

> <a href="https://developer.mozilla.org/fr/docs/Web/CSS" target="_blank" rel="noopener">
>  <img src="./Readme_assets/CssBadge.svg" alt="CSS Badge" width="150" height="auto" />
> </a>
>
> <br>
> <br>
>
> In **`style.css`**, `body` resets outer spacing (`margin: 0px !important`), and each section uses **Flexbox** (`display: flex`) to center text both horizontally and vertically while applying distinct background colors and `20px` padding.
> Inside **`.row`**, **`flex-direction: row`** places **`.content`** (`#00FF00`) and **`.sidebar`** (`#800080`) side by side with equal flexible growth (`flex: 1`) and `gap: 0`.

```css
body {
  margin: 0px !important;
}

.header {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  justify-content: center;
  background-color: #00B7EB;
  padding: 20px;
  gap: 0px;
}

.hero {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  justify-content: center;
  background-color: #FF0000;
  padding: 20px;
  gap: 0px;
}

.content {
  align-items: center;
  text-align: center;
  justify-content: center;
  background-color: #00FF00;
  padding: 20px;
  flex: 1; 
}

.sidebar {
  align-items: center;
  text-align: center;
  justify-content: center;
  background-color: #800080;
  padding: 20px;
  flex: 1;
}

.footer {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  justify-content: center;
  background-color: #444444;
  padding: 20px;
  gap: 0px;
}

.row {
  display: flex;
  flex-direction: row;
  gap: 0;
}
```

<br />
<br />
<br />

> A CSS **media query** (`@media (max-width: 640px)`) detects when the viewport width is **`640px` or narrower** and switches **`.row`** to **`flex-direction: column`**, causing **`.content`** and **`.sidebar`** to stack vertically instead of staying side by side.

```css
@media (max-width: 640px) { 
  .row {
  display: flex;
  flex-direction: column;
  }
}
```

<br />
<br />
<br />
<br />

<div align="center">

<h2 id="more-information">{🗞️}\ More Information</h2>

<em>Technical overview of the main CSS Flexbox rules and responsive behavior.</em>

<br />

</div>

> ---
>
> **`display: flex`:** Turns an element into a flex container so its children can be aligned, distributed, and reoriented along a main and cross axis.
>
> **`flex-direction: row` vs. `column`:** Controls whether flex items lay out horizontally (`row`, default for `.row` above `640px`) or stack vertically (`column`, used for `.header`, `.hero`, `.footer`, and `.row` at `<= 640px`).
>
> **`justify-content: center` & `align-items: center`:** Aligns flex items along the main axis and cross axis respectively, centering labels inside each box.
>
> **`flex: 1`:** Allows **`.content`** and **`.sidebar`** to share available horizontal space equally (`flex-grow: 1`, `flex-shrink: 1`, `flex-basis: 0%`) when arranged in a row.
>
> **`@media (max-width: 640px)`:** Applies responsive override rules when the screen or browser window width is at most `640px`, switching `.row` to a vertical column stack.
>
> **`<meta name="viewport" content="width=device-width, initial-scale=1.0">`:** Ensures mobile browsers render the page at the device's actual width rather than zooming out a desktop viewport.
>
> <br>
>
> The **stacking behavior** adapts directly to the window width:
>
> * **Above `640px` (`flex-direction: row`)**: **`.content`** and **`.sidebar`** sit next to each other inside **`.row`**, each taking half the width (`flex: 1`).
> * **At or below `640px` (`flex-direction: column`)**: **`.row`** stacks **`.content`** on top of **`.sidebar`**, matching the vertical flow of the rest of the page.
>
> ---

> [!NOTE]
> **Running the project**:
> <br/>
> <br/>
>
> Since this project uses static HTML and CSS, **no server or build step is required**. Open **`index.html`** in any modern web browser (Chrome, Firefox, Edge, Safari) and resize the window across **`640px`** to see the boxes stack.

<br />
<br />

> [!WARNING]
> **Flexbox on `.content` and `.sidebar`**: Neither `.content` nor `.sidebar` declares `display: flex` directly in `style.css` (only `align-items` and `justify-content` are set on them). Keep this in mind if you add multi-line or child flex elements inside those blocks later.

<br />
<br />
<br />

<div align="center">

<h2 id="download">{📥}\ Download</h2>

</div>

<br />

> ---
> #### Prerequisites:
>
> Make sure you have **installed** a modern **Web Browser** supporting:
>
> <br>
>
> <a href="https://developer.mozilla.org/fr/docs/Web/HTML" target="_blank" rel="noopener">
> <img src="./Readme_assets/HtmlBadge.svg" alt="Html Badge" width="100" height="auto" />
> </a>
> &nbsp;
> and
> &nbsp;
> <a href="https://developer.mozilla.org/fr/docs/Web/CSS" target="_blank" rel="noopener">
> <img src="./Readme_assets/CssBadge.svg" alt="Css Badge" width="85" height="auto" /> 
> </a>
>
> <br>
> <br>
> <br>
> <br>
>
> **The project can also be directly downloaded on GitHub.**
>
> ---

<br />
<br />
<br />

| File | Description | 
|:---:|:---:|
|**index.html**|Defines the **HTML page structure** (`header`, `hero`, `row`, `content`, `sidebar`, `footer`) and links **`style.css`**.|
|**style.css**|Contains the **Flexbox layout rules**, section colors, spacing, and the **`640px` media query** for stacking boxes.|

<br />
<br />

```text
{🗂️}: My_Css_Is_Easy/
|
├── [📁]Readme_assets/
│   └── *All the assets of the "[📖]/README.md"*
|
├── [📄]/index.html
├── [📄]/style.css
└── [📖]/README.md
```

<br />
<br />

<div align="center">

```mermaid
flowchart TB
    HTML["index.html (HTML Structure & Viewport)"] --> DOM["div Sections (.header, .hero, .row, .footer)"]
    CSS["style.css (Flexbox & @media max-width: 640px)"] --> DOM

    style HTML fill:#e44d26,stroke:#F5F5F0,stroke-width:2px,color:#fff
    style CSS fill:#264de4,stroke:#F5F5F0,stroke-width:2px,color:#fff
    style DOM fill:#232323,stroke:#F5F5F0,stroke-width:2px,color:#83F06A
```

*"Project Composition"*

</div>

<br />
<br />
<br />
<br />
<br />
<br />

<div align="center">

<h2 id="future">{🌌}\ Future</h2>

</div>

<br />

> ---
>
> **Beyond a Basic Flexbox Row: Towards Multi-Breakpoint Responsive Layouts**
>
> The current version of **My Css Is Easy** demonstrates a clean, lightweight approach to responsive stacking using Flexbox and a single breakpoint. The next step is to expand this layout into a **more complete and adaptable page architecture**.
>
> The planned improvements include:
>
> * **Additional Breakpoints (Tablet & Desktop):** Introduce extra media queries (for example at `768px` or `1024px`) to fine-tune spacing, font sizes, and column proportions across screen sizes.
> <br>
>
> * **Semantic HTML5 Landmarks:** Replace generic `<div>` wrappers with semantic elements such as `<header>`, `<main>`, `<aside>`, and `<footer>` where appropriate while preserving Flexbox behavior.
> <br>
>
> * **Explicit Flexbox Alignment on Child Boxes:** Add `display: flex` to `.content` and `.sidebar` (or wrap inner content) so `justify-content` and `align-items` take full effect on nested elements.
> <br>
>
> * **CSS Custom Properties (Variables):** Centralize colors (`#00B7EB`, `#FF0000`, `#00FF00`, `#800080`, `#444444`), padding, and breakpoints using CSS variables for easier theming.
> <br>
>
> * **Multi-Column & Wrapping Cards (`flex-wrap: wrap`):** Experiment with wrapping card grids inside the content area so multiple boxes stack smoothly as available width decreases.
> <br>
>
> **The ultimate goal is to turn this foundational Flexbox exercise into a reusable responsive layout template.**
>
> ---

<br />
<br />
<br />
<br />
<br />
<br />

<div align="center">

<h2 id="credits">{📌}\ Credits</h2>

</div>

<br />

<p align="center">

<a href="https://github.com/EliasFCS" target="_blank" rel="noopener">
  <img src="./Readme_assets/CreditBadge.svg" alt="EliasFCS Badge" width="450" height="54" />
</a>

</p>

</div>