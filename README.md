# Front_end_simple_components

A small collection of plain HTML/CSS front-end snippets and notes.

## Contents

```
Front_end_simple_components/
├── login.html    # glassmorphism-style login form
├── login.css     # styles for the login form
└── desertt.html  # saved copy of a web page (large, ~100 KB)
```

- **Login form** (`login.html` + `login.css`): username and password fields with Font Awesome icons, "Remember me" checkbox, "Forgot password?" and "Register" links, rounded translucent card with `backdrop-filter` blur. It is static markup with no JavaScript or backend.
- **`desertt.html`**: a saved web page used as the source of the background image.

## Usage

Open `login.html` in a browser. Notes:

- Icons load from a Font Awesome kit via CDN, so an internet connection is needed.
- `login.css` references the background `./desertt_files/desert-6215516_1280.webp`, which is not in the repo; add your own image at that path or edit the `background-image` URL.
- The form tag in `login.html` is written as `<from>` (typo) so it is not a real form element.

## Tips

1. A `select` with the first option disabled will show that option as the default placeholder.
2. `<details><summary>Hi!!</summary></details>` is an excellent native replacement for accordions.
