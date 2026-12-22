# BDDPA: Web Frontend

Public site and admin panel for the Bhola District Dental Practitioners Association.

**Live site:** [bddpa.pro.bd](https://bddpa.pro.bd) · **API:** [backend](https://github.com/tahmidhabib2002/backend)

## Features

- Searchable member directory with public profiles
- Online membership registration
- Member verification lookup
- Notices, events and executive committee pages
- Admin panel behind a login

## Built with

A single-page app in plain JavaScript with Tailwind CSS (CDN) and Lucide icons. There is no build step.

## Run locally

```bash
npx serve .
```

The API address is set by `window.API_BASE` at the top of `js/app.js`.

## Structure

| Path | Contents |
| --- | --- |
| `index.html` | App shell |
| `js/app.js` | Routing, API calls and page logic |
| `js/components.js` | Page templates |
| `css/style.css` | Custom styles |

Built and maintained by [Tahmid Habib](https://github.com/tahmidhabib2002).
