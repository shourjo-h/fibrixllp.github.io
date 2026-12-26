# Fibrix Broadband - Website

Official website for **[fibrix.net](https://fibrix.net)** - Fibrix Broadband, a broadband internet, IPTV, and networking hardware provider based in Joynagar Mojilpur, South 24 Parganas, West Bengal.

**Fibrix Broadband** is the brand name of **Fibrix LLP** (LLP ID: ACT-8822).

## Pages

| Page | File | Description |
|------|------|-------------|
| Home | `index.html` | Hero, services, broadband plan comparison, OTT platforms, IPTV packages, hardware catalog, CTA |
| About Us | `about.html` | Company info, team, mission ("Internet for All"), vision, values |
| Contact Us | `contact.html` | Contact form (Google Form integration) & company details |
| Privacy Policy | `privacy-policy.html` | Data collection, usage, and privacy practices |
| Terms & Conditions | `terms.html` | Service terms for broadband & hardware |
| Refund Policy | `refund-policy.html` | Refund & cancellation for services & hardware |
| Blog | `blog.html` | Blog listing page with latest posts (Jekyll Liquid loop) |
| Blog Posts | `_posts/*.md` | Markdown blog articles (Jekyll + Sveltia CMS) |

## Broadband Plans

The comparison shows total prices for **Monthly**, **Quarterly (90 days)**, **Half-Yearly (180 days)**, and **Yearly (365 days)** plans. Filter by billing term or package.

### Monthly Plans

| Plan | Speed | Price (incl. GST) |
|------|-------|--------------------|
| Connect 40 | 40 Mbps | ₹330/mo |
| Family 60 | 60 Mbps | ₹430/mo |
| Power 80 (Most Popular) | 80 Mbps | ₹530/mo |
| Turbo 100 | 100 Mbps | ₹600/mo |
| OTT + 30 | 30 Mbps | ₹550/mo |
| OTT + 60 | 60 Mbps | ₹650/mo |
| OTT + 80 | 80 Mbps | ₹750/mo |
| OTT + 100 | 100 Mbps | ₹820/mo |

Additional quarterly, half-yearly, and yearly pricing available on the website.

## IPTV Packages

| Package | Channels | Price (incl. GST) |
|---------|----------|--------------------|
| HD | 49 | ₹90/mo |
| HD+ | 56 | ₹120/mo |
| ACE HD | 74 | ₹150/mo |
| AXEL HD (Popular) | 95 | ₹200/mo |

Each package is available in 4 regional variants: Hindi, Marathi, Gujarati & Bangla. Channel lists are grouped by category (Entertainment, Movies, Kids, Sports, Infotainment, News, etc.) with expandable dropdowns. Channel data sourced from `iptvchannel.csv`.

### Channel Search

A search bar above the IPTV cards lets users find any channel and see which packs include it. Typing a channel name (min 2 chars) displays a results table with ✓/✗ availability across all 4 packages, helping users decide which pack to choose.

## OTT Platforms

Included with select broadband plans:

- **Premium OTT Pack** — 29 platforms
- **Prime Plus OTT Pack** — 27 platforms

## Networking Hardware

Listed as a catalog (no e-commerce): Routers & Switches, ONU/ONT Devices, GPON/EPON OLT, Fiber Optic Cables, Patch Cords & Connectors, Set-Top Boxes.

## Project Structure

```
fibrixllp.github.io/
├── _config.yml                 (Jekyll configuration)
├── _data/
│   └── authors/                (Author records managed by the CMS)
├── _includes/
│   ├── head.html               (Parameterised <head> with SEO)
│   ├── header.html             (Nav with active page detection)
│   ├── footer.html             (4-column footer)
│   ├── scripts.html            (Common JS: menu, header, loader, dark mode)
│   ├── broadband-plans.html    (Filterable billing-term/package comparison)
│   ├── jsonld-homepage.html    (LocalBusiness structured data)
│   ├── reading-time.html       (Auto reading time calc)
│   ├── share-buttons.html      (WhatsApp, Facebook, X sharing)
│   └── related-posts.html      (2 related posts by category)
├── _layouts/
│   ├── default.html            (Base HTML shell)
│   ├── page.html               (Standard pages with page-header)
│   └── post.html               (Blog post with author, tags, sharing)
├── _posts/
│   ├── 2026-01-15-welcome-to-fibrix-broadband.md
│   ├── 2026-01-20-choosing-the-right-broadband-plan.md
│   └── 2026-01-28-what-is-iptv-and-why-you-need-it.md
├── admin/
│   ├── index.html              (Sveltia CMS admin panel)
│   └── config.yml              (CMS collections & fields)
├── assets/
│   ├── css/
│   │   └── style.css
│   └── images/
│       ├── authors/            (Author avatars)
│       ├── blog/               (Blog featured images)
│       ├── logo2-horizontal.png (Header & footer wordmark)
│       └── logo2-primary.png   (Favicon & app icons)
├── data/
│   └── iptvchannel.csv         (IPTV channel data source)
├── index.html
├── about.html
├── contact.html
├── blog.html                   (Liquid loop for post cards)
├── privacy-policy.html
├── terms.html
├── refund-policy.html
├── feed.xml                    (RSS feed — auto-generated)
├── Gemfile                     (Jekyll dependencies)
├── manifest.json               (PWA manifest)
├── sw.js                       (Service worker)
├── robots.txt
├── sitemap.xml                 (Auto-generated with Liquid)
└── README.md
```

## Logos

- **Header / Footer:** `assets/images/logo2-horizontal.png`
- **Favicon / App icons:** `assets/images/logo2-primary.png`

## Contact Form

The contact form submits to a Google Form via `fetch` (no-cors POST). Entry IDs:

| Website Field | Google Form Entry ID |
|---------------|----------------------|
| First Name | `entry.1423676904` |
| Last Name | `entry.1657985535` |
| Email Address | `entry.291522330` |
| Phone Number | `entry.350177398` |
| Subject | `entry.1065936945` |
| Message | `entry.1467988090` |

## Customer Portal (MyFibrix)

Account management and bill payments are handled at **[my.fibrix.net](https://my.fibrix.net)**. The site links to it from the header nav, footer quick links, and homepage CTA.

## UI Features

- **Collapsible header** — hides on scroll down, shows on scroll up (all pages, all screen sizes)
- **Navigation** — Home, IPTV, OTT, About Us, Contact Us, Blog (IPTV & OTT link to homepage anchors from other pages)
- **Dark mode** — moon/sun toggle in header, persisted via localStorage, respects `prefers-color-scheme`
- **Page loader** — spinner overlay that fades out on page load
- **Scroll reveal** — sections animate in as they enter the viewport (IntersectionObserver)
- **Broadband comparison** — filter by billing term and package to compare speed and total price
- **OTT platform tabs** — Premium / Prime Plus toggle with text-only grid
- **IPTV expandable cards** — "View Channel List" button reveals categorised channel grid per package
- **IPTV channel search** — real-time search bar to look up any channel across all 4 packs with ✓/✗ availability table
- **Hardware list cards** — numbered cards with red accent border, no images
- **WhatsApp integration** — floating chat button on all pages
- **Mobile-first responsive** — hamburger nav, stacked grids, optimised touch targets
- **Blog** — Jekyll-powered blog with multi-author support, reading time, social sharing, related posts, tags, and featured images
- **Sveltia CMS** — visual blog editor at `/admin/` for creating and editing posts via GitHub
- **PWA installable** — manifest.json + service worker for offline caching and Add to Home Screen

## Hosting & Deployment

The public site is generated with Jekyll and served as static files by Nginx on the Debian 12 VM `robimobile`. Cloudflare proxies public traffic and provides HTTPS. GitHub is the source repository and CMS backend; GitHub Pages is no longer the production origin.

- **Source repository:** `shourjo-h/fibrixllp.github.io`, branch `main`
- **Source checkout:** `/opt/fibrix/landing`
- **Jekyll build output:** `/opt/fibrix/build`
- **Nginx document root:** `/var/www/fibrix/current`, a symlink to a release directory
- **Cloudflare Origin certificate:** `/etc/ssl/cloudflare/fibrix.net/origin.crt` and `origin.key`
- **Cloudflare SSL mode:** Full (strict)

Fibrix uses its own Nginx virtual hosts on ports 80 and 443. The same Nginx instance also serves the Rabi Mobile application; its existing upstreams are separate and must not be changed for Fibrix deployments. Fibrix is static and has no application upstream port.

### DNS and Related Hosts

- `fibrix.net`: proxied A/AAAA records point to the VM.
- `www.fibrix.net`: proxied CNAME to `fibrix.net`; redirects to the apex hostname.
- `fibrixllp.org` and `www.fibrixllp.org`: proxied aliases that permanently redirect to `fibrix.net`.
- `info@fibrixllp.org`: email remains on the old domain; keep its MX, SPF, DKIM, and DMARC records intact.
- `my.fibrix.net`: customer portal CNAME to `portal.jazenetworks.com`, DNS-only.

### Manual Deployment

There is no automatic production deploy workflow. From a root shell on the VM, pull the private repository with its read-only deploy key, build Jekyll as `fibrix-deploy`, and publish the build to a timestamped release. Nginx serves the `current` symlink, so deployment does not require an Nginx reload.

```bash
sudo -u fibrix-deploy env \
	GIT_SSH_COMMAND='ssh -i /opt/fibrix/.ssh/github_deploy_key -o IdentitiesOnly=yes' \
	git -C /opt/fibrix/landing pull --ff-only origin main

sudo -u fibrix-deploy -H bash -lc \
	'cd /opt/fibrix/landing && bundle exec jekyll build --destination /opt/fibrix/build'

release="$(date -u +%Y%m%d-%H%M%S)"
sudo install -d -o fibrix-deploy -g www-data -m 755 "/var/www/fibrix/releases/$release"
sudo cp -a /opt/fibrix/build/. "/var/www/fibrix/releases/$release/"
sudo chown -R fibrix-deploy:www-data "/var/www/fibrix/releases/$release"
sudo find "/var/www/fibrix/releases/$release" -type d -exec chmod 755 {} +
sudo find "/var/www/fibrix/releases/$release" -type f -exec chmod 644 {} +
sudo rm -f /var/www/fibrix/current.next
sudo ln -s "releases/$release" /var/www/fibrix/current.next
sudo mv -Tf /var/www/fibrix/current.next /var/www/fibrix/current
```

After deploying, check `https://fibrix.net/`, `/robots.txt`, and `/sitemap.xml`. To roll back, repoint `current` to a previous release under `/var/www/fibrix/releases/`.

### Current Cutover Status

The VM serves the built site directly with valid HTTPS. As of 2026-12-26, the proxied public site is returning Cloudflare error 525 while the direct origin returns 200. Resolve the Cloudflare-to-origin TLS handshake before considering the public cutover complete.

## SEO

- `robots.txt` — allows all crawlers, points to sitemap
- `sitemap.xml` — all pages + auto-generated blog post URLs via Liquid
- `feed.xml` — RSS feed for blog posts
- `<link rel="canonical">` on every page
- Open Graph meta tags on all pages (title, description, type, url, image, site_name)
- Twitter Card meta tags on all pages (summary_large_image)
- JSON-LD LocalBusiness structured data on homepage (name, address, phone, services, area served)
- Semantic `<title>` tags per page

## Customisation

- **Broadband plans & pricing:** Edit the plan rows in `_includes/broadband-plans.html`.
- **IPTV packages:** Edit IPTV cards in `index.html` (inside `#iptv` section); update `data/iptvchannel.csv` for reference
- **Brand color:** `#c11111` — edit CSS variables in `assets/css/style.css`
- **Contact form:** Update Google Form entry IDs in `contact.html` if form fields change

## Tech Stack

- **Jekyll** — static site generator, built on the VM
- **Sveltia CMS** — visual content management (GitHub backend, Cloudflare Worker authentication)
- HTML5 + CSS3 + vanilla JavaScript
- Google Fonts (Inter, weights 400–800)
- Nginx on Debian 12, behind Cloudflare
- Google Forms backend for contact form
- PWA (Progressive Web App) with service worker (`sw.js`) and `manifest.json`
- RSS feed (`feed.xml`)

## Team

- **Papia Banerjee** — Partner
- **Jibesh Mahato** — Partner
