# Investor Demo Seed Plan

This document describes the demo data needed to showcase InsureMyanmar (MMIN) to investors. The goal is to preload the environment with believable insurance-specific entities so we can walk through the customer → agent → admin story seamlessly.

## Demo Accounts

| Role | Display Name | Email | Notes |
| --- | --- | --- | --- |
| Admin | InsureMyanmar HQ | admin@insuremyanmar.demo | Super admin managing configuration, payments, reports |
| Agency | Golden Shield Insurance Co. | agency@insuremyanmar.demo | Parent organization for agents, has access to team dashboards |
| Agent | Ko Min Htet | agent@insuremyanmar.demo | Handles motor + health products, assigned to 30 customers |
| Customer | Daw Aye Thandar | customer@insuremyanmar.demo | Active policyholder with one pending claim and one approved claim |

Implementation notes:
- Extend `UserSeeder` (or create `InsureMyanmarDemoSeeder`) to seed the four accounts with roles/permissions.
- Attach profile images and bios where possible to improve UI polish.
- Ensure Sanctum/API tokens for mobile follow-up demos.

## Policy Packages

Seed at least three flagship policies, each with tiered pricing and benefits.

| Slug | Name | Category | Monthly Premium | Highlights |
| --- | --- | --- | --- | --- |
| motor-guardian | Motor Guardian | Motor | Ks 35,000 | Roadside assistance, accident cover up to Ks 15M |
| health-secure | Health Secure+ | Health | Ks 45,000 | In-patient cover, telemedicine, wellness points |
| life-complete | Life Complete | Life | Ks 60,000 | 20-year coverage, family payout, education fund |

Implementation notes:
- Use existing product/post models to represent policies or create dedicated `policies` table if time allows.
- Link marketing assets (hero banner, brochure PDF) for each policy inside storage.

## Claims Dataset

Create representative claims to highlight the workflow.

| Claim Code | Policy | Customer | Status | Stage Details |
| --- | --- | --- | --- | --- |
| CLM-2025-001 | Motor Guardian | Daw Aye Thandar | Pending | Accident on 4 Oct, awaiting agent paperwork |
| CLM-2025-002 | Health Secure+ | Daw Aye Thandar | Approved | Hospitalized on 15 Sep, payout scheduled |
| CLM-2025-003 | Life Complete | U Kyaw Zin (demo) | Rejected | Incomplete documents |

Implementation notes:
- Model claims with fields: `claim_number`, `policy_id`, `customer_id`, `agent_id`, `status`, `submitted_at`, `sla_due_at`, `notes`.
- Seed timeline updates or comments so the UI shows activity.

## Premium Access & Transactions

Because payments are being verified manually, simulate histories and toggle access flags.

1. Mark Golden Shield managed groups as premium-only.
2. Seed a `PremiumSubscription` record for Daw Aye Thandar with `status=paid`, `amount=Ks 120,000`, `payment_method=Bank Transfer`, `verified_by=admin@insuremyanmar.demo`.
3. Add a fake ledger table or JSON blob representing three historical payments for the agency (Aug–Oct 2025).
4. Ensure admin dashboard highlights “Manual verification required” for newly submitted payments.

## Reporting Inputs

Populate the following metrics so dashboards look alive:

- Customers per agent: 30 total for Ko Min Htet, 12 active this month.
- Claims closed this quarter: 18 (12 approved, 4 pending, 2 rejected).
- Commissions: Ks 1,250,000 earned by Ko Min Htet YTD.
- Policy sales pipeline: 6 quotes in progress (3 motor, 2 health, 1 life).

Implementation notes:
- Use Redis or cached JSON for quick demo if reporting queries aren’t ready.
- Pre-render simple bar/line chart data in Vue store to avoid empty states.

## Data Reset Strategy

- Create an artisan command `demo:reset` that truncates demo tables and re-runs the seeder.
- Store demo assets under `storage/app/public/demo/` for easy wipe and reload.
- Document manual steps (e.g., run `php artisan demo:reset`) so the team can recover before investor meetings.
