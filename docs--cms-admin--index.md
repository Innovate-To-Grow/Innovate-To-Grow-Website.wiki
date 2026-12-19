<!-- Managed by the docs-to-wiki workflow. -->
# CMS & Admin Guide

Content management, Django admin operations, and member/mail tooling for the Innovate To Grow platform.

## In this section

- [Content Management](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--cms-admin--content-management) — CMS pages, blocks, news, and the content editing workflow
- [Django Admin](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--cms-admin--django-admin) — Admin theme, customizations, and navigation
- [Member & Mail Tools](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--cms-admin--member-and-mail-tools) — Member management, email campaigns, the email sender, delivery rates, and contact tools
- [Operations](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--cms-admin--operations) — Maintenance mode, data management, and operational tasks
- [CSS contract](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--cms-admin--css-contract) — Classes CMS content may use, and how to change them
- [Theme: design tokens and custom CSS](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--cms-admin--theme-and-custom-css) — Site-wide CSS changes without a deploy
- [Legacy event pages](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--cms-admin--legacy-event-pages-cms-html) — Copy-paste CMS HTML for the legacy event pages
- [Staff handbook](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--staff--readme) — Step-by-step admin tasks for non-developer staff
- [Dynamic forms (staff guide)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--staff--09-dynamic-forms) — Building forms, placing them on pages, responses, exports and per-form rights; design notes in [Dynamic Forms architecture](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--architecture--dynamic-forms)

## Who this is for

Site administrators managing content, engineers customizing admin behavior, and operators handling maintenance tasks.

## Overview

The platform uses two content systems:

1. **Block-based CMS** — Dynamic pages composed of ordered content blocks (`CMSPage` + `CMSBlock`). Pages are addressable by route and rendered on the frontend by block type.
2. **News articles** — Synced from external RSS feeds via the `sync_news` management command, displayed on the `/news` frontend route.

All content management happens through the Django admin interface, which uses the Unfold theme with a custom color palette and organized sidebar navigation.

## Admin access

- **URL**: `/admin/` (custom login at `/admin/login/`)
- **Login**: Uses the custom `AdminLoginView` from the `authn` app
- **Who can sign in**: Admins only (active members with `is_staff`). There are two kinds of account, Admin and
  regular member, and every Admin has every permission; see
  [account types](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--cms-admin--member-and-mail-tools#account-types-admin-and-regular-member)
- **Admin creation**: `python manage.py createsuperuser` (Django's command name) creates an Admin — prompts for
  email, not username
- **Admin invitations**: any Admin can invite a new Admin through the `AdminInvitation` model

## Related sections

- [Architecture: Backend](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--architecture--backend) — App structure and base models
- [API: CMS & News](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--api--cms-and-news) — CMS and news API endpoints
- [Deployment: Local Development](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/wiki/docs--deployment--local-development) — Running the admin locally
