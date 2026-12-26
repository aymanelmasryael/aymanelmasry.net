AYMANELMASRY.NET — STATIC GITHUB PAGES DEPLOYMENT

This is a standalone static website package. It does not require Wix, Wix Studio, Wix Velo, an iframe, or a Wix embed bridge.

FILES
- index.html: complete website (HTML, CSS and JavaScript).
- CNAME: custom domain declaration for aymanelmasry.net.
- manifest.json and favicon assets: site identity / PWA metadata.
- .nojekyll: disables GitHub Pages Jekyll processing.

DEPLOYMENT
1. Upload every file in this folder to the ROOT of the GitHub repository aymanelmasry.net.
2. Commit the files to the main branch.
3. In GitHub: repository Settings > Pages > Build and deployment: Deploy from a branch; select main and /(root).
4. Set the custom domain to aymanelmasry.net and enable Enforce HTTPS after DNS verification.
5. Configure the DNS records at Porkbun separately. Preserve existing MX and SPF records; do not delete mail records.

DOMAIN IDENTITY
The canonical URL, Open Graph URL and structured-data website URLs in index.html target https://aymanelmasry.net. The .me and other project links remain separate external destinations.

MEDIA NOTE
The portrait and two project images in the supplied source currently reference three static.wixstatic.com image URLs. This is not a Wix site integration or runtime dependency; however, those image files are still delivered by Wix's static media CDN. For complete media independence, replace those three URLs with original image files uploaded into this repository. The source images could not be downloaded in this environment, so they have not been fabricated or substituted.

No content sections or interactive features were intentionally removed. The unapproved small Hero label was left unchanged.
