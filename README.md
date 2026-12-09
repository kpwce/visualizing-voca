# Visualizing Voca: From Metadata to Metapoetry

Authors: Alysa Meng, Maryelizabeth Koepele

This website, containing interactive data essays, was developed for the Fall 2026 offering of Cultural Heritage Informatics (LIS 549) at the University of Arizona.

## Abstract 

Metadata (data about data) is important for search and discovery in poetry archives to bridge the gap between the ineffable nature of poetry and how people find poems in practice.

This project examines metadata in Voca, the University of Arizona’s digitized collection of poetry readings curated by the Poetry Center. Readings are further broken into tracks (audio segments of a reading).

Specifically, we ask the following:
1. How do topic tags reflect literary work, people, and processes?
2. What content types of audiovisual tracks exist in readings?
3. In what contexts do uncollected work (work not published in a poetry collection) appear in readings?
4. How can people creatively engage with the metadata in Voca?


## Building with Astro

This website (built with [Astro](https://docs.astro.build)) was created from the Astro Starter Kit (Blog) as follows:

```sh
npm create astro@latest -- --template blog
```

## Project Structure


```text
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── content/
│   ├── layouts/
│   └── pages/
├── web_scraping
├── astro.config.mjs
├── README.md
├── package.json
└── tsconfig.json
```

## Commands


| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

