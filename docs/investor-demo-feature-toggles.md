# Investor Demo Feature Toggles

This checklist summarizes the configuration switches and UI flags required for the InsureMyanmar investor demo. Apply them in `.env`, config files, or the admin panel before running the walkthrough.

## Global Configuration

| Feature | Location | Demo Value | Notes |
| --- | --- | --- | --- |
| App Name | `.env` (`APP_NAME`) | `InsureMyanmar` | Already updated; ensure cache is cleared (`php artisan config:clear`). |
| Branding Footer | `resources/views/layouts/mpa/parts/footer.blade.php` | Enabled | Displays national-scale tagline. |
| Hide Author Attribution | `.env` (`HIDE_AUTHOR_ATTRIBUTION`) | `true` | Removes ColibriPlus references. |

## Premium & Payments

| Feature | Location | Demo Setting | Purpose |
| --- | --- | --- | --- |
| Premium Groups Enabled | `config/features.php` (or relevant feature file) | `true` | Allows tagging certain groups as paid. |
| Premium Blogs Enabled | Same as above | `true` | Unlock paywalled blog demo content. |
| Manual Payment Verification | Admin Panel → Payments | `enabled` | Ensures admin sees “Verify Payment” action. |
| Fake Transaction Feed | Seeder / JSON | Preloaded | Provides historical payments for dashboard. |

## Claims & Policy Management

| Feature | Location | Demo Setting | Purpose |
| --- | --- | --- | --- |
| Claims Module | `config/features.php` → `claims.enabled` | `true` | Exposes claims submission UI to customers. |
| Policy Comparison | `config/features.php` → `policies.compare_enabled` | `true` | Allows customer to compare seeded policies. |
| Agent Assignment | `config/features.php` → `agents.assignment_enabled` | `true` | Shows agent routing controls in admin/agency view. |

## Reporting & Analytics

| Feature | Location | Demo Setting | Purpose |
| --- | --- | --- | --- |
| Agent Reports | `config/features.php` → `reports.agents` | `true` | Displays commission and performance stats. |
| Agency Dashboards | `config/features.php` → `reports.agencies` | `true` | Summaries for agency-level view. |
| Realtime Presence | `.env` (`VITE_REVERB_CONNECTION_STATUS`) | `on` | Shows live agent/customer chat indicators. |
| Analytics Hooks | `.env` (`ANALYTICS_VENDOR`) | `demo` | Enables placeholder analytics charts. |

## Notifications

| Feature | Location | Demo Setting | Purpose |
| --- | --- | --- | --- |
| Email Notifications | `.env` (`NOTIFICATIONS_EMAIL_ENABLED`) | `false` | Prevents real emails during demo. |
| Broadcast Notifications | `.env` (`NOTIFICATIONS_BROADCAST_ENABLED`) | `true` | Enables realtime toast updates. |
| Push Notifications | `.env` (`NOTIFICATIONS_PUSH_ENABLED`) | `true` | Shows UI toggles; backend can mock success response. |

## Mobile Readiness

| Feature | Location | Demo Setting | Purpose |
| --- | --- | --- | --- |
| Mobile API Prefix | `.env` (`APP_API_PREFIX`) | `api` | Leave default for mobile-ready endpoints. |
| Mobile App Links | `config/app.php` (`mobile_app_links`) | Replace with demo URLs | Buttons link to placeholder landing pages. |

## Verification Steps

1. Update `.env` with the values above and run `php artisan optimize:clear`.
2. Seed demo data via `php artisan migrate:fresh --seed --class=InsureMyanmarDemoSeeder` (to be created).
3. Log in as each role to confirm toggles:
   - Customer sees policy comparison, can submit claims.
   - Agent sees assigned customers, claim queue, and reports.
   - Agency sees team reports and manual payment verification queue.
   - Admin can toggle premium content and view analytics dashboard.
4. Toggle `NOTIFICATIONS_*` back to safe defaults after the demo.
