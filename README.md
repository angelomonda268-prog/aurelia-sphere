# AURELIA SPHERE

**Technology, Designed for Progress.**  
Your Digital Partner. Your Growth Partner. / Mshirika wako wa kidigitali, mshirika wako wa maendeleo.

## Production website
https://aurelia-sphere.vercel.app

## Public sections
- Home and company overview
- Services: AI, software, design, digital marketing, digital products and consulting
- Products and solutions
- Portfolio and capability showcase
- Founder profile
- Insights / blog feed
- Contact and project enquiry

## Architecture
- Responsive static HTML, CSS and JavaScript frontend.
- Wix Headless is the backend for content, blog and enquiry submissions.
- Wix CMS stores the editable services, products, portfolio and founder content.
- Wix Blog supplies live articles to the Insights section.
- Wix Forms receives contact enquiries.
- GitHub is the source repository.
- Vercel hosts the production website.
- The new public website does not use Supabase.

## Wix CMS collections
All four collections are public-read and administrator-editable:
- `AS_Services` — 6 published service records.
- `AS_Products` — 3 published solution/product records.
- `AS_Portfolio` — 4 published capability records.
- `AS_Team` — Founder profile for Angelo Monda Arani.

The public site fetches published records at runtime using a Wix anonymous visitor token. If the CMS request is unavailable, the static page copy remains as a fallback.

## Wix Blog and Forms
- Wix Blog is enabled. Published blog posts are loaded into the homepage Insights section.
- Wix Forms is installed.
- Form: `Aurelia Sphere — Project Enquiry`
- Form ID: `7da3adc4-dcae-4d24-bfb2-764be1a8c402`
- Form fields: name, required email, optional phone and required project message.
- Form schema summary was verified to contain all four input fields.
- A temporary test submission was accepted by the visitor-token endpoint; the site-owner query showed no persisted test submission.

## Wix site settings
- Site ID: `bc2b9177-5c22-499b-bd9d-72d9bffc2411`
- Wix site: https://headless-pscauwmbtht-angelomonda268-140e.wix-site-host.com/
- Language: English
- Region: Kenya
- Currency: KES
- Time zone: Africa/Nairobi
- Public OAuth client ID: `dc3d1190-f27a-46a0-b462-289b1bb0f0b8`
- Allowed production origin: `aurelia-sphere.vercel.app`

## Administration
Open `/admin/` on the production site. It links to the Wix owner dashboard and the specific CMS collections, blog, Forms submissions and site settings. Wix enforces owner authentication and permissions; the public admin landing page contains no private credentials.

- [Wix site dashboard](https://manage.wix.com/dashboard/bc2b9177-5c22-499b-bd9d-72d9bffc2411)
- [Wix CMS](https://manage.wix.com/dashboard/bc2b9177-5c22-499b-bd9d-72d9bffc2411/wix-cms)
- [Wix Blog](https://manage.wix.com/dashboard/bc2b9177-5c22-499b-bd9d-72d9bffc2411/blog)
- [Wix Forms submissions](https://manage.wix.com/dashboard/bc2b9177-5c22-499b-bd9d-72d9bffc2411/wix-forms/form/7da3adc4-dcae-4d24-bfb2-764be1a8c402/submissions)

## Contact
- Email: aureliasphere254@gmail.com
- WhatsApp / Phone: +254 752 790 855

## Deployment
Production Vercel project: `aurelia-sphere`  
Production URL: https://aurelia-sphere.vercel.app

The latest frontend is deployed manually from the latest GitHub source files because the Vercel team reports that its GitHub integration is not installed. To enable automatic deployments, install the Vercel GitHub App for the team and connect this repository.

## Remaining manual content
- Upload the approved founder portrait to Wix Media and set the `image` field in `AS_Team`.
- Publish Wix Blog posts to populate Insights.
- Test the enquiry form in a normal mobile browser from the public production domain. The API-level visitor-token test passed, but a full browser CORS/UX test has not been independently completed.
