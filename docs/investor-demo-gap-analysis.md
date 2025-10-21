# Investor Demo Gap Analysis

This list tracks outstanding work needed to deliver a polished investor demo and highlights follow-ups that may require engineering time after the presentation.

## High Priority (Pre-Demo)

1. **Claims UI polishing**
   - Add timeline component to display claim status updates and comments.
   - Ensure file upload previews (damage photos, receipts) are styled and accessible.

2. **Policy comparison table**
   - Build responsive comparison view with icons for coverage highlights.
   - Confirm CTA buttons link to purchase flow or agent contact modal.

3. **Reporting dashboards**
   - Implement lightweight charts (bar for claims by status, line for commissions over time) using existing Vue chart components.
   - Verify queries return seeded metrics without timing out; fallback to cached JSON if needed.

4. **Manual payment verification panel**
   - Add badges for pending/verified and quick action buttons (Approve / Reject).
   - Display fake transaction history on agency dashboard.

5. **Brand placeholders**
   - Generate hero banner, policy icons, and color tokens (`#0B6FA4`, `#FDB913`, `#13293D`, `#FFFFFF`, `#F4F7FB`).
   - Update Tailwind config or CSS variables to reflect the palette.

## Medium Priority (Pre- or Post-Demo)

1. **Role-based landing pages**
   - Custom greetings for admin, agency, agent, customer upon login.

2. **Notifications**
   - Mock realtime toasts for claim submission and payment verification events.

3. **Mobile stubs**
   - Provide QR code or link to “coming soon” mobile page connected to seeded data.

4. **Accessibility review**
   - Check contrast ratios with new palette and adjust typography scaling.

## Post-Demo Cleanup

1. **Automated payment workflows**
   - Integrate Stripe/PayPal once manual process is validated.

2. **Audit logging**
   - Record admin actions on claims and payments for compliance.

3. **Localization**
   - Add Burmese translations for customer-facing screens.

4. **Performance tuning**
   - Optimize dashboards and claim queries for larger datasets.
