# Code Sharing App

A responsive, single-page code-sharing interface built to match the
[devChallenges Coding Sharing design](https://devchallenges.io/challenge/code-shraing-app-note-code).
The page features an editable, syntax-colored code editor, responsive layout,
theme selection, and shareable code links.

![Code Sharing App preview](./thumbnail.jpg)

## Features

- Responsive layout for desktop and mobile screens.
- Editable code area with line numbers, syntax colors, and Tab indentation.
- Light and dark editor themes.
- Share links that reopen with the current code and language selected.
- Native browser sharing when available, with a clipboard fallback.
- Accessible names for the editor controls and status feedback after sharing.

Code is not executed or stored on a server. Shared links include the code in the
URL fragment.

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
