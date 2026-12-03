# Freelance portfolio update

## What's changed
- Updated homepage positioning toward scoped freelance projects (without implying full-time availability).
- Added **Services** to navigation and a new `/services` page for .NET, REST APIs, SQL Server and automation.
- Added a homepage call-to-action leading to Services and Contact.
- Updated primary header button to **Discuss a Project**.
- Replaced the contact form that posted to `#` with a mailto composer. Visitors must manually send the email from their own email app; this is NOT a hosted form submission service.
- Updated site metadata.

## Local run
```bash
npm install
npm run build
npm run dev
```

## Before publishing
- Check the form on mobile and desktop; visitors without a configured email client can use the displayed direct email link.
- Review all copy, validate projects and repo links, and publish through your existing GitHub Pages workflow.
- Replace mailto with a real form backend later if needed; do not label this form as automatic sending.
- No changes were pushed to GitHub.
