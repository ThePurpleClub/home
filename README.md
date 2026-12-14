# The Purple Club

**Live site: [https://thepurpleclub.github.io/home](https://thepurpleclub.github.io/home)**

The Purple Club is Monica's personal blog about birds, people, and places, in English, 日本語, and 繁體中文. Posts are grouped into categories, and the home page features a bird of the month with a recording. The site also has an about page, a photo gallery (her own photos, plus endangered birds), a sightings map, a bird quiz (calls, photos, or both), a contact form, an RSS page, and In Memoriam.

## Screenshots

![Home page, with the menu open, a harpy eagle welcome photo, the December bird of the month, and the start of the Wild Birds posts](docs/screenshots/home.jpg)

![The Secretary Bird post: header photo, title, listen button, and the opening of the article](docs/screenshots/secretary-bird.jpg)

![Gallery on the My photos tab, with a Canada goose in the sidebar and a grid of bird photos](docs/screenshots/gallery.jpg)

![Sightings map with feather pins, and a Eurasian Coot sighting at Kensington Gardens listed below](docs/screenshots/sightings.jpg)

## Tech stack

A single-page app written with Preact and htm (the standalone bundle in `app/lib/htm-preact.js`), loaded as ES modules with no compile step. Posts and categories come from a Google Spreadsheet; each post's body is a Google Doc. The sightings map uses Leaflet. Comments use Disqus. The site is hosted on GitHub Pages. On publish, `scripts/build_static.py` builds the RSS feed, the gallery data, and a small preview page for each post.

## Run locally

```sh
npm run start
```

That script runs `node ./dev/server.js`, which serves the site at [http://localhost:8080/](http://localhost:8080/). The server uses only Node's built-in modules.

`npm run format` formats JavaScript with Prettier. Install the devDependency first with `npm install`.

## Project structure

- `index.html` — page shell
- `app/` — routes, components, and data (`app/data/birds.js` holds the bird of the month, call recordings, and sightings pins)
- `assets/` — images
- `conf.js` — spreadsheet id and other site settings
- `dev/server.js` — local static server (`npm run start`)
- `scripts/build_static.py` — RSS feed, gallery, and post preview pages, generated when the site is published
- `404.html` — GitHub Pages fallback that keeps deep links on the single-page app

## License

MIT. See [LICENSE](LICENSE).
