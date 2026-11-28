<div align="center">

# ☁️ CloudOptmia

**Cut cloud costs by up to 40% — without slowing your teams down.**

FinOps · Cloud Security · Customized MCP · Multi-Cloud Engineering

[![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=FF9900)](https://aws.amazon.com)
[![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com)
[![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)](https://cloud.google.com)
[![License](https://img.shields.io/badge/License-Proprietary-c6a66b?style=flat-square)](#-license)
[![Static Site](https://img.shields.io/badge/Build-Zero_Config-0b1d30?style=flat-square)](#-quick-start)

[Website](https://cloudoptmia.com) · [LinkedIn](https://www.linkedin.com/in/mohit-upreti-45268617/) · [Contact](mailto:cloudoptmia@gmail.com)

</div>

---

<div align="center">

### 📊 The 40% Promise

| 💰 Rightsize | 📈 Commitments | 🏗️ Architecture | 🛡️ Governance |
|:---:|:---:|:---:|:---:|
| Eliminate idle & orphaned resources | Plan RIs / savings plans to real usage | Redesign wasteful patterns | Tagging, budgets & show-back |
| **Fastest wins** | **Discount without lock-in** | **Modernize where it pays** | **Savings that last** |

</div>

---

## 📖 About This Repository

A **single-file static marketing site** for CloudOptmia. No build step. No framework. No dependencies.

Just clean HTML, hand-crafted CSS, and vanilla JavaScript — served from a single `index.html` that works everywhere.

> **Philosophy:** If it can't be opened with `file://` and rendered in under a second, it's too complicated.

---

## 🗂️ Repository Structure
.
├── 📄 index.html # The entire site — HTML + CSS + JS
├── 📁 assets/
│ ├── 🎨 logo.svg # Brand logo (dark backgrounds)
│ ├── 🎨 logo-light.svg # Brand logo (light backgrounds)
│ └── ⭐ favicon.svg # Browser favicon
└── 📘 README.md

text

---

## ⚡ Quick Start

```bash
# Clone
git clone https://github.com/<your-org>/cloudoptmia.git
cd cloudoptmia

# Open directly
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
Or run a local server (recommended for testing the contact form):

bash
python3 -m http.server 8080
→ Visit http://localhost:8080

✨ Features
<table> <tr> <td width="50%" valign="top">
🎯 Design
🎨 Fully responsive — mobile, tablet, desktop

🌗 Dark navy + gold premium palette

✍️ DM Serif Display + Inter typography

🎭 Reveal-on-scroll animations

✨ Gold shimmer headline effects

</td> <td width="50%" valign="top">
⚙️ Functionality
🧮 Interactive savings calculator (clamped $500–$500k)

📬 Working contact form (Web3Forms)

🧭 Scroll-spy nav + progress bar

🔢 Count-up animations for stats

♿ prefers-reduced-motion compliant

</td> </tr> </table><details> <summary><b>🎬 Full feature list</b> (click to expand)</summary>
Sticky navigation with scroll-spy highlighting

Scroll progress bar at the top of the viewport

Reveal-on-scroll animations via IntersectionObserver

Count-up animations for the 40% figures on the hero, impact section, and CTA

Interactive savings calculator — slider + numeric input, clamped to $500–$500,000/month

Service cards with cursor-tracking radial glow

Hero parallax orb (desktop, hover-capable devices only)

Back-to-top button appears after 600px scroll

Mobile-first responsive at 980px and 650px breakpoints

Print stylesheet strips nav, CTAs, and footer

Accessible: skip link, focus-visible rings, ARIA labels, semantic landmarks

No-JS fallback for the contact form (mailto prompt)

</details>
🎨 Customization
Everything lives in index.html. Search and replace the markers below:

<table> <thead> <tr> <th align="left">🔍 Find</th> <th align="left">✏️ Replace with</th> <th align="left">📍 Appears in</th> </tr> </thead> <tbody> <tr> <td><code>CLOUDOPTMIA</code></td> <td>Your brand name</td> <td>Nav, footer, <code>&lt;title&gt;</code></td> </tr> <tr> <td><code>cloudoptmia@gmail.com</code></td> <td>Your contact email</td> <td>Nav, contact, footer, schema</td> </tr> <tr> <td><code>mohit-upreti-45268617</code></td> <td>Your LinkedIn slug</td> <td>Contact + footer</td> </tr> <tr> <td><code>https://cloudoptmia.com/</code></td> <td>Your production domain</td> <td><code>canonical</code>, <code>og:url</code>, schema</td> </tr> <tr> <td><code>c7001729-613e-4ccc-900b-6e2741b1ad39</code></td> <td>Your Web3Forms key</td> <td>Form hidden input</td> </tr> </tbody> </table>
🖌️ Branding Tokens
All colors and fonts are CSS variables at the top of <style>:

css
:root {
  --navy:   #0b1d30;   /* Primary dark */
  --navy2:  #183b56;   /* Lighter navy */
  --gold:   #c6a66b;   /* Accent */
  --ivory:  #f5f2ea;   /* Page background */
  --teal:   #638a91;   /* Secondary accent */
  --ink:    #172a3d;   /* Body text */
  /* ... */
}
Change these once — every card, button, and gradient updates automatically.

📬 Contact Form
The form posts to Web3Forms — a zero-backend form service.

<table> <tr> <th width="33%">Step</th> <th>Action</th> </tr> <tr> <td><b>1</b></td> <td>Sign up at <a href="https://web3forms.com">web3forms.com</a> with your email</td> </tr> <tr> <td><b>2</b></td> <td>Copy your access key</td> </tr> <tr> <td><b>3</b></td> <td>Replace the value in <code>index.html</code>:</td> </tr> </table>
html
<input type="hidden" name="access_key" value="YOUR-KEY-HERE">
Already wired in:

✅	Feature
🛡️	Honeypot spam check (botcheck)
✔️	Client-side validation
📊	Success / error / network states
🔤	Character counter on message
🔄	Button restore after submit
💡 Prefer Formspree or a custom backend? Change the form's action and method. The JS fetch handler works with any endpoint returning { "success": true }.

🚢 Deployment
<details> <summary><b>☁️ AWS S3 (static website hosting)</b></summary>
Create an S3 bucket (e.g. cloudoptmia.com)

Upload the contents of this repo to the bucket root — not the folder itself:

text
✅ index.html
✅ assets/logo.svg
✅ assets/logo-light.svg
✅ assets/favicon.svg
Properties → Static website hosting → Enable

Index document: index.html

Error document: index.html

Permissions → Block public access → Off, attach policy:

json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "PublicReadGetObject",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
  }]
}
Point DNS at the S3 endpoint, or front with CloudFront for HTTPS + caching.

</details><details> <summary><b>☁️ Cloudflare Pages / Netlify / Vercel</b></summary>
Connect the repo → set build command to none → set output directory to /. Deploy.

</details><details> <summary><b>🐙 GitHub Pages</b></summary>
Settings → Pages → Source: Deploy from branch → main / root

Published at https://<user>.github.io/<repo>/

⚠️ Note: If hosting under a subpath, update canonical and og:url in index.html, and verify assets/ paths resolve correctly.

</details>
🖼️ Social Preview Image
The page references:

text
https://cloudoptmia.com/assets/og-image.png
⚠️ Upload a 1200×630 PNG at this path before going live — otherwise LinkedIn, WhatsApp, Slack, and iMessage previews will be blank.

Recommended design:

Element	Value
Background	Navy #0b1d30
Logo	Cloud mark + "CLOUDOPTMIA" wordmark
Headline	Cut cloud costs by up to 40%
Subhead	FinOps · Cloud Security · Customized MCP
Accent	Gold #c6a66b
✅ Pre-Launch Checklist
markdown
- [ ] All `cloudoptmia@gmail.com` occurrences replaced with real email
- [ ] LinkedIn URL points to the correct profile
- [ ] Web3Forms `access_key` replaced + test submission received
- [ ] `canonical` and `og:url` match production domain
- [ ] `assets/og-image.png` uploaded (1200×630)
- [ ] Tested on mobile (<650px), tablet (~900px), desktop (>1200px)
- [ ] Tested with `prefers-reduced-motion: reduce` enabled
- [ ] DevTools Console clean (no 404s, no errors)
- [ ] Lighthouse run: Performance, Accessibility, Best Practices, SEO
- [ ] Form submits successfully end-to-end
🛠️ Editing Notes
<table> <tr> <td width="30%"><b>📦 Single-file philosophy</b></td> <td>CSS lives in <code>&lt;style&gt;</code> in the head. JS lives in <code>&lt;script&gt;</code> before <code>&lt;/body&gt;</code>. <b>Keep it that way</b> — no build step, no bundler, no bundler-config-ever.</td> </tr> <tr> <td><b>🎨 Rebrand via tokens</b></td> <td>Change CSS variables at <code>:root</code> — not individual rules. Every component inherits automatically.</td> </tr> <tr> <td><b>📱 Responsive</b></td> <td>Breakpoints: <code>980px</code> (tablet / mobile nav) and <code>650px</code> (phone). Append new <code>@media</code> blocks — don't edit existing ones.</td> </tr> <tr> <td><b>🎬 Motion policy</b></td> <td>All animation is gated behind <code>prefers-reduced-motion</code> and desktop-hover checks. Preserve this when adding new effects.</td> </tr> <tr> <td><b>👥 Team section</b></td> <td>Not present in the current build (removed as placeholder). <code>.team-card</code> styles remain in CSS if you want to add it back later.</td> </tr> </table>
🌐 Browser Support
Browser	Version
Chrome / Edge	Latest 2
Firefox	Latest 2
Safari	iOS 15+ / macOS 12+
Samsung Internet	Latest
APIs used:

CSS Grid · Flexbox · CSS custom properties · backdrop-filter · IntersectionObserver · fetch · <details> · scroll-behavior: smooth

🚫 No IE11. No polyfills.

📄 License
<div align="center">
Proprietary — © CloudOptmia. All rights reserved.

Unauthorized copying, modification, or distribution of this codebase or its content is prohibited.

</div>
🙋 Support
<div align="center">
Questions about the site? → cloudoptmia@gmail.com

Found a bug? → Open an issue

Want to contribute? → Start a discussion


Made with ☕ and a healthy distrust of unnecessary dependencies.

⬆ Back to top

</div> ```