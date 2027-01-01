# Pratik Jadhav — Portfolio

A responsive personal portfolio built with HTML, CSS, and vanilla JavaScript. It introduces Pratik, highlights selected learning projects, and provides contact and social links.

## Run locally

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Start a local static server:

   ```bash
   python -m http.server 8000
   ```

4. Visit [http://localhost:8000](http://localhost:8000).

You can also open `index.html` directly in a browser. A local server is recommended for consistent asset loading.

## Folder structure

```text
.
├── index.html
├── style.css
├── script.js
├── README.md
├── assets/
│   ├── IMG-20250607-WA0029.jpg
│   ├── VOTER.jpeg
│   ├── Pratik-Jadhav-Resume.html
│   └── readme/
└── sections/
    ├── home/home.css
    ├── about/about.css
    ├── certificates/certificates.css
    ├── projects/projects.css
    └── contact/contact.css
```

The page content lives in `index.html`; each section's styles are kept in its matching `sections/` folder and imported by `style.css`. `script.js` provides the mobile navigation, scroll reveals, and current-year label.

## Resume and certificates

The **Download resume** button downloads a print-ready HTML resume from `assets/Pratik-Jadhav-Resume.html`. Open it and choose **Print / save as PDF** to create a PDF copy. Certificate details are not listed until verified certificates are available.

## Customize

- Update profile details, project descriptions, and links in `index.html`.
- Add new certificates to the Certificates section when ready.
- Add section-specific styles in the corresponding `sections/<section>/` folder.
- Replace `assets/VOTER.jpeg` to use another profile photo.
