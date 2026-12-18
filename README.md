# AURELIA SPHERE

**Building a Smarter, More Connected World.**

Responsive corporate website with a Supabase-powered customer portal and administrator dashboard.

## Live website
https://aurelia-sphere.vercel.app

## Contact
- Email: aureliasphere254@gmail.com
- WhatsApp: +254 752 790 855

## Platform
- Public services catalogue backed by Supabase.
- Customer registration, email verification, sign-in and password reset.
- Customer enquiry submission and private enquiry history.
- Administrator dashboard for reviewing enquiries, changing statuses, adding internal notes and publishing services.
- Supabase Row Level Security protects profiles, enquiries and service management.
- Vercel production deployment.

## Administrator activation
1. Open the live website and go to **Client Portal**.
2. Register using **aureliasphere254@gmail.com**.
3. Confirm the email using the verification message from Supabase.
4. Sign in again. The database trigger assigns the administrator role only after the matching email is verified.
5. The protected administrator dashboard will then appear.

The profile role cannot be changed by a customer through the public client API. The browser uses only the Supabase publishable key; never put a Supabase secret/service-role key in this repository.

## Development and deployment
The production site was deployed to the existing Vercel project from a source snapshot. The GitHub repository is the source of record, but automatic Git-triggered deployments are not configured for this existing Vercel project; a new production deployment is required after later code changes.

## Current scope and limitations
- Enquiries and customer records are stored in Supabase.
- No payment processing, invoicing, live chat, file uploads or third-party CRM integration is included yet.
- Email verification and password reset depend on the Supabase Auth email configuration and delivery limits.
- Product/technology areas on the public site are descriptions of service areas, not claims that every proposed product is already available.
