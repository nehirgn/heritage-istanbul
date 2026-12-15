# Heritage — More Than a Name.

**Created by:** Nehir Güner, Şevval Akcagöz, Delfin Kara

**University:** Işık University

**Department:** Management Information Systems

**Course:** Web Design and Programming

**Project year:** 2026

**Live site:** [UPDATED HTML & CSS SITE LINK]

---

## 1. Concept

Heritage is a digital photo and history archive about the streets, mosques, mansions, and cultural landmarks in Istanbul that carry women's names.

We pass these places every day without knowing their stories. This project brings the women behind them, and the cultural memory they represent, back into view.

What sets Heritage apart from an ordinary photo gallery is that every photograph is paired with historical research and the story of the place. Our audience is anyone interested in Istanbul's history, women's contributions to society, and photography.

## 2. Signature Interaction

The signature interaction lets visitors move from a photographed place to the story behind it.

The 14 archive entries on the homepage can be filtered by district and by type of place. When a visitor finds a place that interests them, the "Read Her Story" link takes them to the matching biography page.

Filtering:

- `:checked` detects which filter is selected.
- `:has()` checks the selected filter from within the archive section.
- `:not()` identifies the cards that do not belong to the selected category.
- `display: none` hides the cards that do not match.

In addition, a glow animation on the "Her" in the word "Heritage" visually reinforces the project's focus on women.

## 3. Visual Language

### Style

We chose a simple, elegant, classic, and editorial design so the site feels like a historical archive and photography exhibition.

To keep the photographs and stories at the center, we avoided unnecessary decoration and used generous white space, large headings, thin lines, and natural colors.

> A timeless editorial photography archive with warm neutral colors, elegant serif typography and a clean, minimal layout.

### Color Palette

| Color | HEX | Usage |
| --- | --- | --- |
| Cream | `#F5F0E6` | Main background |
| Beige | `#EAE0D1` | Photo areas |
| Light cream | `#FAF7F0` | Alternate section backgrounds |
| Brown | `#493629` | Headings and buttons |
| Light brown | `#786555` | Descriptive text |
| Accent | `#9B6B4A` | Links and details |
| Border | `#D4C5B2` | Lines and frames |
| Dark brown | `#35271E` | Footer |

We chose these colors to create a warm, natural, timeless, and historical atmosphere.

The colors are defined as variables in `:root` and used through `var()`, so the whole palette can be managed from a single place.

### Typography

- **Instrument Serif:** used for headings; gives a classic, editorial look.
- **Inter:** used for paragraphs, menu links, and captions; improves readability.

Pairing the two typefaces blends a historical atmosphere with modern web design.

### Image Production

We took all the photographs ourselves by visiting the locations in Istanbul. By photographing signs, architectural details, and surroundings, we built a visual story for each place.

We used `object-fit` and `object-position` to preserve aspect ratios and keep important details visible within their frames.

## 4. Technologies and Tools

The project is built with HTML and CSS only. It does not use JavaScript, external JavaScript libraries, frameworks, databases, or server-side software.

### HTML5

Used for the structure and content of the website:

- Semantic HTML elements
- Headings and paragraphs
- Photographs
- Links between pages
- Selection inputs for filtering
- Source links

### CSS3

Used for the visual design, layout, and interactions:

| Feature | Use in the Project |
| --- | --- |
| Flexbox | Navbar, story cards, and intro section |
| Grid | Gallery, team, and description sections |
| CSS Variables | Managing the color palette |
| Hover | Button and photo effects |
| Transition | Smooth visual changes |
| Transform | Scaling and movement effects |
| Keyframes | Glow animation on the Heritage title |
| Media Queries | Phone and tablet responsiveness |
| Sticky Position | Keeping the navigation menu at the top |
| Fixed Position | Back-to-top button |
| CSS Selectors | Filtering without JavaScript |
| Scroll-driven Animation | Back-to-top button that appears on scroll |
| Object Fit | Fitting photographs into their frames |

The scroll animation of the back-to-top button works in browsers that support scroll-driven animations. In browsers that do not, the button stays visible at all times.

### Development Tools

- **Visual Studio Code:** writing and editing code.
- **Live Server:** previewing the site locally.
- **GitHub Desktop:** managing file changes.
- **GitHub:** storing project files.
- **GitHub Pages:** publishing the website.
- **Google Fonts:** providing the typefaces.


### File Structure

```
heritage/
├── index.html
├── gallery.html
├── about.html
├── biography-1.html
├── biography-2.html
├── ...
├── biography-14.html
├── style.css
├── README.md
└── images/
```

The website has 17 HTML pages in total, all linked to a single shared CSS file.

anize the code under clear headings and explain the important properties with comments in Turkish."


### Our Most Important Design Change

Our first designs looked more like a photo gallery. To better reflect the project's purpose, we combined the place photographs with separate biography pages and historical explanations. The site went from being a place to display photographs to being a digital history archive.


## 6. Challenges and Lessons Learned

The main challenges we faced were:

- Displaying photographs at the right sizes and positions.
- Designing for different screen sizes.
- Fixing image file paths on GitHub Pages.
- Researching and organizing historical sources.

Through this process, we learned how HTML builds a page's structure, how CSS shapes its appearance, and how the two work together. We gained hands-on experience using Flexbox, Grid, responsive design, animations, and CSS selectors in a real web project.

If we were to start over, we would set up a more organized file structure at the beginning of the development process.

## 7. Sources and Licenses

### Fonts

- **Instrument Serif**
  - Source: https://fonts.google.com/specimen/Instrument+Serif
  - License: SIL Open Font License 1.1
- **Inter**
  - Source: https://fonts.google.com/specimen/Inter
  - License: SIL Open Font License 1.1

### Photographs

All photographs of the places were taken by the project team.

### Logo and Favicon

Logo and favicon were made by the project team using Canva.

### Historical Sources

Various historical and cultural sources were consulted while researching the women's lives, their historical contributions, and the histories of the places.

Each biography page ends with a "Sources and References" section listing the sources used for that page. Where there was not enough historical information about a name, we did not present uncertain information as historical fact.

---

Heritage © 2026

**More Than a Name.**

*Her name is written into the city.*
*Her legacy lives within it.*