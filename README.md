# Astona Wholesale Website

A responsive static website ready for GitHub Pages.

## Publish with GitHub Pages

1. Create a GitHub repository and add these files at its root.
2. In the repository, open **Settings → Pages**.
3. Choose **Deploy from a branch**, then select the main branch and `/ (root)`.
4. In the domain provider's DNS settings:
   - Add a `CNAME` record for `www` pointing to `<your-github-username>.github.io`.
   - Add GitHub Pages `A` records for the root domain if you also want `astonawholesale.com` without `www`.
5. In GitHub Pages settings, set the custom domain to `www.astonawholesale.com` and enable HTTPS.

Before publishing, confirm that `sales@astonawholesale.com` is the correct contact email and update it in `index.html` if needed.
