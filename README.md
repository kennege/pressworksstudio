# PressWorks Studio website

Static site for [pressworksstudio.com](https://pressworksstudio.com), moved off WordPress in December 2026. It is plain HTML and CSS with no build step, hosted free on GitHub Pages.

## Structure

The pages keep the old WordPress URLs so existing links still work.

| URL | File | Page |
| --- | --- | --- |
| `/` | `index.html` | Home |
| `/portfolio/` | `portfolio/index.html` | Portfolio |
| `/contact/` | `contact/index.html` | Price Guide |
| `/contact-2/` | `contact-2/index.html` | Contact form |
| `/thanks/` | `thanks/index.html` | Shown after the contact form is sent |
| any missing URL | `404.html` | Not found |

Other files:

- `style.css`: the one stylesheet for every page. The brand colours are set once at the top as CSS variables (navy, rust and gold, taken from the logo).
- `images/`: logo and portfolio images. `logo-mark.png` (header) and `logo-full.jpg` (home page) are trimmed copies of `logo.jpeg`.
- `fonts/`: the two web fonts, Fraunces for headings and Inter for text, served from the site itself.
- `CNAME`: tells GitHub Pages to serve the site at `pressworksstudio.com`. Do not delete it.
- `.nojekyll`: tells GitHub Pages to publish the files as they are.
- `robots.txt`, `sitemap.xml`: for search engines. Add any new page to `sitemap.xml`.

The header, menu and footer are copied into each page. To change the menu, edit it in every `index.html` and in `404.html`.

## Editing

1. Edit the HTML or CSS, or add images to `images/`.
2. Preview locally by running `python -m http.server` in the repo folder and opening http://localhost:8000. Links start with `/`, so opening the files directly in a browser will not load the styles.
3. Commit and push to `main`.

You can also edit a file straight on github.com with the pencil icon and commit to `main`.

## Deploying

GitHub Pages publishes the `main` branch from the repo root (Settings > Pages). Every push to `main` goes live within a minute or two. The Actions tab shows each deploy.

## Domain and DNS

The domain is registered with GoDaddy, which also hosts the DNS:

- `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (GitHub Pages).
- `CNAME` for `www`: `kennege.github.io`.

In Settings > Pages, the custom domain is `pressworksstudio.com` and **Enforce HTTPS** is on. If the domain check ever gets stuck, removing the custom domain and adding it back usually fixes it.

## Contact form

The form on `/contact-2/` posts to [Web3Forms](https://web3forms.com), which emails each message on and then sends the visitor to `/thanks/`. Before it works, replace `YOUR_ACCESS_KEY` in `contact-2/index.html` with the access key Web3Forms sends to pressworksstudio@gmail.com.
