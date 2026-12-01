# gattanasio.cc

Source of [gattanasio.cc](https://gattanasio.cc), the academic website of Giuseppe Attanasio. It is a [Hugo](https://gohugo.io) site using the Wowchemy Academic theme (v5.3.0), hosted on Netlify and served through Cloudflare.

- [How the site is served](#how-the-site-is-served)
- [Repository layout](#repository-layout)
- [Local preview](#local-preview)
- [Usage and click tracking](#usage-and-click-tracking)
- [Search and SEO](#search-and-seo)
- [Credits](#credits)

## How the site is served

```text
push to master  →  Netlify builds and hosts  →  Cloudflare DNS and proxy  →  visitor
```

- **Netlify** builds with Hugo 0.87.0 and publishes `public/`, as set in [netlify.toml](netlify.toml). A push to `master` is live in about a minute.
- **Cloudflare** manages DNS and proxies the traffic. `http://` and `www.` redirect to `https://gattanasio.cc`.

Cloudflare changes some of what visitors receive, so the repository alone does not show everything on the live site:

| Change | Detail |
|---|---|
| Web Analytics script | Injected for visitors outside the EU (see below) |
| Email obfuscation | Adds a script that decodes email addresses in the browser |
| `robots.txt` | Prepends a managed block that disallows AI training crawlers, and also Baiduspider and PetalBot (search crawlers for Baidu and Petal Search) |

## Repository layout

| Path | Contents |
|---|---|
| `content/` | Home sections, publications, talks, projects, posts and other pages |
| `config/_default/` | Site settings (`config.yaml`), menus and theme parameters (`params.yaml`) |
| `layouts/partials/custom_head.html` | Visitor counter and click tracking |
| `static/uploads/` | CV and other PDFs |
| `netlify.toml` | Build settings |
| `go.mod` | The theme, pulled in as a Hugo module (no copy lives in this repository) |

## Local preview

Netlify uses Hugo **0.87.0**. Use that version locally, with Go installed so Hugo can fetch the theme:

```bash
hugo server --disableFastRender
```

`view.sh` also passes `--i18n-warnings`, which newer Hugo versions reject (checked with 0.170.0). Building this theme with a newer Hugo has not been tried.

The visitor counter does not load under `hugo server`.

## Usage and click tracking

### Overview

| Tool | What it tells you | How it collects | Where to look |
|---|---|---|---|
| GoatCounter | Page views, referrers, browsers, location, screen size, PDF clicks | Script in the page head | [g8a9.goatcounter.com](https://g8a9.goatcounter.com) |
| Cloudflare Web Analytics | Page views, visits, page performance | Script injected by Cloudflare, not for EU visitors | Cloudflare → Web Analytics → `gattanasio.cc` |
| Cloudflare traffic analytics | Requests, visitors by IP address, countries; bots included | At Cloudflare's edge, no script. No per-URL breakdown on the Free plan | Cloudflare → `gattanasio.cc` → Analytics |
| Google Search Console | Search queries, impressions, clicks, indexing | Google Search data, no script | [Search Console](https://search.google.com/search-console), property `gattanasio.cc` |
| Netlify Web Analytics | Server-side page views | Netlify server logs, only if enabled | Not checked whether it is enabled; see the Netlify dashboard |

How far back the data goes:

- **GoatCounter:** set by "Data retention in days" in the site settings (`0` means never delete).
- **Cloudflare Web Analytics:** six months.
- **Search Console:** 16 months.

GoatCounter and Cloudflare Web Analytics both count visitors outside the EU, so do not add their numbers together.

### GoatCounter: pages and clicks

| Setting | Where |
|---|---|
| Site code | `marketing.goatcounter` in [params.yaml](config/_default/params.yaml), currently `g8a9`. An empty value turns the counter off. |
| Script | [custom_head.html](layouts/partials/custom_head.html), which the theme includes in the page head |
| When it loads | Production builds only |

**Page views** are recorded automatically by GoatCounter's `count.js`.

**PDF clicks** are recorded as events by a short script in `custom_head.html`. It matches links whose path ends in `.pdf` (any letter case) and arXiv `/pdf/` links. Left and middle clicks count; right clicks do not.

Events are named after the file, without any query string or `#fragment`:

| Link clicked | Event name |
|---|---|
| `/uploads/cv.pdf` (a file on this site) | `uploads/cv.pdf` |
| `https://arxiv.org/pdf/2108.08688.pdf` (another site) | `arxiv.org/pdf/2108.08688.pdf` |

To record clicks on some other link, add `data-goatcounter-click="a-name"` to its `<a>` element.

**Not counted:**

- A PDF opened directly from another website, a search result or an email, because no page script runs.
- Links that lead to an abstract or publisher page instead of a PDF. This currently applies to `2022-diachronic`, `2022-ferret` and `2022-contrastive-language-vision-fashion-concepts`.
- Other outbound links.
- Visitors whose ad blocker stops the script.
- `/admin/` and `/slides/example/`, which do not load the counter.

Netlify deploy previews are also production builds, so visits to them are likely counted (not tested).

**Excluding your own visits:** open `https://gattanasio.cc/#toggle-goatcounter` once in each browser you use.

### Checking that tracking works

Do this after changing `custom_head.html` or updating the theme. Use a browser with no ad blocker that you have *not* excluded with the toggle above.

1. Open the site with the developer tools' Network tab showing. Look for a request to `g8a9.goatcounter.com/count`.
2. Click **CV** in the menu.
3. In the GoatCounter dashboard, the visit and the `uploads/cv.pdf` event should appear within about 10 seconds.

### Cloudflare Web Analytics

It uses automatic setup, set to **Enable, excluding visitor data in the EU** (as of 2026-12-01). Nothing in this repository controls it. To change or disable it, go to Cloudflare → Web Analytics → `gattanasio.cc` → Manage site.

### Privacy

- GoatCounter and Cloudflare state that their analytics use no cookies.
- The theme can also load Google Analytics or Microsoft Clarity from the `marketing` settings. Both set cookies, and the theme's cookie banner (`privacy_pack`) is only a notice: it does not hold them back until a visitor agrees.
- Besides the analytics services, visitors' browsers contact Google Fonts, Gravatar, cdnjs and, on the home page, Netlify Identity. The demo slide deck at `/slides/example/` also loads files from jsDelivr.

## Search and SEO

**Search Console**

- The `gattanasio.cc` domain property was verified on 2026-12-01 with a `google-site-verification` TXT record on the root domain in Cloudflare DNS. **Keep that record**, or verification is lost.
- `https://gattanasio.cc/sitemap.xml` was submitted the same day. Hugo regenerates it on every build.
- Right after submission the Sitemaps report said "Couldn't fetch", although the file loaded and Google's live URL test passed. If it still says so after a few days, resubmit it.

**What the theme provides:** meta description, Open Graph and Twitter card tags, canonical URL, RSS, `sitemap.xml` and JSON-LD structured data.

**Known gaps:**

- The home page title is only "Giuseppe's Website".
- `description` in `params.yaml` is empty, so the home page description falls back to the author's role.
- The home page's structured data describes a `WebSite`, not a `Person`.

## Credits

Started from the Wowchemy Hugo Academic template. MIT License, copyright George Cushen; see [LICENSE.md](LICENSE.md).
