# Atelier North — Architecture & Interiors Demo

Responsive editorial-style architecture studio prototype.

## Features
- Responsive landing page and mobile navigation
- Portfolio filters and interactive project detail dialogs
- Studio, services, design process and contact sections
- Form validation, email-app fallback, optional Supabase submission
- WhatsApp CTA, SEO metadata, accessible labels and reduced-motion support

## Preview
Open repository **Settings → Pages**. Select **Deploy from a branch**, branch `main`, folder `/(root)`, then Save. Wait for deployment.

## Enable database enquiries
1. Create a Supabase project.
2. Run `supabase-schema.sql` in the Supabase SQL Editor.
3. In `index.html`, set `SUPABASE_URL` and `SUPABASE_ANON_KEY` to your project URL and public anon/publishable key.
4. Test a form submission and check the `inquiries` table.

The SQL enables Row Level Security and grants anonymous visitors INSERT only. It does not grant public access to read enquiries. Never put a service-role key in browser code. For production, add server-side rate limiting/CAPTCHA and a separately authenticated admin interface.

## Replace before real launch
- Replace Atelier North branding and update `STUDIO_EMAIL`, `STUDIO_PHONE`, `WHATSAPP_NUMBER` in `index.html`.
- Replace sample Unsplash images with licensed/owned project photography.
- Portfolio projects are illustrative concepts, not claims of completed client work or testimonials.
- Add verified studio address, service area, social links and privacy/legal information.
- Test on real devices.

## Form behaviour
Without Supabase credentials, the form validates and opens a pre-filled email draft. It does not save enquiries to a database. After Supabase setup, submissions are inserted into `public.inquiries`.
