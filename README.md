# The BluePrint Brief

**Co-Founder & Lead Developer** | [theblueprintbrief.com](https://theblueprintbrief.com)

A live editorial platform delivering legal and commercial insights — grown to 1,000+ registered users within five months of launch. The source code is private — this repo documents the architecture and engineering decisions behind it.

![Django](https://img.shields.io/badge/django-%23092e20.svg?style=for-the-badge&logo=django&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)

---

## What it is

The BluePrint Brief started as a problem: legal and commercial content platforms are either expensive SaaS tools with too many constraints, or WordPress installs that fall apart under real traffic. We built this from scratch as a three-person engineering team — a custom Django CMS with full control over editorial workflows, user access, content delivery, and automated distribution.

**My ownership within the team:** the Render deployment, the Cloudinary media layer, domain and email infrastructure (DNS, DMARC, three sender identities), and primary production debugging. Features I shipped end-to-end include the editorial content pipeline, the access-gated Student Resources system, the Beehiiv newsletter integration, and the submission notification pipeline.

It's been running in production since launch, serving real users — and keeping it healthy through traffic spikes and live incidents is a big part of the job.

---

## Architecture

```mermaid
graph TD
    User((User/Reader)) -->|HTTPS| WebServer[Gunicorn on Render]
    WebServer -->|WSGI| Django[Django Core Engine]

    subgraph "Backend Logic"
    Django --> Models[models.py / PostgreSQL]
    Django --> Utils[utils.py / Email Engine]
    Django --> Signals[signals.py / Task Automation]
    end

    subgraph "Content Delivery"
    Models --> Templates[Django Templates / CSS3]
    Templates --> Browser((Client Browser))
    Templates --> Media[Cloudinary Media CDN]
    Utils --> Newsletter[Beehiiv Newsletter API]
    end

    Signals -->|On Post Save| Utils
    Django --> Migrations[migrations/ / DB Versioning]
```

The core idea was a decoupled architecture — business logic doesn't live in views, content delivery doesn't depend on the same code path as content creation. Django Signals handle the glue between layers without creating tight coupling.

---

## Key engineering decisions

**Role-Based Access Control — built from scratch**

Django's built-in permissions system wasn't granular enough for an editorial workflow with multiple contributor tiers. We built a custom RBAC layer with writer, editor, and admin roles — each with different create/edit/publish permissions scoped to content type. This meant editors couldn't accidentally push drafts live, and writers couldn't touch each other's unpublished work.

**Editorial content pipeline — CKEditor 5 integration**

Writers needed a rich-text editing experience that could handle image-heavy legal and commercial content without losing work mid-draft. I integrated CKEditor 5 with custom image paste handling — pasted images upload directly to Cloudinary rather than embedding as base64 or breaking the paste entirely — and built draft autosave so in-progress articles survive browser crashes or accidental navigation. This was the main point of friction for non-technical writers, so making it reliable mattered more than almost anything else in the platform.

**Signal-driven automation**

`signals.py` wires up post-save hooks on the Article model. When a piece moves from Draft → Live, it automatically triggers the newsletter sync, cache invalidation, and SEO metadata generation — without any of that logic sitting in the view. Kept the views thin and the automation reliable.

**Automated email distribution via `utils.py`**

A centralised email engine handles newsletter dispatch, formatting, and API integration with the mailing provider. The alternative was letting this logic spread across multiple views — instead it lives in one place, is independently testable, and can be triggered by signals or called directly. I own the surrounding email infrastructure: migrating welcome emails from unreliable SMTP to Beehiiv, and configuring DMARC-compliant delivery across three sender identities.

**Production infrastructure and deployment**

I own the production environment end-to-end: Render hosting configuration, the Cloudinary media pipeline for image storage and delivery, custom domain and DNS management, and acting as primary debugger for live incidents — from 500 errors traced through production logs to misconfigured environment settings.

**Performance under real traffic**

The initial deployment had timeout issues under concurrent requests. Solved through Gunicorn worker configuration (`gunicorn.conf.py`) — tuning the number of sync workers relative to available CPU, setting appropriate timeout values, and adding keepalive handling. Also addressed N+1 query issues in the article list views using `select_related` and `prefetch_related`, which dropped average response time significantly.

**Responsive rendering of legal content**

Legal articles have complex formatting — multi-column tables, footnotes, dense typographic hierarchies. Custom CSS handles this rather than a component library, since the design requirements were specific enough that Bootstrap would have created more problems than it solved.

---

## Module breakdown

| File | Purpose |
|---|---|
| `models.py` | Article, Category, and Author schema with custom field validation |
| `singals.py` | Post-save hooks for automation — newsletter sync, cache busting, SEO generation |
| `utils.py` | Centralised email engine and shared business logic utilities |
| `forms.py` | Custom form validation for content submission and user inputs, including the CKEditor 5 submission form |
| `views.py` | Request handling, including the CKEditor image paste upload endpoint |
| `edit_submission.html` | The CKEditor 5 editing interface — image paste handling and draft autosave |
| `fixtures/` | Seed data for dev and staging environment parity |
| `gunicorn.conf.py` | Production server configuration — workers, timeouts, keepalive |
| `migrations/` | Full versioned database history — zero downtime schema updates |

---

## Why the code is private

This is a live commercial platform. The source contains business-specific integrations, client data handling logic, and proprietary editorial workflows. The architecture documentation here is intended to give a complete technical picture without exposing the underlying implementation.

If you're a recruiter or engineer who wants to discuss the technical decisions in more depth, reach out on [LinkedIn](https://linkedin.com/in/benyamin-mahamed).
