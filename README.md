# Code Sharing App

A responsive, single-page code-sharing interface built to match the
[devChallenges Coding Sharing design](https://devchallenges.io/challenge/code-shraing-app-note-code).
The page features a syntax-colored code preview, responsive editor layout, theme
selection, and a share action.

![Code Sharing App preview](./thumbnail.jpg)

## Features

- Responsive layout for desktop and mobile screens.
- Code preview with line numbers, syntax colors, and a minimap-style decoration.
- Light and dark editor themes.
- Share action that uses the browser's native share sheet when available, with a
  clipboard fallback.
- Accessible names for the editor controls and status feedback after sharing.

## Getting started

This project uses plain HTML, CSS, and JavaScript. It has no package installation
or build step.

1. Open `index.html` directly in a modern browser, or start a local web server
   from the project directory:

   ```sh
   python -m http.server 8000
   ```

2. Visit [http://localhost:8000](http://localhost:8000).

The share action may require a secure context, such as `localhost` or HTTPS,
depending on browser support and permissions.

## Project structure

```text
.
|-- design/       # Desktop and mobile reference designs
|-- resources/    # Logo, background, icons, and favicon
|-- index.html    # Application markup, styles, and interactions
`-- thumbnail.jpg # Project preview image
```

## Built with

- Semantic HTML
- CSS (responsive layouts and custom styling)
- Vanilla JavaScript

## Credits

Design challenge: [Coding Sharing App - devChallenges](https://devchallenges.io/challenge/code-shraing-app-note-code).
