# Arches Labs — landing page

Static site whose only job is to get businesses that keep their data in-house (led by
defense teams on air-gapped networks) to book a 30-minute discovery call about AI agents
on hardware they own. One page, at `/`. No build step, no framework. Plain HTML, the
shared CSS file plus the page's own look, and small progressive-enhancement JS files (the
page works with all of them off).

The hunting-ranch (`/`) and cattle-ranch (`/cattle/`) pages were removed on 2026-11-30;
they are in git history. The local AI page moved from `/local-ai/` to `/`, and
`local-ai/index.html` is now a small redirect so old links keep working.

```
index.html               the local AI page: config block at the top of <head>
local-ai/index.html      redirect from the old /local-ai/ address to /
assets/css/styles.css    shared base styles
assets/css/local-ai.css  the page's own dark look, loaded after styles.css
assets/js/enhance.js     optional: link sync, topic tagging, on-page form submit
assets/js/contours.js    optional: the drifting contour map (canvas). Holds still for
                         prefers-reduced-motion and has a Pause map button; with JS off the page
                         shows assets/img/contours.svg instead
assets/js/demos.js       optional: plays the sample-job demo (it also still holds the old
                         ranch pages' scenes, which simply never run)
assets/img/              logo, favicons, contours.svg, local-ai-og-cover.jpg
tools/make-contours.js   redraws assets/img/contours.svg (the no-JS map) with contours.js's own code:
                         `node tools/make-contours.js` after changing its SEED, SCALE, or STEP
tools/make-images.sh     photo processing for the old ranch pages (not needed now)
robots.txt  sitemap.xml  .nojekyll
IMAGE_CREDITS.md         image sources
```

## Run locally

From the repo root:

```
python3 tools/serve.py
# then open http://localhost:8000
```

`tools/serve.py` is `python3 -m http.server` with caching turned off. Use it instead of
the plain server: that one sends no cache header, so Chrome keeps showing old copies of
the pages and `styles.css` for hours after they change (new sections look missing or
unstyled). If you do use the plain server, hard-reload with Cmd+Shift+R.

Opening `index.html` directly with `file://` mostly works too, but a server matches
production and lets the form's `fetch` path run.

## Deploy (GitHub Pages)

1. Push to `main`.
2. Repo **Settings → Pages → Build and deployment**: Source = **Deploy from a branch**,
   Branch = **main**, folder = **/ (root)**. Save.
3. Wait for the green check, then load the Pages URL.

`.nojekyll` is included so Pages serves `assets/` untouched. No Actions workflow needed.
Netlify / Vercel / Cloudflare Pages also work with no settings — point them at the repo,
no build command, publish directory = root.

## Fill before going live

Everything below is marked `REPLACE_ME` in the files.

**In `index.html` — config block at the top of `<head>` (change value in the HTML comment,
the `<script id="site-config">`, AND the visible markup where noted):**

| Value | Where | Notes |
|---|---|---|
| `CAL_URL` | `site-config` script + every `a[data-book]` href + booking link in Contact | **Set:** `https://calendar.app.google/qBJynKzATiRonKVb9` (Google Calendar appointment page). Buttons use the plain link; Google drops any `?topic=`/`utm` params. |
| `FORM_ENDPOINT` | `site-config` script + `<form action="…">` | **Set:** `https://formsubmit.co/phdeyoung@gmail.com` (FormSubmit, no account). Notes go to phdeyoung@gmail.com with a copy to parkerpiombo@gmail.com (hidden `_cc` field; `_subject` and `_template` set the email subject and layout). The first submission sends an "Activate Form" email to phdeyoung@gmail.com; nothing is delivered until it's clicked. With JS on, `enhance.js` posts JSON to `formsubmit.co/ajax/…`; with JS off the browser posts to the plain URL and FormSubmit shows a captcha, then its own thank-you page. |
| `SITE_URL` | `<link rel="canonical">`, `og:url`, `twitter:url`, `og:image`/`twitter:image` | Also update `robots.txt`, `sitemap.xml`, and the canonical link in `local-ai/index.html` to the same domain. The share image is `local-ai-og-cover.jpg`, a 1200x630 card of the hero drawn on the contour map. |
| `ANALYTICS_ID` | `site-config` script + commented snippet before `</body>` | Optional. Uncomment the snippet only if you want analytics. |

**Images.** The page uses no photos: the logo (`logo-mark`, cut from the logo art with a
transparent background; `logo-text` and `logo-arches-labs` are kept as masters), the
favicons built from the mark, `contours.svg`, and `local-ai-og-cover.jpg`.

## The research tag (why each section has its own CTA)

Every "book" button carries a `data-topic` (`ai-header`, `ai-intro`, `ai-contact`,
`ai-footer`), the form defaults to `ai-general`, and emails arrive with the subject "New
note from the Arches Labs local AI page". Bookings go to a Google Calendar
appointment page, which doesn't record `topic=` or UTM params, so the booking itself
won't say which section sent the visitor; ask on the call. The contact form still
carries the signal in its hidden `topic` field, set from whichever section's "or send us
a note" link the visitor used (defaults to `site-general` with JS off). If you move to
Cal.com or Calendly later, add `?topic=…&utm_medium=…` back to the `data-book` links.

## Accessibility / quality

Responsive from 320px. Semantic landmarks, single `h1`, ordered headings, labeled
inputs, visible keyboard focus, `prefers-reduced-motion` respected for page transitions (the demos still autoplay; each has a Pause/Play button), AA contrast, Open
Graph + Twitter card tags, SVG + PNG favicons. Works fully with JavaScript disabled —
all links resolve and the form submits natively to `FORM_ENDPOINT`.
