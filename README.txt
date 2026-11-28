CLOUDOPTIMA SIMPLE STATIC WEBSITE

Minimal files:
- index.html: all HTML, CSS and JavaScript in one file
- assets/: logo SVGs and favicon only

Customize:
1) Replace assets/logo.svg and logo-light.svg with your logo, if needed.
2) Replace assets/favicon.svg with your favicon.
3) In index.html, search/replace EDIT_EMAIL_ADDRESS with your Gmail.
4) Replace EDIT_LINKEDIN_URL with your LinkedIn profile slug/URL.
5) Contact form currently opens a pre-filled mail draft (mailto). It is not a hosted form submission. For real direct submissions, connect Formspree or a backend.

S3:
Upload index.html and the assets folder to the S3 bucket root. Enable static website hosting with index document index.html. Do not upload the folder cloudoptima-simple itself; upload its contents.
