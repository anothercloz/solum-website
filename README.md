# SOLUM — solum.life

Static one-page website for SOLUM, a Chinese heritage incense brand.

## What's in this folder

- `index.html` — the entire website (HTML/CSS/JS in one file, images embedded)
- `vercel.json` — Vercel config (clean URLs, no trailing slash)
- `robots.txt` — tells search engines they're welcome to crawl the site
- `sitemap.xml` — basic sitemap (single page for now; expand when blog is added)

## SEO & GEO (AI search visibility)

The site now includes:
- Full meta tags (title, description, keywords, canonical URL)
- Open Graph + Twitter Card tags (controls how links look when shared on social/messaging apps)
- Structured data (Schema.org JSON-LD) for: Organization, Product catalog, and FAQ — 
  this is what helps AI assistants (ChatGPT, Claude, Perplexity, Google AI Overviews) 
  understand and accurately cite Solum when answering questions like "Chinese incense brands for wholesale"
- `robots.txt` and `sitemap.xml` for search engine crawling

**One thing still needed:** the Open Graph tags reference `https://solum.life/og-image.jpg` — 
this image doesn't exist yet. Create a 1200×630px image (a hero product shot works well) 
and upload it to the same folder as `index.html`, named `og-image.jpg`. Without it, 
links shared on social media/WeChat/LinkedIn won't show a preview image.

## How to deploy on Vercel

### Option A — GitHub (recommended, easiest to update later)

1. Create a new repository on GitHub (e.g. `solum-website`)
2. Upload these two files (`index.html`, `vercel.json`) to the repo
   - Easiest way: on the repo page, click **"Add file" → "Upload files"**, drag both files in, commit
3. Go to [vercel.com](https://vercel.com), sign in with GitHub
4. Click **"Add New" → "Project"**, select your `solum-website` repo
5. Leave all settings as default (no framework, no build command needed) → click **Deploy**
6. Done — you'll get a live URL like `solum-website.vercel.app`

### Connect solum.life domain

1. In your Vercel project, go to **Settings → Domains**
2. Type `solum.life` and click **Add**
3. Vercel will show you DNS records to add (usually an A record and/or CNAME)
4. Go to wherever you registered `solum.life` (Namecheap, GoDaddy, etc.) → DNS settings
5. Add the records Vercel gave you
6. Wait 10 minutes–24 hours for DNS to propagate. Vercel auto-issues HTTPS once it verifies.

### Option B — Direct drag & drop (fastest, but harder to update)

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag this whole folder onto the page
3. Deploy — done in under a minute
4. Downside: future edits mean re-uploading the whole folder manually (no auto-deploy on change)

## Making future edits

- **Easiest**: come back here and ask Claude to make the change, then re-upload `index.html` to GitHub (or just ask Claude to give you the updated file each time)
- **Manual / small text changes**: open `index.html` in the GitHub web editor (pencil icon), edit, commit — Vercel auto-redeploys
- **Contact**: the site uses a direct `mailto:hello@solum.life` link (no third-party form service). Enquiries open in the visitor's email client, addressed to your inbox.

## Sections in the site

- Hero
- Brand story / lineage
- Products (Earth Series + Accord Series, 8 SKUs)
- Accord cities (Seoul, Kyoto, Chengdu, Yunnan)
- Materials & craft
- B2B / Wholesale (terms, partner types, sample kit)
- OEM / Manufacturing (white label, private label, custom formula, signature scent)
- Contact / enquiry form
- Footer
