# Rayna Properties 3D Off-Plan Map

Target URL: **https://map.raynaproperties.com**

This repository is the master copy of the site. The `main` branch is always the version to deploy.

## What this is
A fully static site: plain HTML, CSS and JavaScript. No build step, no backend, no database, no API keys.
Deploy the repository root as-is.

## Files
```
index.html     The full 3D map (Dubai + Abu Dhabi). All CSS and JS are inline.
               Project data is the PROJECTS array and REPORTS object near the top of the script.
grounds.html   Standalone page for one project (The Grounds). Same code as index.html with const SOLO='grounds'.
img/           Renders, floor plans and site plans, referenced by relative paths (img/...).
```
External files loaded at runtime (CDN, must stay reachable; whitelist them if you add a CSP):
- three.js r128: https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js
- OrbitControls: https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js
- Google Fonts (Inter, Inter Tight): fonts.googleapis.com / fonts.gstatic.com

## Deploying to AWS
Any of these works. Pick whatever fits your existing AWS setup.

**Option A: AWS Amplify Hosting (simplest, auto-deploys on every push)**
1. Amplify console > Create new app > GitHub > select `himanshulaul1/rayna-map`, branch `main`.
2. Build settings: no build command, output directory = repository root (`/`).
3. Domain management > add `map.raynaproperties.com`. Amplify issues the SSL certificate and gives you the DNS record to add.
After this, every push to `main` goes live automatically.

**Option B: S3 + CloudFront**
1. S3 bucket (private) + CloudFront distribution with Origin Access Control, default root object `index.html`.
2. ACM certificate for `map.raynaproperties.com` in **us-east-1**, attached to the distribution.
3. Deploy (manually or from a GitHub Action on push to `main`):
   ```
   aws s3 sync . s3://<bucket> --delete --exclude ".git/*" --exclude "README.md"
   aws cloudfront create-invalidation --distribution-id <id> --paths "/*"
   ```

**Option C: existing EC2 / nginx server**
`git clone` the repo into the web root and run `git pull` to update. Make sure `.git/` is not served
(e.g. nginx `location ~ /\.git { deny all; }`). Serve `.html` as `text/html` with HTTPS on.

Optional: serve `grounds.html` at `/grounds` as well (clean URL).

## Domain (map.raynaproperties.com)
At whoever hosts DNS for raynaproperties.com:
- **Amplify / CloudFront:** CNAME `map` -> the hostname AWS gives you (or a Route 53 alias record if DNS is in Route 53).
- **Own server:** A record `map` -> the server's IP.

## Enquiry forms (need wiring: currently demo only)
There are two lead forms. Both validate and then show a thank-you message, but **send nothing yet**:
- Project panel form `#lead` (fields: nm name, ph phone/WhatsApp, em email, bd budget, pu purpose, ok consent). Submit handler: search for `$('lead')` in index.html.
- Investor report form `#rlead` (fields: nm, ph, em, un unit of interest, ok consent). Submit handler: search for `$('rlead')`.
In each handler, add a `fetch()` POST of the fields (plus the project name, available as `p.name`) to wherever leads should go: email (e.g. API Gateway + Lambda + SES), WhatsApp Business, or a CRM such as HubSpot. Then remove the "Preview: this form is not connected yet" note in the thank-you text. Apply the same change to grounds.html (or regenerate it from index.html by setting `const SOLO='grounds'`).

## Future updates
The map is still being edited (new projects are added one by one, and a News section is coming).
Rayna's updates are pushed to `main` in this repository as new commits, so:
- **Amplify:** nothing to do, it redeploys on each push.
- **S3 / server:** pull or re-run the sync after each push.

If you change the code yourself (for example to wire up the forms), commit it to this repository and tell Rayna,
so the next update is built on top of your change instead of overwriting it. Keep the change small and inside the
two submit handlers where possible.
