# Manikanth Banka — Cloud & DevOps Portfolio

A responsive static portfolio built with plain HTML, CSS and JavaScript. It can be hosted on Amazon S3 static website hosting or behind CloudFront.

## Files
- `index.html` — page content and structure
- `styles.css` — responsive visual design
- `script.js` — mobile navigation, reveal effects and current year

## Preview locally
Open `index.html` in a browser. Internet access is needed for the Google Fonts; the page otherwise works without a build step.

## Deploy to S3
1. Create a dedicated S3 bucket with a globally unique name.
2. For a simple learning deployment, enable **Static website hosting** in the bucket properties and set the index document to `index.html`.
3. Upload `index.html`, `styles.css`, and `script.js` to the bucket root.
4. Configure the bucket's public-read access only if you intentionally choose the direct S3 website endpoint. This direct endpoint is HTTP-only.
5. Open the S3 website endpoint shown in the bucket's Static website hosting section.

For a more secure HTTPS setup, keep the bucket private and use CloudFront with Origin Access Control (OAC). CloudFront and optional DNS/domain services can incur charges; check current AWS pricing before enabling them. Do not create NAT gateways, EC2 instances, or other unrelated resources for this static site.

## Before publishing
- Verify dates, title and project descriptions.
- Add a professional email address only if you want it public.
- Add a resume link only after uploading the final resume to a stable public location.
