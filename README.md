# ICSEICN'26 Conference Website

A modern, Dropbox-style academic conference website for the International Conference on Smart Electronics, Energy Systems & Intelligent Communication Networks (ICSEICN'26).

## Conference Information

- **Conference**: ICSEICN'26
- **Institution**: Karpagam Academy of Higher Education
- **Dates**: September 17–18, 2026
- **Location**: Coimbatore, India

## Website Structure

```
icseicn-2026/
│
├── index.html        (Home page with hero, highlights, and why attend)
├── tracks.html       (Tracks page with tab switching)
├── committee.html    (Committee page with multiple tabs)
├── dates.html        (Important dates page)
├── assets/
│   ├── css/
│   │   └── style.css (All styling)
│   ├── js/
│   │   └── app.js    (Navigation, tabs, and interactions)
│   └── images/
│       └── (placeholder for logo)
│
└── README.md
```

## Features

- ✅ Clean, modern SaaS-style UI (Dropbox-inspired)
- ✅ Responsive design for mobile and desktop
- ✅ Smooth page transitions and animations
- ✅ Tab-based content switching for tracks
- ✅ Dropdown navigation (desktop)
- ✅ Hamburger menu for mobile
- ✅ No backend required - pure HTML, CSS, and JavaScript
- ✅ GitHub Pages compatible

## Pages

### Home (`index.html`)
- Hero section with conference title and dates
- Conference highlights
- Why attend section
- Contact information
- Footer

### Tracks (`tracks.html`)
- Tab-based navigation between ECE and EEE tracks
- Three tracks per category with detailed topics
- Smooth content transitions

### Committee (`committee.html`)
- Four committee tabs:
  - Advisory Committee (ECE)
  - Technical Program Committee (ECE)
  - Advisory Committee (EEE)
  - Technical Program Committee (EEE)
- Clean member listings

### Dates (`dates.html`)
- Timeline of important dates
- Conference milestones
- Registration deadlines

## Design Principles

- **Clean & Minimal**: Dropbox-inspired design with soft colors
- **Professional**: Academic-focused with elegant typography
- **Fast**: Lightweight code with smooth transitions
- **Accessible**: Clear navigation and readable content
- **Responsive**: Works seamlessly on all devices

## Technology Stack

- HTML5
- CSS3 (with CSS Variables for theming)
- Vanilla JavaScript (no dependencies)
- No build tools required

## Usage

1. Open `index.html` in a web browser
2. Navigate through pages using the top navigation bar
3. Use tabs on tracks and committee pages to switch content
4. Mobile menu (☰) available on smaller screens

## GitHub Pages Deployment

To deploy on GitHub Pages:

1. Push this repository to GitHub
2. Go to repository Settings → Pages
3. Select the main branch as source
4. Your site will be available at `https://username.github.io/repository-name/`

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Customization

- Colors: Edit CSS variables in `assets/css/style.css` (`:root` section)
- Content: Update HTML files directly
- Logo: Add `kahee-logo.png` to `assets/images/` and update HTML

## Notes

- All dates in the dates page are marked "To be announced" - update as needed
- Logo placeholder ready in assets/images/ directory
- Contact information should be updated with actual details

---

© 2026 Karpagam Academy of Higher Education. All rights reserved.
