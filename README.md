# nomankhan.me

My personal site: **[nomankhan.me](https://nomankhan.me)**

One hand-written page: HTML, CSS and a little vanilla JavaScript. No framework, no build step. Hosted on Vercel.

- A short animated intro, then the page: about, experience, selected work, open source, talks and tech specs.
- Quiet motion: scroll reveals, a nav that follows the section you're reading, a cursor light on cards and a small pendulum simulation. All of it switches off under `prefers-reduced-motion`.
- Link preview card (`img/og.jpg`) and favicon for sharing.

## Run it locally

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

```sh
npx vercel@latest deploy --prod
```

`vercel.json` redirects `www.nomankhan.me` to `nomankhan.me`.
