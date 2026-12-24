# AURELIA SPHERE — Operations Guide

## Current product
The current production website is a technology company website for AI solutions, software engineering, digital design, digital marketing, digital products, consulting and digital learning.

## Architecture
- Public website: static HTML, CSS and JavaScript.
- Backend and content management: Wix Headless.
- Hosting: Vercel.
- Source control: GitHub.
- No Supabase integration is used by the current public website.

## Content management
Wix CMS collections:
- `AS_Services`
- `AS_Products`
- `AS_Portfolio`
- `AS_Team`

Published items in these collections are loaded by the public homepage. Administrators edit the collections through the Wix dashboard. The site uses Wix Blog for articles and Wix Forms for contact enquiries.

## Administrator access
The `/admin/` route is a management gateway. It contains links to the Wix owner dashboard and specific content collections. Wix authentication and role permissions protect the actual management tools. Do not add passwords, API secrets or privileged credentials to the static website.

## Public contact
- Email: aureliasphere254@gmail.com
- WhatsApp / Phone: +254 752 790 855

## Production release
- GitHub: https://github.com/angelomonda268-prog/aurelia-sphere
- Vercel: https://aurelia-sphere.vercel.app
- Wix site ID: `bc2b9177-5c22-499b-bd9d-72d9bffc2411`

The current deployment is created from GitHub source files through Vercel's deployment API. Automatic GitHub integration is not yet connected.

## Remaining manual tasks
1. Add the founder's approved photo to Wix Media and the `AS_Team.image` field.
2. Publish articles in Wix Blog.
3. Test the enquiry form in a real mobile browser.
4. Install the Vercel GitHub App to enable automatic production deployments.
