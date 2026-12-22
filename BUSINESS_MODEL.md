# Business Model & Sustainability Plan: FUTMinna Campus Transit OSS


## Overview
Building an open-source campus shuttle tracker is only half the work. To keep **FUTMinna Campus Transit OSS** running long-term—and ready for other Nigerian universities—we need a way to pay for servers, GPS hardware support, and maintenance without locking students out of the code.


This document compares two open-source monetization models from our lab: **Open-Core** and **Managed SaaS / Hosting & Support**.


---


## Model 1: Open-Core Model
Under Open-Core, the basic platform stays free and open-source, while advanced features aimed at university management are sold under a commercial license.


- **Free / Open-Source Core:** Shuttle GPS tracking API, basic route list (e.g., Gidan Kwano to Bosso), and the student mobile app.
- **Paid Enterprise Add-ons:**
 - Single Sign-On (SSO) tied to university student/staff portals.
 - Audit logs for tracking driver shifts and route edits.
 - High-availability clustering to handle heavy traffic during 8:00 AM lecture rush hours.
- **IP Protection:** The core API uses a permissive license (Apache-2.0 or MIT) for easy adoption. Paid enterprise features sit in a separate private repo under a commercial license.
- **Community Trust:** Contributors may hesitate to send code if they worry maintainers will eventually move popular features behind a paywall. Keeping a clear line between "free core" and "paid add-ons" is required to maintain trust.


---


## Model 2: Managed SaaS / Hosting & Support
Under this model (similar to Red Hat or Supabase), **100% of the software is free and open-source**. Any university ICT unit can download and self-host it at no license cost. Revenue comes from running the infrastructure and providing support.


- **Free / Open-Source Software:** Full tracking API, mobile client, admin dashboard, and offline caching.
- **Paid Services:**
 - Managed cloud hosting and database backups with SLA-backed uptime.
 - SMS/USSD fallback gateways so students can check shuttle arrival times even when campus mobile data is slow or unstable.
 - GPS tracker onboarding, staff training for campus transport units, and custom integrations.
- **IP Protection:** Rather than closing off source code, protection comes from **trademark rights** (only official hosted deployments can use the verified brand name) and hands-on operational know-how.
- **Community Trust:** Very high. Student developers know their PRs benefit every campus equally, with zero feature-gating.


---


## Illustrative Pricing (Managed SaaS for Nigerian Universities)
- **Self-Hosted (Free):** ₦0 — source code on GitHub; university ICT unit manages its own servers.
- **Campus Starter Plan:** ~₦150,000 / month (or ₦1.5M / year) — managed cloud hosting for up to 15 shuttles, basic email support, and automated backups.
- **Multi-Campus / Enterprise Plan:** ~₦350,000+ / month — dedicated hosting, 99.5% uptime SLA, SMS/USSD fallback integration, and on-site staff training.
- **One-Time Hardware & Onboarding Fee:** ~₦50,000 per shuttle (GPS tracker setup, SIM configuration, and testing).


*(Note: Pricing is illustrative and can be adjusted based on actual cloud hosting and SMS gateway costs.)*


---


## Recommendation: Managed SaaS / Hosting & Support
**Managed SaaS / Hosting & Support** is the better fit for Nigerian universities for three practical reasons:


1. **Predictable ICT budgets:** Most university transport and ICT units prefer paying a single annual hosting and support fee rather than licensing complex enterprise software add-ons.
2. **Real-world campus reliability:** Many campuses face intermittent mobile data and power issues. Paying for managed hosting, uptime guarantees, and SMS/USSD fallback solves a real pain point that self-hosting alone doesn't fix.
3. **Stronger student collaboration:** Keeping 100% of the codebase open lets student developers across institutions (e.g., FUTMinna, ABU, UI) contribute route fixes, low-bandwidth optimizations, and mobile updates without worrying about locked features.
