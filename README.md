# Personal Developer Profile Card

A responsive, single-page developer profile card for Sagar Sharma. The project is contained in one HTML file with embedded CSS and JavaScript.

## Features

- Responsive layout for desktop, tablet, and mobile screens.
- Light/dark theme toggle with system preference detection and `localStorage` persistence.
- Gradient banner with optional image support.
- Circular profile image with `SS` initials fallback.
- Technical skill cards for HTML5, CSS3, and JavaScript.
- LinkedIn and GitHub links that open in new tabs.
- Email copy-to-clipboard button with success and error feedback.
- Expandable “More about me” section.
- Accessible labels, keyboard focus styles, reduced-motion support, and responsive touch targets.
- Remote assets with graceful fallbacks for missing images and icons.

## Project files

```text
Avefold_Assignment/
├── index.html
└── README.md
```

## How to run

No installation or build process is required.

1. Open the project folder.
2. Double-click `index.html`, or open it with a web browser.

## Personal configuration

Edit the configuration constants near the bottom of `index.html`:

```js
const PROFILE_IMAGE_URL = "";
const BANNER_IMAGE_URL = "";
const LINKEDIN_URL = "";
const GITHUB_URL = "";
const EMAIL_ADDRESS = "";
```

The profile image falls back to the initials `SS`, and the banner falls back to its CSS gradient when image URLs are empty or fail to load.

## Technologies and external assets

- HTML5, CSS3, and vanilla JavaScript.
- Google Fonts: Inter and Space Grotesk.
- Devicon assets for skill logos.
- Cloud-hosted image assets for the profile, banner, and social icons.

The page has no JavaScript framework, package manager, or build dependency.
