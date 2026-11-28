<div align="center">

# ☁️ CloudOptima

**Make Every Cloud Investment Count.**

FinOps · DevOps · Cloud Cost Optimization · Cloud Architecture · Multi-Cloud Engineering

[![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=FF9900)](https://aws.amazon.com)
[![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com)
[![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)](https://cloud.google.com)
[![Static Website](https://img.shields.io/badge/Website-HTML%2FCSS%2FJS-0b1d30?style=flat-square)](#-project-structure)

</div>

---

## About

CloudOptima is a static corporate website concept for cloud consulting services. The site introduces FinOps, DevOps, cloud architecture, automation and cloud efficiency services.

The website is built using plain HTML, CSS and JavaScript. It has no framework, package installation or build step.

## Project Structure

```text
cloudoptima-website/
├── index.html       # Website markup, styles and JavaScript in one file
├── error.html      # Custom S3 website error page (upload separately if included)
└── assets/
    ├── logo.svg
    ├── logo-light.svg
    └── favicon.svg
```

> Keep the website files at the root of the S3 bucket (not inside an extra nested folder) when using S3 static website hosting.

## Features

- Responsive layout for desktop, tablet and mobile
- Premium navy, ivory and gold visual theme
- Animated hero graphic and scroll reveal effects
- Mobile navigation menu
- Service overview sections
- Company approach / process section
- Demonstration concept section, clearly labelled as non-client work
- Contact form with required-field and email validation
- Contact form prepares a pre-filled email draft using `mailto:`; it does not send or store form submissions itself
- LinkedIn and email contact links are editable placeholders
- Reduced-motion support
- No framework or build tooling required

## Quick Start

### Run locally

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/cloudoptima-website.git
cd cloudoptima-website
```

Open `index.html` in your browser, or start a simple local server:


```bash
python3 -m http.server 8080
```

Then visit <http://localhost:8080>.

## Customize Before Publishing

Open `index.html` and replace these placeholder values:

| Find | Replace with |
|---|---|
| `EDIT_EMAIL_ADDRESS` | Your business email address |
| `EDIT_LINKEDIN_URL` | Your LinkedIn profile or company-page URL slug |
| CloudOptima logo files in `assets/` | Your final logo versions, if needed |
| `assets/favicon.svg` | Your favicon |

The contact form opens the visitor's email app with a pre-filled message. For a form that submits directly from the website, connect a form service (for example, Formspree or Web3Forms) or a backend endpoint before production.

## Deploy to Amazon S3 Static Website Hosting

1. Create a dedicated S3 bucket with a globally unique name.
2. Upload `index.html`, `error.html` (if used), and the contents of `assets/` to the bucket root.
3. In **Properties → Static website hosting**, enable website hosting.
4. Set the index document to `index.html`.
5. Set the error document to `error.html` if the custom error page is uploaded.
6. Configure public read access only for this dedicated static website bucket, using the S3 website-hosting permissions/policy appropriate for your setup.
7. Open the bucket website endpoint and test the site.

> S3 website endpoints use HTTP. For HTTPS and a custom domain, use CloudFront in front of S3. For a production setup, prefer CloudFront with a private S3 origin rather than making the bucket publicly readable.

## Git Workflow

After making edits:

```bash
git add .
git commit -m "Update CloudOptima website"
git push
```

## Before Going Live

- [ ] Replace email placeholder with the real business email
- [ ] Replace LinkedIn placeholder with the correct link
- [ ] Confirm logo and favicon files
- [ ] Upload all files at the S3 bucket root
- [ ] Confirm S3 index and error document settings
- [ ] Test navigation on mobile and desktop
- [ ] Test contact form fields and the email-draft behavior
- [ ] Confirm all external links and page content
- [ ] Add HTTPS through CloudFront if using a public production domain

## License

This project is intended for CloudOptima's website. All rights reserved unless a separate license is added.
