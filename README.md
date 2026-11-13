# image-generation

This repository is named image-generation, but it does not contain an image-generation model or pipeline. It contains a single React component, `Uniqlo Image Scraper`, that fetches a product listing page (through public CORS proxies), parses the HTML, and collects image URLs.

You can scrape a page, preview images, download them one at a time or all at once, copy URLs, or export them as JSON. The default URL in the component is an Eddie Bauer category page, not a Uniqlo URL. Debug status messages show which proxy was tried and how many characters were returned.

## Features

- Paste a page URL and scrape image URLs from the HTML
- Tries several CORS proxies if one fails
- Preview, save, view, copy, and export results

## Tech stack

- React (function component with hooks)
- `lucide-react` for icons

## Getting started

There is no `package.json` or app shell in this repository, so the component cannot be started on its own. To try it, add the file to a React or Next.js project, install `lucide-react`, and render `UniqloImageScraper`.

The filename has spaces and no extension (`Uniqlo Image Scraper`). Renaming it to something like `UniqloImageScraper.jsx` will make it easier to import.

A short note in this README (and a rename of the repo, if you want) would help match the name to what the code actually does.
