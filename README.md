# Astona Wholesale Website

A responsive static website ready for GitHub Pages.

## Publish with GitHub Pages and Namecheap

1. Create an empty public GitHub repository named `astona-wholesale-site`.
   Do not add a README, license, or `.gitignore` when creating it.
2. Push this local repository to GitHub.
3. In the GitHub repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Under **Custom domain**, enter `www.astonawholesale.com` and save.
7. In Namecheap, open **Domain List → Manage → Advanced DNS**.
8. Remove conflicting parking, redirect, `A`, or `CNAME` records for `@` and `www`, then add:

| Type | Host | Value | TTL |
| --- | --- | --- | --- |
| A Record | @ | 185.199.108.153 | Automatic |
| A Record | @ | 185.199.109.153 | Automatic |
| A Record | @ | 185.199.110.153 | Automatic |
| A Record | @ | 185.199.111.153 | Automatic |
| CNAME Record | www | `<your-github-username>.github.io` | Automatic |

9. Wait for DNS verification, then enable **Enforce HTTPS** in GitHub Pages settings.

DNS changes may take up to 24 hours. The included `CNAME` file already contains
`www.astonawholesale.com`.

Before publishing, confirm that `sales@astonawholesale.com` is the correct contact email and update it in `index.html` if needed.
