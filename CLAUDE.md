# CLAUDE.md

## Project Overview

Static personal portfolio website hosted on GitHub Pages. Built with HTML, CSS, and Bootstrap 2.3.2.

## Tech Stack

- HTML5 / CSS3
- Bootstrap 2.3.2 (CSS and JS included locally in `css/` and `js/`)
- jQuery 1.10.1 (loaded from CDN)

## Project Structure

```
├── index.html          # Home page
├── about.html          # About page
├── css/                # Bootstrap CSS files
├── js/                 # Bootstrap JS files
├── img/                # Glyphicon images
└── favicon.jpg         # Site favicon
```

## Running Locally

Serve with any static file server:

```sh
python -m http.server 8000
```

Then open http://localhost:8000.

## Build / Test

No build step or test suite. This is a static site — edit HTML/CSS directly.

## Notes

- Bootstrap 2.3.2 uses older class names (`hero-unit`, `span4`, `nav-list`, `container-fluid`, etc.). Refer to legacy Bootstrap 2.x docs when making changes.
- No package manager, linter, or formatter is configured.
