# Kue: a fast, no-framework dictionary

**[Live demo](https://eynort.github.io/Kue/)** · Vanilla JavaScript · [Free Dictionary API](https://dictionaryapi.dev/)

![Kue screenshot](./screenshot.png)

Kue looks up any word and shows its definitions, examples, and phonetics,
using plain HTML, CSS, and JavaScript with no build step and no dependencies.

## Features

- Word lookup against the public [Free Dictionary API](https://dictionaryapi.dev/) (`fetch` + `async/await`)
- Loading, "not found", and empty states with their own illustrations
- Responsive layout, works on phones
- Zero dependencies: open `index.html` and it runs

## Run locally

```bash
git clone https://github.com/eynort/Kue.git
cd Kue
python3 -m http.server 8000   # or any static server
# open http://localhost:8000
```

## Project structure

| Path | What it is |
| :--- | :--- |
| `index.html` | Page markup |
| `app.js` | API calls and app flow |
| `js/ui.js` | DOM rendering |
| `css/styles.css` | Styles |
| `assets/resources/` | SVG illustrations for each state |

## License

[MIT](./LICENSE)

## Author

**Bryant Caballero**, Senior Full Stack Developer:
[portfolio](https://dev.criollolabs.com) ·
[LinkedIn](https://www.linkedin.com/in/bryantdev/) ·
[GitHub](https://github.com/eynort)

If you found it useful, a ⭐ helps others find it.
