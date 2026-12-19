# AURELIA SPHERE Marketplace — Operations & Launch Guide

## Public routes
- Unified administrator console: `/admin/` (existing admin role only)
- Corporate website: `/`
- Equipment marketplace: `/marketplace/`
- Marketplace terms: `/marketplace/terms.html`
- Marketplace privacy notice: `/marketplace/privacy.html`

The existing corporate homepage remains the root site. The marketplace is a connected section on the same domain and shares the existing Supabase authentication project.

## Application architecture
- Existing website: static HTML, CSS and JavaScript (preserved).
- Marketplace UI: responsive static HTML/CSS/JavaScript using Supabase JS v2.
- Hosting: Vercel.
- Database and authentication: Supabase Postgres/Auth with row-level security.
- Public API key: Supabase publishable key in browser code. Never place a service-role key in browser code.
- Marketplace data: companies, company_members, equipment_categories, equipment_listings, listing_images, pricing_tiers, supplier_verifications, supplier_certifications, rfqs, rfq_supplier_invites, rfq_quotes, inquiries, inquiry_messages, marketplace_orders, order_milestones and marketplace_audit_logs.

## Unified administrator access
The `/admin/` route is the shared control-console entry point for both corporate and marketplace administration. It verifies the current signed-in user's existing `profiles.role` value. The existing administrator account is reused; no second admin identity or separate login system is created. The console links to the corporate controls at `/#portal` and marketplace controls at `/marketplace/#workspace`. Both modules continue to enforce their existing database policies.

## Roles
The existing `profiles.role` values are unchanged. Marketplace company roles are held in `company_members.member_role`: owner, admin, buyer, supplier, procurement, sales and viewer. Company creation uses the `create_marketplace_company` RPC so the first owner is created atomically. Marketplace administration uses the existing profile role `admin`.

## Buyer workflow
1. Sign in or register (email verification may be required).
2. Open Business Portal and create a buyer or combined company.
3. Search categories and published listings.
4. Send an in-platform enquiry or create an RFQ.
5. Invite suppliers to an RFQ.
6. Review submitted quotations and accept one.
7. Quote acceptance creates a marketplace order record. It does not collect payment.

## Supplier workflow
1. Sign in and create a supplier or combined company.
2. Complete the public company profile.
3. Submit supporting verification documents in the private storage bucket.
4. Add products, technical specifications, minimum quantities, lead times, Incoterms, base pricing and optional tier prices.
5. Upload product images (JPG, PNG or WebP, up to 10 MB).
6. Submit a listing for administrator review. Only published listings appear in the public catalogue.
7. Review invited RFQs, submit quotations and reply to buyer enquiries.

## Administrator workflow
The existing admin account is recognized through `profiles.role = 'admin'`.
- Review and publish or return product listings.
- Review private supplier verification documents; approve or reject applications.
- Activate or suspend supplier companies.
- Update order fulfilment and payment-status records.

Verification is a manual review. A verified badge is not a warranty or guarantee of supplier performance.

## Storage buckets
- `marketplace-listing-images`: public product and company imagery; uploads are scoped by company ID in the first folder.
- `marketplace-verification-docs`: private verification evidence; company members and administrators only.

## Security
- Row-level security is enabled for all marketplace tables.
- Public supplier information is exposed through restricted views.
- Company creation and quotation acceptance use public SECURITY INVOKER wrappers calling private SECURITY DEFINER functions.
- Never expose Supabase service-role credentials or private verification files.
- The current Supabase advisor warning is the existing Auth setting “Leaked Password Protection Disabled”. Enable it in Supabase Auth security settings if the project plan supports it.

## Commercial capabilities not yet connected
- No payment gateway, escrow, or trade-assurance service is configured.
- The order workspace records status; changing a payment status manually is not proof of settlement.
- Shipping, customs, taxes, inspection, insurance, warranties and dispute resolution remain agreements between buyer and supplier.
- Demo suppliers, products and prices are illustrative seed records and are not real offers.
- Terms and privacy pages are operational drafts and should receive Kenyan legal review before commercial launch.

## Production release checklist
- Test email sign-up, verification, login, Google OAuth and sign-out on mobile.
- Test creation of buyer and supplier companies with non-admin accounts.
- Test product creation, image upload, edit, review, publication and removal.
- Test private verification document access with supplier and admin accounts.
- Test RFQ creation, invitations, supplier quotation and quote acceptance.
- Test enquiry messaging from both buyer and supplier accounts.
- Confirm all public pages on Android and desktop.
- Configure a payment provider only after merchant onboarding, legal review, webhook verification and reconciliation processes are ready.
- Confirm backups, support process, moderation rules and legal documents before scaling.

## Deployment workflow
Work on `feature/unified-marketplace` and use Vercel preview deployments for validation. Merge to the production branch only after account-based end-to-end testing. The existing root homepage should remain intact.
