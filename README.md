# StepCapture Landing Page

Landing page for **StepCapture** — a Chrome extension that records browser workflows and turns them into branded, step-by-step client handoff guides exported as PDF, HTML, or Markdown.

## Features Highlighted

- **One-click workflow recording** (`Alt + Shift + R`) with local-first storage inside Chrome
- **Automatic redaction** of password fields, emails, card numbers, and API keys
- **Multi-format export** to PDF, HTML, and Markdown
- **White-label handoff manuals** with custom logo, brand colour, and agency name
- **Pricing & legal pages** (Free and Pro lifetime plan, Privacy Policy, Terms, and Refund Policy)

## Project Structure

```text
.
├── assets/
│   └── icon.png      # Brand icon / favicon
├── index.html        # Main landing page
├── styles.css        # Page styles
├── privacy.html      # Privacy policy
├── terms.html        # Terms of service
└── refund.html       # Refund policy
```

## Local Preview

This is a static HTML/CSS site with no build step required. Open `index.html` directly in a browser or serve the directory locally:

```bash
npx serve .
```
