# Orbitic: Website for a Transport Operations System

A bilingual (Arabic and English) marketing and sign-up website for Orbitic, a system that helps transport and limousine companies move from scattered papers to one place for bookings, fleet, drivers and accounting. The site also sells custom software work and offers a free trial branded with the customer's own name, logo and colour.

**Live site:** https://orbitic.net

> The source code is private. This page describes the project; code can be shown to interviewers on request.

## What it does

**For visitors**
- Product pages for bookings, fleet, drivers, accounting, invoices, schedule, reports and alerts
- A pricing page with monthly or yearly billing and prices in Saudi riyals or US dollars (the prices shown are samples)
- A security page covering a separate database per customer, the customer's own domain, backups, two-step sign-in and an audit log
- A custom software page for management systems, websites, mobile apps, customer portals, dashboards and integrations
- A 14-day free trial request form, with a live preview of the system in the customer's own branding

**Behind the scenes**
- Trial and custom-work requests are saved to a database and the team is notified by email
- Forms are protected with reCAPTCHA
- Every change pushed to the main branch deploys to the live site automatically

## Tech stack

| Area | Tools |
|---|---|
| Frontend | HTML, CSS and JavaScript with no build step; Arabic (right-to-left) and English pages |
| Backend and database | Supabase (PostgreSQL and Edge Functions) |
| Email | Resend |
| Hosting and deploys | Hostinger, GitHub Actions |
| Security | Google reCAPTCHA |

## My role

I set up the domain, the GitHub organization and the Supabase backend, and I am developing the app with AI coding tools.

## Screenshots

**Home page (English)**

![Home page in English](screenshots/home-en.png)

**Home page (Arabic)**

![Home page in Arabic](screenshots/home-ar.png)

**Product page**

![Product page](screenshots/product.png)

**Custom software page**

![Custom software page](screenshots/custom.png)

**Security page**

![Security page](screenshots/security.png)

**Pricing page**

![Pricing page](screenshots/pricing.png)

**Free trial page**

![Free trial page](screenshots/trial.png)
