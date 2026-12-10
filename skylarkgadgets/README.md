# Skylark Gadgets

A minimal, fast, single-page "Coming Soon" website. The page contains only the Coming Soon message.

## Files
- `index.html` — the only page shown to visitors.
- `vercel.json` — lightweight Vercel configuration and security headers.
- `Dockerfile` — builds the site as a small Nginx Alpine container for Coolify.
- `nginx.conf` — lightweight web-server configuration with gzip and basic security headers.

## Deploy with Vercel
1. Create a GitHub repository named `skylarkgadgets`.
2. Upload the contents of this folder to the repository root (so `index.html` and `vercel.json` are at the top level).
3. In Vercel, select **Add New → Project** and import the GitHub repository.
4. Set **Framework Preset** to **Other**.
5. Leave the Build Command empty and set the Output Directory to `.`. No install command is needed.
6. Click **Deploy**. Vercel will serve `index.html` as a static site.
7. To use a custom domain, open the project's **Settings → Domains**, add the domain, and follow the DNS records Vercel displays.

## Deploy with Coolify on Contabo
1. Create a GitHub repository named `skylarkgadgets`.
2. Upload the contents of this folder to the repository root.
3. In Coolify, choose **New Resource → Public Repository** (or the private-repository option if applicable) and connect the repository.
4. Select the **Dockerfile** build pack / Dockerfile deployment option.
5. Set the exposed port to `80` if Coolify does not detect it automatically.
6. Add your domain under the resource's Domains setting, using `https://`.
7. Point the domain's DNS A record to your Contabo VPS public IP; if using `www`, add the corresponding DNS record too.
8. Deploy and verify that Coolify provisions the HTTPS certificate after DNS has propagated.

No database, environment variables, Node.js runtime, or application build step is required for either platform.
