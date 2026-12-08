# tabharbor.net

The Tab Harbor website, published free with GitHub Pages from the `main` branch.

| Page | File |
| --- | --- |
| Home | `index.html` |
| Privacy policy (linked from all three stores) | `privacy/index.html` |
| Support | `support/index.html` |
| Goodbye survey (opened by the extension on removal, v2.1.7+) | `goodbye/index.html` |

- `styles.css` and `assets/` hold the shared look and images. `CNAME` tells GitHub Pages the site's domain is tabharbor.net.
- Survey answers go to the `tab-harbor-feedback` function in Tab Harbor's Supabase project
  and are saved in the `tab_harbor_feedback` table (and emailed once `RESEND_API_KEY` is set).
- Domain and DNS: GoDaddy. The apex `@` has GitHub Pages' four A records; `www` is a CNAME to `heathenaz.github.io`.
- Moved here on December 8, 2026 from the previous host, with the page text unchanged except the new survey section of the privacy policy.

To change the site, edit the files and push to `main`; GitHub publishes within a minute or two.
