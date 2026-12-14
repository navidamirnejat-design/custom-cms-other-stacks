# Custom CMS — Rails, Phoenix, Spring

Rails 8, Phoenix 1.8, and Spring Boot 4.2 — when the team already lives there.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-SKILL.md-blue)
![Language](https://img.shields.io/badge/language-English%20%2F%20فارسی-blue)
![Updated](https://img.shields.io/badge/updated-December%202026-purple)
![Pack](https://img.shields.io/badge/pack-product--cms--skills-orange)

> **در یک نگاه:** CMS اختصاصی با ریلز، فونیکس یا اسپرینگ بوت برای تیم‌هایی که روی همین استک هستند.

## Why this exists

These three stacks are viable for a bespoke CMS, but for different reasons. Rails optimizes for conventions and CRUD speed; Phoenix optimizes for real-time and concurrency; Spring Boot optimizes for enterprise integration and long-term support. None of them is the default for an Iranian client project — PHP and TypeScript have larger local talent pools — but each is the right answer in a specific context.

## When to use it

- The team already runs Rails, Phoenix, or Spring and hiring/ops fit matters more than market share.
- You need Rails' conventions and Hotwire for a CRUD-heavy editorial app.
- You need Phoenix LiveView for real-time dashboards, presence, or collaborative editing.
- You need Spring's enterprise integrations, batch processing, or JVM ecosystem.
- You are auditing one of these stacks for security, performance, or deployment.
- You are choosing a custom CMS language and want an honest comparison.

## What it covers

- Decision table
- Shared non-negotiables
- Ruby on Rails
- Elixir / Phoenix
- Java / Kotlin Spring Boot
- Cross-cutting: Persian / RTL
- Productization / marketplace notes

## How an agent uses it

This is an operating procedure, not a checklist dump. Given a real project, the agent will:

1. Ask the intake questions it cannot infer from the repository.
2. Propose architecture and a file tree before writing files.
3. Build in slices, with lint and tests after each slice.
4. Finish against the definition of done below and report what is still open.

## Definition of done

- [ ] Object-level authorization tested for every role/tenant.
- [ ] 2FA/SSO for admins; rate limits on auth.
- [ ] CSRF, secure cookies, HTTPS/HSTS, CSP.
- [ ] Rich text sanitized; uploads validated/re-encoded/private.
- [ ] Background jobs supervised; retries/idempotency.
- [ ] Migrations versioned; backup/restore tested.
- [ ] N+1/indexes/caching reviewed; p95 measured.
- [ ] Persian/RTL/Shamsi verified.
- [ ] Deploy/rollback/health checks documented.
- [ ] Dependencies patched; framework LTS tracked.

## Install

```bash
# Shared agent skills directory
git clone https://github.com/navidamirnejat-design/custom-cms-other-stacks.git ~/.agents/skills/custom-cms-other-stacks

# Claude Code
git clone https://github.com/navidamirnejat-design/custom-cms-other-stacks.git ~/.claude/skills/custom-cms-other-stacks
```

Start a new session so the skill is discovered. To update later:

```bash
git -C ~/.agents/skills/custom-cms-other-stacks pull
```

## Use it

Ask naturally — the skill description contains Persian and English triggers:

- بین Rails و Phoenix برای این پروژه کدام را انتخاب کنم؟
- یک پنل محتوایی با Spring Boot طراحی کن
- این اپ Phoenix را برای production آماده کن

Or name it explicitly: *"Use the `custom-cms-other-stacks` skill on this project."*

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — this is what the agent loads |
| `CHANGELOG.md` | Version history and behavior changes |
| `LICENSE` | MIT |

## Related skills

- [`custom-cms-php-laravel`](https://github.com/navidamirnejat-design/custom-cms-php-laravel) — Custom CMS — PHP / Laravel
- [`custom-cms-python-django`](https://github.com/navidamirnejat-design/custom-cms-python-django) — Custom CMS — Python / Django

Part of the [`product-cms-skills`](https://github.com/navidamirnejat-design/product-cms-skills) pack.

## License

MIT © 2026 [Navid Amirnejat](https://github.com/navidamirnejat-design)
