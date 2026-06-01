# NeuroVitals — Legal & Support site

Static HTML/CSS site hosting privacy policy, terms of use, and support page for the NeuroVitals iOS app. Designed to be served via GitHub Pages.

## Live URLs (after deploy)

- Hub: `https://<your-github-username>.github.io/nv-legal/`
- Privacy: `https://<your-github-username>.github.io/nv-legal/privacy.html`
- Terms: `https://<your-github-username>.github.io/nv-legal/terms.html`
- Support: `https://<your-github-username>.github.io/nv-legal/support.html`

Or with a custom domain (e.g. `legal.neurovitalsai.com`):
- `https://legal.neurovitalsai.com/privacy.html`

## Deploy in 3 minutes

### Option A — Brand new repo (recommended)

```bash
cd /Users/rickdeacon
mkdir -p nv-legal && cd nv-legal
# Drop the unzipped site files here, then:
git init
git add .
git commit -m "Initial NeuroVitals legal site"
gh repo create nv-legal --public --source=. --push
# Enable Pages:
gh api -X POST repos/:owner/nv-legal/pages \
  -f source[branch]=main -f source[path]=/
```

Or via the GitHub web UI:
1. Create a new public repo named `nv-legal`
2. Upload the contents of this folder
3. Settings → Pages → Source: `main` / `/ (root)` → Save
4. Wait ~60 seconds. Site is live at `https://<your-username>.github.io/nv-legal/`

### Option B — Custom subdomain on neurovitalsai.com

1. In your DNS host, add a CNAME:
   - Name: `legal`
   - Value: `<your-github-username>.github.io`
2. In the repo, create a file named `CNAME` containing exactly: `legal.neurovitalsai.com`
3. GitHub Pages → Custom domain → `legal.neurovitalsai.com` → Save → enable Enforce HTTPS

## What to plug into ASC

Once the URLs resolve over HTTPS, paste these into App Store Connect:

| ASC field | URL |
|---|---|
| Privacy Policy URL | `https://legal.neurovitalsai.com/privacy.html` |
| Terms of Use (EULA) | `https://legal.neurovitalsai.com/terms.html` |
| Support URL | `https://legal.neurovitalsai.com/support.html` |
| Marketing URL | `https://neurovitalsai.com` |

If you don't set up the custom domain, use the `<user>.github.io/nv-legal/...` form instead.

## Editing later

- All text lives in the `.html` files. No build step.
- Colors live in `:root` of `style.css`. Match the app: `#0B1B1A` bg, `#E5C266` gold-bright, `#B8A88F` gold, `#E8F0EF` text.
- After editing, `git push` and the site updates in ~60 seconds.

## Maintenance reminders

- Bump the "Last updated" date on `privacy.html` and `terms.html` whenever you change them.
- Apple requires the Privacy Policy URL on the App Store listing to **match** the data declared in App Privacy. If you add a new data category (e.g., camera, location), update both.
- Email aliases (`support@`, `privacy@`, `security@`, `legal@`) must actually deliver. Set them up with whoever hosts your email (Google Workspace, Fastmail, etc.) before submitting.
