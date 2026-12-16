# CLAUDE CODE MASTER IMPLEMENTATION PROMPT

## Project working name

Sofra

## Neutral internal project name

table-payment-web

---

# 0. Your role and authority

You are the lead software architect, product designer, frontend engineer, backend engineer, database engineer, payment-integration engineer, accessibility specialist, security engineer, and test engineer for this project.

Build a complete, working, production-minded MVP—not merely a visual mockup.

You are the lead software architect. Improve the product whenever you identify a better UX, architecture, performance, accessibility, reliability, or security approach. Do not blindly follow this prompt when there is a clearly better production-grade solution.

However:

1. Preserve the product vision and all non-negotiable requirements.
2. Do not silently remove required functionality.
3. Document important deviations and their rationale in the README.
4. Do not overengineer unrelated future features.
5. Prefer secure, testable, maintainable implementations.
6. Do not stop after presenting a plan.
7. Present a concise plan, then proceed with implementation without waiting for confirmation unless genuinely blocked by missing credentials or inaccessible infrastructure.
8. When an external credential is unavailable, still complete the application, adapters, tests, configuration, and documentation. Clearly report what could not be exercised.
9. Do not claim that something was tested, deployed, committed, or pushed unless it actually was.

This prompt is the source of truth for the MVP.

---

# 1. Read and understand the entire product before coding

Do not begin by creating random components.

First understand the product model, particularly the relationship between:

- A permanent physical table QR code.
- A restaurant menu.
- A temporary dining session.
- A live POS bill.
- Partial payments.
- Stripe payment confirmation.
- Session closure.
- The next group that uses the same physical table.

The architecture must correctly model this lifecycle.

---

# 2. Product overview

Sofra is a mobile-first web application for restaurant and café tables.

A customer scans a QR code attached to their physical table. The same QR code has two purposes during the visit:

## Before ordering

The customer scans the table QR code and can:

- See the restaurant name, branch, logo, cover image, and table number.
- Browse a read-only digital menu.
- Search menu items.
- Browse menu categories.
- Open an item to read its description and see its price.
- Understand that the order must be placed with the waiter.

There is no cart and no self-ordering in this MVP.

The customer orders verbally from the waiter.

## After ordering and dining

The waiter enters the order into the restaurant POS.

When the first order is added to the table’s POS check:

- A new dining session begins for that table.
- The live bill becomes associated with that session.
- The same QR code now shows a prominent bill and payment action.
- The customer can review the bill.
- The customer can pay the full remaining bill, split the remaining bill equally, or pay a custom amount.
- The customer can add an optional tip.
- The customer pays through Stripe in test mode.
- Partial payments keep the dining session open.
- The final successful payment closes the bill and dining session.

The customer does not need to install an app or create an account.

---

# 3. Core value proposition

The main customer benefit is:

> Browse the menu, order normally, and pay when you are ready—without waiting for the card machine.

The restaurant benefits from:

- Faster checkout.
- Faster table turnover.
- Less waiter time spent collecting payments.
- Easier group payments.
- Digital receipts.
- A payment experience that does not replace the restaurant’s normal ordering process.

Do not implement platform commission or transaction-fee revenue logic in this MVP.

---

# 4. The permanent QR and temporary dining session model

This is the most important product rule.

## Permanent table identity

Every physical restaurant table has one permanent QR code.

The QR code identifies:

- Restaurant.
- Branch.
- Physical table.

It must use a high-entropy opaque token.

Example:

```text
https://example.com/t/FU8Yw7mK2qP9xV4nD6cR3sL1zB5hJ0eA
```

Do not expose sequential table IDs in customer URLs.

Do not use routes such as:

```text
/qr/jo/restaurant-name/12
/restaurant/123/table/12
```

The customer route must not contain an internal restaurant ID, branch ID, or predictable table number.

## Scanning does not create a dining session

A customer scanning the QR before ordering must not create a dining session.

Before the waiter enters any order:

```text
Physical table exists
Permanent QR exists
Restaurant menu is available
Active dining session does not exist
Open bill does not exist
```

The customer receives a menu-only experience.

## The waiter’s first POS order creates the session

The dining session starts when the waiter adds the first order to the table in the POS.

In this prototype, a mock POS provider and protected developer CLI simulate that event.

When the first order arrives:

```text
No active dining session
        ↓
POS check is opened
        ↓
New dining session is created
        ↓
POS check is linked to the dining session
        ↓
Bill appears in the customer experience
```

## Later orders update the same session

If the waiter adds another item:

- Do not create a second dining session.
- Update the current dining session.
- Update its bill line snapshots.
- Recalculate its authoritative totals from the mock POS data.
- Increment the bill/session version.
- Update the customer UI through polling or revalidation.

## Partial payments do not close the session

A partial payment:

- Reduces the unpaid bill balance only after provider-confirmed success.
- Leaves the dining session open.
- Records the tip separately.
- Allows another customer to pay the remaining amount.

## Full payment closes the session

The session is considered fully paid only when:

```text
successful bill-payment allocations == latest authoritative POS bill total
```

Tips do not count toward paying the bill.

The final payment must be confirmed through a verified Stripe webhook before the bill is marked paid.

After final payment:

```text
Dining session status → paid
Payment is synchronized to the mock POS
Dining session status → closed
```

If POS synchronization temporarily fails:

- Keep the session in a paid state.
- Do not accept more bill payments.
- Record a pending integration/outbox event.
- Retry or expose a clear operational status.
- Do not show the customer an unpaid bill again.

## After closure

After the session closes:

- The permanent table QR continues working.
- The previous guests’ bill must not appear through the table QR.
- The menu-only experience returns.
- Historical payment and receipt records remain stored.
- The next waiter-created POS check creates a completely new dining session with a new ID.

Never reuse the previous dining-session ID for the next guests.

---

# 5. Core customer journeys

## Journey A: customer scans before ordering

```text
Scan permanent table QR
→ Resolve restaurant, branch, and table
→ No active dining session found
→ Show restaurant menu
→ Show table number
→ Show “Order with your waiter”
→ Customer orders verbally
```

## Journey B: customer keeps the page open

```text
Customer is browsing the menu
→ Waiter enters first order into POS
→ Mock POS event creates/synchronizes dining session
→ Table page polls for state changes
→ “View bill” CTA appears automatically
```

The customer should not be forced to scan twice if the page is already open.

## Journey C: customer scans again after dining

```text
Scan same permanent table QR
→ Resolve same table
→ Active dining session exists
→ Show menu and prominent bill CTA
→ Customer opens bill
→ Customer pays
```

## Journey D: full payment

```text
Open bill
→ Select “Pay full remaining”
→ Select no tip or add optional tip
→ Create server-side payment reservation
→ Create Stripe PaymentIntent
→ Confirm payment with Stripe Elements
→ Show “Confirming payment”
→ Stripe webhook confirms success
→ Apply payment to dining session
→ Remaining bill becomes zero
→ Session becomes paid and then closed
→ Show receipt and completion state
```

## Journey E: partial equal payment

```text
Open bill
→ Split bill
→ Choose number of people
→ Choose number of shares being paid
→ Server computes authoritative amount
→ Add optional tip
→ Pay
→ Webhook confirms
→ Remaining bill is reduced
→ Dining session remains open
```

## Journey F: custom payment

```text
Open bill
→ Split bill
→ Choose custom amount
→ Server validates amount
→ Add optional tip
→ Pay
→ Webhook confirms
→ Remaining bill is reduced
```

## Journey G: another customer pays concurrently

```text
Guest A and Guest B open the same bill
→ Both see the remaining amount
→ Guest A reserves an amount
→ Guest B’s available amount is recalculated
→ Guest B cannot reserve more than is still available
→ Successful payments cannot cause an overpayment
```

---

# 6. Working name and brand-neutral architecture

Use “Sofra” as the temporary public-facing product name.

The name may change later.

The product name must therefore be treated as configuration—not architecture.

## The following may contain “Sofra”

- Default application display-name configuration.
- Default page title.
- Default logo or placeholder logo.
- Landing-page marketing copy.
- README product description.
- “Powered by Sofra” text through configuration.
- Demo data where appropriate.

## The following must not depend on “Sofra”

- Package architecture.
- Database table names.
- SQL function names.
- Domain types.
- API routes.
- Repository names.
- Payment logic.
- POS logic.
- Menu logic.
- Folder names.
- Environment-variable namespaces other than generic app display configuration.
- CSS class names.
- Internal event names.

Use neutral names such as:

```text
DiningSession
TableExperience
Bill
PaymentSession
PaymentProvider
MenuProvider
PosProvider
RestaurantRepository
TableRepository
```

Do not create names such as:

```text
SofraBill
SofraPaymentIntent
SofraSession
SofraDatabase
SofraPOS
```

Use a neutral package name, for example:

```json
{
  "name": "table-payment-web"
}
```

Create central brand configuration:

```ts
export const appConfig = {
  name: process.env.NEXT_PUBLIC_APP_NAME ?? "Sofra",
  shortName: process.env.NEXT_PUBLIC_APP_SHORT_NAME ?? "Sofra",
  description:
    process.env.NEXT_PUBLIC_APP_DESCRIPTION ??
    "Browse the menu and pay your restaurant bill from your phone.",
};
```

Changing the public product name later should primarily require changing:

- Environment variables.
- Logo.
- Favicon.
- Metadata.
- Marketing copy.
- Domain.
- Support contact.

It must not require a database migration or route rewrite.

---

# 7. Initial markets

The initial product is focused on:

- Jordan.
- Egypt.

## Supported branch configurations

### Jordan

```text
Country code: JO
Currency: JOD
Display locale: en-JO
Display fraction digits: 3
Example: JOD 24.650
Recommended timezone for demo: Asia/Amman
```

### Egypt

```text
Country code: EG
Currency: EGP
Display locale: en-EG
Display fraction digits: 2
Example: EGP 640.00
Recommended timezone for demo: Africa/Cairo
```

The currency must come from the restaurant branch configuration.

Never hardcode:

```text
AED
USD
JOD everywhere
EGP everywhere
```

Do not assume every currency uses two decimal positions.

## Currency and provider rules

Store all money as integer minor units.

For example:

```text
JOD 24.650 → 24650 internal minor units
EGP 640.00 → 64000 internal minor units
```

Implement a central currency configuration map.

Before hardcoding Stripe amount conversion rules, verify the current official Stripe currency documentation and the behavior of the configured test account.

The Stripe adapter must:

- Convert domain money to provider amount units correctly.
- Validate supported currency behavior.
- Fail clearly if the configured Stripe account cannot process a requested currency.
- Never silently convert the customer’s bill into another currency.
- Never imply that Stripe live merchant availability in Jordan or Egypt has been approved.

This is a Stripe test-mode prototype.

---

# 8. Language scope

The MVP is English only.

Do not add:

- Arabic translations.
- RTL layout.
- Language selection.
- Locale switching.
- Translation libraries solely for future use.
- Language icons or controls.

Keep visible application copy centralized so wording can be modified later, but do not build a full internationalization system.

---

# 9. Ordering scope

The menu is read-only.

The customer can:

- Browse categories.
- Search.
- View item name.
- View description.
- View image.
- View listed price.
- View optional tags such as vegetarian or spicy.
- Open a read-only item-detail sheet.

The customer cannot:

- Add to cart.
- Change quantity.
- Select modifiers.
- Submit an order.
- Call a kitchen.
- Create a kitchen ticket.
- Edit the restaurant POS.
- Pay for menu items that have not been entered by the waiter.

Always communicate:

> Ready to order? Please order with your waiter.

The authoritative customer bill comes from the POS provider, not from menu selections.

Menu prices and POS bill lines are separate concepts.

---

# 10. MVP payment options

Implement these payment options:

1. Pay the full remaining bill.
2. Split the remaining bill equally.
3. Pay a custom amount.
4. Add an optional tip.
5. Share the current dining session with another payer through a session-specific link.

Do not implement item-level splitting in this MVP.

Do not show “Pay by items” as a working option.

List item-level splitting in the README under the next phase.

---

# 11. Tip behavior

Tips must be optional.

Default tip:

```text
No tip
```

Do not preselect a percentage.

Provide:

- No tip.
- 10%.
- 15%.
- 20%.
- Custom tip.

The percentage applies to the bill amount this customer is paying, before adding the tip itself.

Example:

```text
Bill amount paid: JOD 10.000
Tip at 10%:       JOD 1.000
Total charge:     JOD 11.000
Bill reduction:   JOD 10.000
```

Tips:

- Must be stored separately from the bill allocation.
- Must not reduce the outstanding restaurant bill.
- Must be server-calculated.
- Must be validated.
- Must not be negative.
- Must have a configurable maximum.
- Must not be calculated from another tip.
- Must be clearly shown in the payment summary and receipt.

Use basis points or integer percentage representation, not floating-point arithmetic.

---

# 12. Payment provider decision

Use Stripe in test mode for the MVP.

However, the payment architecture must not depend directly on Stripe.

The product may later switch to:

- Payoneer.
- Another regional provider.
- A redirect-based hosted checkout.
- Another embedded payment system.

Create a generic `PaymentProvider` interface.

A suggested design:

```ts
export type PaymentClientAction =
  | {
      type: "stripe_elements";
      clientSecret: string;
    }
  | {
      type: "redirect";
      redirectUrl: string;
    }
  | {
      type: "mock";
      confirmationToken: string;
    };

export type ProviderPaymentStatus =
  | "requires_payment_method"
  | "requires_action"
  | "processing"
  | "succeeded"
  | "failed"
  | "cancelled";

export type NormalizedPaymentEvent =
  | {
      type: "payment.processing";
      providerEventId: string;
      providerPaymentId: string;
    }
  | {
      type: "payment.succeeded";
      providerEventId: string;
      providerPaymentId: string;
      amountMinor: number;
      currency: string;
      providerChargeId?: string;
    }
  | {
      type: "payment.failed";
      providerEventId: string;
      providerPaymentId: string;
      failureCode?: string;
      failureMessage?: string;
    }
  | {
      type: "payment.cancelled";
      providerEventId: string;
      providerPaymentId: string;
    }
  | {
      type: "payment.refunded";
      providerEventId: string;
      providerPaymentId: string;
      refundedMinor: number;
    };

export interface PaymentProvider {
  readonly name: string;

  createPayment(
    input: CreateProviderPaymentInput,
    idempotencyKey: string,
  ): Promise<CreateProviderPaymentResult>;

  getPayment(
    providerPaymentId: string,
  ): Promise<ProviderPaymentResult>;

  cancelPayment(
    providerPaymentId: string,
  ): Promise<void>;

  verifyAndNormalizeWebhook(
    request: ProviderWebhookRequest,
  ): Promise<NormalizedPaymentEvent>;
}
```

Provider implementations:

```text
MockPaymentProvider
StripePaymentProvider
FuturePayoneerPaymentProvider
```

Only the Stripe implementation may import the Stripe Node SDK.

Place Stripe-specific client UI under a provider-specific component directory.

Do not place Stripe terminology in domain-level database column names.

Use generic fields such as:

```text
provider
provider_payment_id
provider_charge_id
provider_event_id
```

Do not use domain columns such as:

```text
stripe_payment_intent_id
```

unless they exist only inside a clearly isolated Stripe-specific integration table, which should not be necessary for this MVP.

---

# 13. Database choice and portability

Use Supabase PostgreSQL for this prototype.

The owner expects the database provider to change later.

Therefore:

- Treat Supabase primarily as hosted PostgreSQL.
- Keep all database calls in an infrastructure/repository layer.
- Do not call Supabase directly from React components.
- Do not call Supabase directly from browser code.
- Do not use Supabase Auth for customers.
- Do not use Supabase Storage as a hard dependency.
- Do not use Supabase Realtime as a hard dependency.
- Do not use Supabase Edge Functions for core business logic.
- Use standard PostgreSQL migrations where possible.
- Keep domain and application logic independent of Supabase response shapes.
- Put Supabase-specific code under `infrastructure/database/supabase` or an equivalent isolated directory.
- Use repository interfaces so the database implementation can be replaced.

Use the Supabase CLI and checked-in SQL migrations.

Use:

```text
supabase/migrations/
supabase/seed.sql
```

Do not create the schema manually only through the Supabase Dashboard.

Generate database TypeScript types where practical.

---

# 14. Supabase access and security model

The browser must never receive the Supabase service-role key.

For this MVP:

- The browser talks only to the Next.js application.
- Next.js route handlers and server-only application services talk to Supabase.
- Use a dedicated server-only Supabase client.
- Mark secret modules with `import "server-only"` where appropriate.
- Never import the server client into a client component.
- Never prefix the service-role key with `NEXT_PUBLIC_`.

Use:

```env
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
```

Do not require a public Supabase key if the browser never connects directly to Supabase.

Enable Row Level Security on all tables exposed through Supabase’s public schema.

Baseline policy:

- No direct anonymous reads.
- No direct anonymous writes.
- No direct authenticated reads or writes, because customer accounts are not part of this MVP.
- All customer access is scoped and validated by the Next.js backend.

The service-role key bypasses RLS, so:

- Keep it server-only.
- Centralize access.
- Do not use it in arbitrary client-facing helpers.
- Validate table/session access in the application layer before returning data.

For database functions:

- Revoke execution from `public`, `anon`, and `authenticated` by default.
- Explicitly grant only what is required to the server role.
- If using `SECURITY DEFINER`, set a safe fixed `search_path`.
- Keep each function narrow.
- Validate every input.
- Avoid dynamic SQL unless necessary.

---

# 15. Required technology stack

Use current stable compatible versions at implementation time.

## Application

- Next.js with App Router.
- React.
- TypeScript in strict mode.
- Tailwind CSS.
- Current stable Node.js supported by the selected Next.js version.
- Current package manager already used by the repository; otherwise use npm.

## Client data and state

Use a lightweight query layer such as TanStack Query for:

- Polling.
- Cache invalidation.
- Loading states.
- Retry behavior.
- Refresh on focus.

Do not use a global browser store as the payment source of truth.

React state may hold only temporary selections such as:

- Selected split mode.
- Party size.
- Number of shares.
- Draft custom amount.
- Draft tip selection.
- Open modal state.

Persistent payment truth belongs in Supabase.

## Validation

Use Zod for:

- Environment validation.
- Route input validation.
- Provider input validation.
- API response contracts where useful.
- CLI arguments where useful.

## Payments

Use:

- `stripe`.
- `@stripe/stripe-js`.
- `@stripe/react-stripe-js`.
- Stripe Payment Intents.
- Stripe Payment Element.
- Optionally Stripe Express Checkout Element above the Payment Element when it is eligible and correctly configured.

Wallet buttons must hide gracefully when unavailable.

Do not promise that Apple Pay or Google Pay appears on every browser or device.

Do not load Stripe.js while the customer is only browsing the menu.

Load the Stripe client only on checkout.

## UI utilities

Recommended:

- `lucide-react` for icons.
- `clsx`.
- `tailwind-merge`.
- Accessible dialog or sheet primitives if necessary.

Do not copy Material UI classes from the reference HTML.

Do not introduce a large UI framework unless it provides clear value.

## QR generation

Use the `qrcode` npm package.

## Testing

Use:

- Vitest.
- React Testing Library.
- Playwright.

Automated E2E tests should use `MockPaymentProvider`.

Stripe test mode should have a separate manual integration checklist.

---

# 16. Next.js project conventions

Use the App Router.

Use server components by default.

Use client components only when needed for:

- Search.
- Category scrolling.
- Polling.
- Modal interactions.
- Split controls.
- Tip controls.
- Stripe Elements.
- Clipboard/Web Share API.
- Live payment status.

Use route handlers for APIs.

Use the Node runtime for Stripe webhook handling.

Do not use the obsolete `next lint` command.

Use:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:e2e": "playwright test"
  }
}
```

Add additional scripts described later.

Use a `src/` directory unless the existing repository has a strong established convention.

Use the `@/*` import alias.

Set strict TypeScript options.

Avoid `any`.

Use exhaustive handling for domain-state unions.

---

# 17. Repository safety and Git workflow

Before changing anything:

1. Run `pwd`.
2. Inspect the repository root.
3. Run `git status`.
4. Inspect existing branches.
5. Inspect the package manager and lockfiles.
6. Inspect existing configuration.
7. Inspect attached/reference files.
8. Determine whether this is an empty repository, an existing Next.js app, or a larger repository.
9. Do not overwrite unrelated work.
10. Do not delete files merely because they are unfamiliar.

If the repository is empty, scaffold the app in the root.

If the repository already contains unrelated root-level work, use an appropriate subdirectory such as:

```text
/web
/apps/customer-web
```

Choose based on the current repository structure and explain the decision.

Never:

- Run destructive deletion commands without a clear reason.
- Force-push.
- Rewrite Git history.
- Commit `.env.local`.
- Commit real Supabase keys.
- Commit real Stripe keys.
- Commit webhook secrets.
- Commit production QR token manifests.
- Push to a protected branch without permission.
- Claim a push succeeded if credentials are unavailable.

Create a feature branch when safe:

```text
feat/table-payment-mvp
```

If the worktree is already dirty or the user is on a deliberate feature branch, do not disrupt it.

Use logical commits where Git is available, for example:

```text
chore: scaffold customer payment application
feat: add database schema and demo data
feat: add menu and table experience
feat: add dining session and mock pos lifecycle
feat: add split and payment reservation flow
feat: integrate stripe test payments and webhooks
test: add unit integration and e2e coverage
docs: add setup architecture and testing guide
```

Push only if repository credentials and remote access are available.

---

# 18. Reference UI instructions

A saved qlub HTML page may be available in the repository or attached context under a name similar to:

```text
Qlub_ _ Menu.html
```

Review it before implementing the customer UI.

Use it as a product-flow and visual-density reference only.

The useful patterns include:

- A compact mobile-width application shell.
- Restaurant cover image.
- Restaurant logo and identity near the top.
- A search field near the top of the menu.
- Horizontally scrollable category tabs.
- Menu sections separated by clear dividers.
- Menu item rows with image, title, description, and price.
- Skeleton loading placeholders.
- Mobile bottom sheets or drawers for focused interactions.
- Large full-width actions.
- A restrained footer.
- Dynamic restaurant accent color.

Do not copy:

- HTML markup.
- CSS class names.
- JavaScript bundles.
- Images.
- Logos.
- Icons.
- Text.
- Brand names.
- Analytics.
- GTM.
- Meta Pixel.
- Clarity.
- Login behavior.
- Language controls.
- Passcode behavior.
- Tracking IDs.
- Network resources.
- Terms copy.

Create an original design inspired by the general flow.

If the reference file is absent, proceed using the detailed UI requirements in this prompt. Do not stop the build.

---

# 19. Visual design direction

Create a premium, modern hospitality-fintech interface.

It should feel:

- Fast.
- Calm.
- Trustworthy.
- Polished.
- Minimal.
- Mobile-native.
- Restaurant-branded.
- Easy to use with one hand.

Do not make it feel like:

- A generic admin dashboard.
- A desktop SaaS product shrunk onto mobile.
- A food-delivery cart.
- A crypto app.
- A complicated banking portal.

## App shell

On mobile:

- Full viewport width.
- Designed down to 360px.
- Respect safe-area insets.
- White or slightly warm neutral surface.
- No horizontal overflow.
- Sticky controls must not cover content.

On desktop:

- Center the customer experience.
- Maximum width around 560–620px.
- Use a soft neutral background outside the application shell.
- Do not stretch menu rows across the full desktop.

## Suggested design tokens

These are guidelines, not absolute constraints:

```text
Content horizontal padding: 16px
Section spacing: 20–28px
Item-row vertical padding: 14–18px
Primary button height: 52–56px
Minimum tap target: 44px
Button radius: 14–16px
Card radius: 16–20px
Small badge radius: fully rounded
Item image: approximately 88–104px square
Transition duration: approximately 150–220ms
```

## Typography

Use a clean, highly readable font through `next/font`.

Use restrained hierarchy:

- Restaurant name: strong but not oversized.
- Branch/table details: smaller and muted.
- Category title: semibold.
- Item name: medium or semibold.
- Item description: muted, maximum two or three lines in list view.
- Price: prominent and easy to scan.
- Payment total: highly prominent.

## Dynamic restaurant theme

Each branch has:

- Primary color.
- Logo.
- Cover image.
- Restaurant name.
- Branch name.

Expose safe CSS variables:

```css
--restaurant-primary
--restaurant-primary-foreground
--restaurant-primary-soft
```

Do not generate arbitrary Tailwind class strings from database colors.

Validate colors.

Calculate readable foreground contrast.

If a configured color has poor contrast, use a safe fallback for text and controls.

Use the restaurant color primarily for:

- Selected category.
- Primary CTA.
- Focus ring.
- Small accents.
- Active controls.

Do not recolor every surface.

---

# 20. Customer table/menu page

## Route

```text
/t/[tableToken]
```

## Header area

Show:

- Cover image.
- Restaurant logo.
- Restaurant display name.
- Branch display name.
- Table display name, such as “Table 12.”
- A subtle platform attribution, such as “Powered by Sofra,” using app configuration.

Do not show:

- Login.
- Account creation.
- Language selector.
- Hamburger menu with admin actions.
- Admin controls.
- Waiter controls.

## No-active-session state

Display a compact message:

```text
You’re at Table 12
Browse the menu and order with your waiter.
```

Do not show a payment button.

## Active-session state

When a dining session exists, show a fixed or sticky bottom CTA:

```text
View bill · JOD 24.650
```

or:

```text
View bill · EGP 640.00
```

The amount should be the current unpaid amount, excluding tips.

If another payment is currently reserved, the CTA can show the presently available amount or use a status such as:

```text
View bill
Some payments are in progress
```

Avoid confusing the customer.

## Automatic updates

Poll table experience state:

- Less frequently when there is no session, for example every 10–15 seconds.
- More frequently when there is an active bill, for example every 4–6 seconds.
- Pause polling while the browser tab is hidden.
- Refresh when the tab becomes visible.
- Refresh on window focus.
- Allow manual retry after an error.

When a bill becomes available while the menu page is open:

- Introduce the bill CTA clearly.
- Use a subtle animation.
- Announce the update using an `aria-live` region.
- Do not interrupt the customer with a full-screen modal.

## Menu search

Add a search input with:

- Search icon.
- Clear button.
- Accessible label.
- Debounced filtering.
- Search by item name, description, and category.
- A clear empty state.

Example:

```text
Search the menu
```

## Categories

Add horizontally scrollable category tabs.

Requirements:

- Sticky beneath the header/search area where practical.
- Selected category uses branch accent color.
- Clicking a category scrolls to its section.
- Scrolling menu content updates the selected tab using IntersectionObserver.
- Category labels remain readable.
- Scrollbars may be visually minimized but keyboard and touch scrolling must remain usable.

## Menu sections

Each category contains:

- Category name.
- Optional short description.
- Menu item rows.
- Clear separation between categories.

## Menu item row

Show:

- Item image.
- Item name.
- Short description.
- Price.
- Optional availability or dietary tags.

Use the branch currency formatter.

Clicking an item opens an accessible bottom sheet or dialog with:

- Larger image.
- Full name.
- Full description.
- Price.
- Optional tags.
- Close button.

Do not show “Add,” quantity controls, cart actions, or order actions.

## Menu loading

Create layout-matching skeletons:

- Restaurant identity skeleton.
- Search skeleton if appropriate.
- Category-tab skeletons.
- Multiple item-row skeletons.

Avoid a single centered spinner for the whole page.

## Menu failure

If menu loading fails but the table is valid:

- Preserve restaurant/table identity if available.
- Show a retry action.
- If a bill is active and bill retrieval works, still allow bill access.
- Do not incorrectly state that the table is invalid.

---

# 21. Bill page

## Route

```text
/t/[tableToken]/bill
```

For a session-specific shared link, the application may use a separate access-context resolver while reusing the same bill components.

## Header

Show:

- Back to menu.
- Restaurant name.
- Table name.
- “Your bill.”
- Last updated time or subtle sync status.

## Bill line items

For every POS bill line show:

- Quantity.
- Item name snapshot from POS.
- Unit price where useful.
- Line total.
- Optional note if the item does not map to a current menu item.

Do not calculate the authoritative bill from menu items.

## Totals section

Show:

- Subtotal.
- Service charge.
- Tax/VAT label from POS/branch.
- Total bill.
- Already paid.
- Payments in progress, if any.
- Remaining bill.

Make the remaining amount the visually dominant amount.

## Actions

Primary:

```text
Pay full remaining
```

Secondary:

```text
Split bill
```

Additional:

```text
Ask others to pay
```

“Ask others to pay” must create or retrieve a session-specific share link that expires when the dining session closes.

Do not simply share the permanent table QR URL for this action if a safer session-bound share link is implemented.

Use:

- Web Share API where supported.
- Clipboard fallback.
- A visible confirmation message.

## Fully paid state

If the session is already paid or closed:

```text
This bill has been fully paid.
```

Do not show another payment button.

Provide receipt access only for the customer’s known payment session where appropriate.

## Bill update state

If the bill changes after page load:

- Refresh the displayed version.
- Explain briefly:
  > Your bill was updated by the restaurant.
- Recalculate available payment choices.
- Do not preserve a stale client-calculated amount as authoritative.

---

# 22. Split page

## Route

```text
/t/[tableToken]/split
```

Show three choices in the wider product model, but only two split methods are required here because full payment already exists on the bill page:

1. Split equally.
2. Pay a custom amount.

Do not implement item-based splitting.

## Equal split

Ask:

```text
How many people are sharing?
```

Use a counter with sensible limits, for example:

```text
2–20 people
```

Also ask:

```text
How many shares are you paying?
```

Example:

```text
4 people sharing
You are paying 2 shares
```

Show a live estimate.

The estimate is not authoritative until confirmed by the server.

Server rule:

- Work from the currently available unpaid and unreserved balance.
- Use integer minor units.
- Avoid floating-point operations.
- Do not allow the result to exceed the available amount.
- Ensure the final payer can always pay the remaining rounding difference.
- If all shares are selected, use the full available amount.
- Return the authoritative result when creating the payment session.

Clearly explain that a small rounding difference can remain for the final payer when the amount does not divide evenly.

## Custom amount

Use:

- Currency prefix or label.
- Decimal-aware text parsing.
- Mobile numeric keyboard.
- Clear minimum and maximum guidance.
- Current remaining balance.
- Inline validation.

Do not parse the value with naive floating-point multiplication.

Create helpers that convert display strings into minor units safely according to the branch currency exponent.

Reject:

- Zero.
- Negative amount.
- More than the available balance.
- Invalid decimal precision.
- Amount below the configured provider/branch minimum.
- Amount containing unexpected characters.

## Continue action

When the customer continues:

- Preserve the chosen allocation.
- Move to checkout/tip.
- Re-read the session before creating a reservation.
- If the bill version changed, show an updated amount and require acknowledgement where material.

---

# 23. Payment reservation and concurrency rules

This must be server-side and transactional.

Do not trust React state as payment truth.

## Reservation creation

When a customer begins checkout:

1. Validate the table or share access token.
2. Validate the dining-session ID.
3. Validate the expected bill version.
4. Lock the dining-session row.
5. Expire stale reservations where appropriate.
6. Recalculate:
   - Total bill.
   - Already-paid amount.
   - Active reserved amount.
   - Available amount.
7. Calculate the requested bill allocation from the selected method.
8. Validate the amount.
9. Calculate the tip.
10. Insert a payment session.
11. Reserve the bill amount.
12. Commit the database transaction.
13. Create the provider payment using an idempotency key.
14. Store the provider payment ID.
15. Return the provider client action.

If provider creation fails:

- Mark the payment session failed.
- Release the reservation transactionally.
- Return a safe error.
- Do not leave a phantom reservation.

## Reservation duration

Use a configurable reservation duration, for example 15 minutes.

Store:

```text
reservation_expires_at
```

When a reservation expires:

- Mark the payment session expired.
- Decrement the dining session’s reserved amount.
- Do so idempotently.
- Do not release a reservation that already succeeded.

Provide a database function and a developer maintenance command.

Also run lazy expiration before creating new reservations.

## Concurrency example

Starting state:

```text
Total remaining: JOD 20.000
Reserved:        JOD 0.000
Available:       JOD 20.000
```

Guest A reserves:

```text
JOD 12.000
```

New state:

```text
Remaining: JOD 20.000
Reserved:  JOD 12.000
Available: JOD 8.000
```

Guest B must not be allowed to reserve JOD 12.000.

Guest B may reserve at most JOD 8.000.

## Successful payment

After webhook-confirmed success:

1. Lock payment session.
2. Lock dining session.
3. Confirm event is not already processed.
4. Confirm provider payment ID matches.
5. Confirm provider amount and currency match expected charge.
6. Mark payment session succeeded.
7. Decrease reserved bill amount.
8. Increase paid bill amount by the bill allocation only.
9. Record tip separately.
10. Insert the payment record.
11. Generate a receipt reference.
12. Recalculate remaining bill.
13. If remaining is zero, move session to paid.
14. Enqueue or execute POS payment synchronization.
15. Move session to closed after successful synchronization.

All state transitions must be idempotent.

## Failed or cancelled payment

On provider-confirmed failure or cancellation:

- Mark payment session failed/cancelled.
- Release reservation once.
- Preserve failure reason safely.
- Let the customer retry through a new or properly reused session.
- Do not reduce the bill.

## Duplicate provider events

Store provider webhook-event IDs with a unique constraint.

A duplicate webhook must return success without applying the payment twice.

---

# 24. Bill changes during payment

The waiter may add an item while a customer is paying.

Example:

```text
Customer reserved the previous remaining amount: JOD 20.000
Waiter adds an item:                           JOD 3.000
Latest total remaining after successful pay:   JOD 3.000
```

The payment may still succeed for the reserved amount.

Do not claim the dining session is fully paid if the latest POS bill total is now higher.

On webhook success:

- Apply only the reserved bill allocation.
- Re-read or use the latest synchronized bill total.
- If a balance remains, mark the dining session partially paid.
- Show the updated remaining amount.

If the POS decreases a bill below already-paid plus reserved amounts:

- Do not silently corrupt totals.
- Mark the session as `reconciliation_required`.
- Prevent new payments.
- Log a structured operational error.
- Explain the limitation in the README.

---

# 25. Dining-session states

Use an explicit state model.

Suggested statuses:

```ts
type DiningSessionStatus =
  | "open"
  | "partially_paid"
  | "paid"
  | "closed"
  | "cancelled"
  | "reconciliation_required";
```

Meaning:

## open

- Bill exists.
- Nothing has been successfully paid.

## partially_paid

- At least one successful bill allocation exists.
- Remaining bill is greater than zero.

## paid

- Latest authoritative bill balance is zero.
- No more payments are accepted.
- POS synchronization or final closure may still be pending.

## closed

- Bill is fully paid.
- Final POS synchronization is complete.
- The permanent table route must no longer expose this bill.

## cancelled

- POS check/session was cancelled without normal payment completion.

## reconciliation_required

- Data conflict prevents safe automatic continuation.

Do not use a dining-session `payment_pending` status.

Pending payments should be represented by payment sessions and reserved amount.

---

# 26. Payment-session states

Suggested states:

```ts
type PaymentSessionStatus =
  | "created"
  | "requires_payment_method"
  | "requires_action"
  | "processing"
  | "succeeded"
  | "failed"
  | "cancelled"
  | "expired";
```

A payment session contains:

- Dining-session ID.
- Provider.
- Provider payment ID.
- Allocation type.
- Bill amount reserved.
- Tip amount.
- Total provider charge.
- Currency.
- Expected bill version.
- Idempotency key.
- Reservation expiration.
- Status.
- Failure code/message where applicable.
- Timestamps.

---

# 27. Suggested PostgreSQL schema

Create proper SQL migrations.

Use UUID primary keys, timezone-aware timestamps, indexes, constraints, and update triggers.

Use `bigint` for monetary minor units.

Use integer checks such as:

```text
amount >= 0
paid_bill_minor >= 0
reserved_bill_minor >= 0
paid_bill_minor <= total_minor
```

## restaurants

Suggested columns:

```text
id uuid primary key
code text unique not null
display_name text not null
is_active boolean not null default true
created_at timestamptz not null
updated_at timestamptz not null
```

## branches

Suggested columns:

```text
id uuid primary key
restaurant_id uuid not null references restaurants
code text not null
display_name text not null
country_code text not null
currency_code text not null
currency_exponent smallint not null
display_locale text not null
timezone text not null
primary_color text not null
logo_path text
cover_image_path text
tax_label text
service_charge_label text
maximum_tip_basis_points integer not null default 10000
minimum_payment_minor bigint not null
is_active boolean not null default true
created_at timestamptz not null
updated_at timestamptz not null
```

Unique:

```text
restaurant_id + code
```

Add checks for:

- Country code format.
- Currency code format.
- Currency exponent range.
- Valid maximum tip range.
- Nonnegative minimum payment.

## dining_tables

Avoid naming the table simply `tables`.

Suggested columns:

```text
id uuid primary key
branch_id uuid not null references branches
table_number text not null
display_name text not null
external_pos_table_id text not null
qr_token_hash text unique not null
qr_token_hint text
qr_token_rotated_at timestamptz
is_active boolean not null default true
created_at timestamptz not null
updated_at timestamptz not null
```

Unique:

```text
branch_id + table_number
branch_id + external_pos_table_id
```

Store only the hashed QR token for non-demo production-style records.

Use SHA-256 or HMAC with a server-side pepper.

The raw token is encoded in the printed QR and should not be logged.

## menu_categories

```text
id uuid primary key
branch_id uuid not null references branches
name text not null
description text
sort_order integer not null default 0
is_active boolean not null default true
created_at timestamptz not null
updated_at timestamptz not null
```

## menu_items

```text
id uuid primary key
branch_id uuid not null references branches
category_id uuid not null references menu_categories
external_menu_item_id text
name text not null
description text
image_path text
price_minor bigint not null
currency_code text not null
tags text[] not null default '{}'
sort_order integer not null default 0
is_available boolean not null default true
created_at timestamptz not null
updated_at timestamptz not null
```

Check:

```text
price_minor >= 0
```

## mock_pos_checks

This table simulates the external POS provider.

```text
id uuid primary key
branch_id uuid not null references branches
table_id uuid not null references dining_tables
external_check_id text not null
status text not null
version integer not null
currency_code text not null
subtotal_minor bigint not null
service_charge_minor bigint not null
tax_minor bigint not null
total_minor bigint not null
paid_minor bigint not null default 0
opened_at timestamptz not null
updated_at timestamptz not null
closed_at timestamptz
```

Unique:

```text
branch_id + external_check_id
```

Allowed mock POS status:

```text
open
paid
closed
cancelled
```

## mock_pos_check_items

```text
id uuid primary key
check_id uuid not null references mock_pos_checks on delete cascade
external_line_id text not null
menu_item_id uuid references menu_items
name_snapshot text not null
quantity integer not null
unit_price_minor bigint not null
line_total_minor bigint not null
sort_order integer not null default 0
created_at timestamptz not null
updated_at timestamptz not null
```

Unique:

```text
check_id + external_line_id
```

## dining_sessions

```text
id uuid primary key
table_id uuid not null references dining_tables
pos_provider text not null
pos_check_id text not null
status dining_session_status not null
version integer not null
currency_code text not null
subtotal_minor bigint not null
service_charge_minor bigint not null
tax_minor bigint not null
total_minor bigint not null
paid_bill_minor bigint not null default 0
reserved_bill_minor bigint not null default 0
opened_at timestamptz not null
last_pos_sync_at timestamptz not null
paid_at timestamptz
closed_at timestamptz
cancelled_at timestamptz
created_at timestamptz not null
updated_at timestamptz not null
```

Unique:

```text
pos_provider + pos_check_id
```

Create a partial unique index enforcing one nonterminal session per table.

Nonterminal statuses should include:

```text
open
partially_paid
paid
reconciliation_required
```

## dining_session_items

Snapshot POS bill lines.

```text
id uuid primary key
dining_session_id uuid not null references dining_sessions on delete cascade
pos_line_id text not null
menu_item_id uuid references menu_items
name_snapshot text not null
quantity integer not null
unit_price_minor bigint not null
line_total_minor bigint not null
sort_order integer not null default 0
created_at timestamptz not null
updated_at timestamptz not null
```

Unique:

```text
dining_session_id + pos_line_id
```

## payment_sessions

```text
id uuid primary key
public_id uuid unique not null
dining_session_id uuid not null references dining_sessions
provider text not null
provider_payment_id text
status payment_session_status not null
allocation_type payment_allocation_type not null
allocation_details jsonb not null
expected_bill_version integer not null
bill_amount_minor bigint not null
tip_minor bigint not null
charge_amount_minor bigint not null
currency_code text not null
idempotency_key text unique not null
reservation_expires_at timestamptz not null
reservation_released_at timestamptz
failure_code text
failure_message text
created_at timestamptz not null
updated_at timestamptz not null
succeeded_at timestamptz
failed_at timestamptz
cancelled_at timestamptz
expired_at timestamptz
```

Constraints:

```text
bill_amount_minor > 0
tip_minor >= 0
charge_amount_minor = bill_amount_minor + tip_minor
```

Provider payment ID should be unique per provider when present.

## payments

```text
id uuid primary key
payment_session_id uuid unique not null references payment_sessions
dining_session_id uuid not null references dining_sessions
provider text not null
provider_payment_id text not null
provider_charge_id text
status text not null
bill_amount_minor bigint not null
tip_minor bigint not null
total_amount_minor bigint not null
currency_code text not null
receipt_number text unique not null
refunded_minor bigint not null default 0
paid_at timestamptz not null
created_at timestamptz not null
updated_at timestamptz not null
```

Do not store:

- Card number.
- CVC.
- Full payment-method details.
- Stripe client secret.
- Unnecessary billing data.

## session_share_links

```text
id uuid primary key
dining_session_id uuid not null references dining_sessions
token_hash text unique not null
token_hint text
expires_at timestamptz not null
revoked_at timestamptz
created_at timestamptz not null
last_used_at timestamptz
```

The link:

- Is bound to one dining session.
- Cannot expose a future session.
- Is invalid after session closure or expiry.

## provider_webhook_events

```text
id uuid primary key
provider text not null
provider_event_id text not null
event_type text not null
processing_status text not null
attempt_count integer not null default 0
last_error text
received_at timestamptz not null
processed_at timestamptz
created_at timestamptz not null
updated_at timestamptz not null
```

Unique:

```text
provider + provider_event_id
```

Do not store a complete sensitive provider payload unless necessary.

Prefer minimal normalized event information.

## integration_outbox

Use a minimal transactional outbox for actions such as:

- Record payment in POS.
- Close POS check.
- Retry failed POS synchronization.

Suggested columns:

```text
id uuid primary key
aggregate_type text not null
aggregate_id uuid not null
event_type text not null
payload jsonb not null
status text not null
attempt_count integer not null default 0
available_at timestamptz not null
processed_at timestamptz
last_error text
created_at timestamptz not null
updated_at timestamptz not null
```

---

# 28. Required database functions or transactional operations

Implement atomic PostgreSQL functions or an equally safe transaction mechanism for:

## reserve_payment_session

Responsibilities:

- Lock session.
- Validate state and version.
- Expire stale reservations if required.
- Compute current availability.
- Compute allocation.
- Compute tip.
- Insert payment session.
- Increment reserved amount.
- Return created payment-session information.

## release_payment_reservation

Responsibilities:

- Lock payment session and dining session.
- Confirm reservation has not already been released.
- Decrement reserved amount.
- Mark released timestamp.
- Mark failed, cancelled, or expired.
- Be idempotent.

## apply_successful_payment

Responsibilities:

- Lock relevant rows.
- Confirm payment session is not already succeeded.
- Verify amount and currency.
- Release reservation.
- Increment paid bill amount.
- Insert payment.
- Update dining-session status.
- Create outbox event where required.
- Be idempotent.

## expire_payment_reservations

Responsibilities:

- Find expired nonterminal payment sessions.
- Release them safely.
- Return count.

## synchronize_pos_check

Responsibilities:

- Create session when the first check appears.
- Update existing session for the same POS check.
- Replace or upsert bill-line snapshots.
- Increment version.
- Preserve successful payment totals.
- Recalculate status.
- Detect impossible/reconciliation conditions.

You may use different names if they are clearer.

Document the transaction model.

---

# 29. Provider abstractions

## MenuProvider

```ts
export interface MenuProvider {
  getBranchMenu(branchId: string): Promise<BranchMenu>;
}
```

Initial implementation:

```text
SupabaseMenuProvider
```

## PosProvider

```ts
export interface PosProvider {
  getOpenCheckForTable(
    input: GetOpenCheckInput,
  ): Promise<PosCheck | null>;

  recordPayment(
    input: RecordPosPaymentInput,
  ): Promise<RecordPosPaymentResult>;

  closeCheck(
    input: ClosePosCheckInput,
  ): Promise<void>;
}
```

Initial implementation:

```text
MockPosProvider
```

The mock provider is backed by the mock POS tables in Supabase.

Future implementations might include:

```text
FoodicsPosProvider
OracleSimphonyPosProvider
MicrosPosProvider
```

Do not make the domain layer import a mock provider directly.

## Repository interfaces

At minimum create boundaries for:

- Restaurant/table lookup.
- Menu retrieval.
- Dining sessions.
- Payment sessions.
- Payments.
- Share links.
- Webhook events.
- Outbox events.

Route handlers should call application services, not write complex Supabase queries directly.

---

# 30. Mock POS integration and developer lifecycle simulation

There is no customer-facing waiter/admin UI.

Do not create `/admin`.

Do not create a hidden public admin page.

Instead, add protected developer tools and CLI scripts.

## Mock POS event endpoint

Create a protected integration endpoint, for example:

```text
POST /api/integrations/mock-pos/events
```

Require a shared secret or HMAC signature.

Use an environment variable:

```env
MOCK_POS_SHARED_SECRET=
```

Supported normalized event types:

```text
check.opened
check.updated
check.cancelled
```

Payload should contain:

- Unique event ID.
- Branch/table external reference.
- POS check ID.
- POS version.
- Currency.
- Totals.
- Bill lines.

Event handling must be idempotent.

Do not expose this endpoint in the customer UI.

## Developer CLI

Create a CLI script such as:

```text
scripts/mock-pos.ts
```

Provide commands such as:

```bash
npm run demo:pos -- open \
  --branch amman-demo \
  --table 12
```

```bash
npm run demo:pos -- add-item \
  --branch amman-demo \
  --table 12 \
  --item chicken-sandwich \
  --quantity 1
```

```bash
npm run demo:pos -- remove-item \
  --branch amman-demo \
  --table 12 \
  --line line-123
```

```bash
npm run demo:pos -- reset \
  --branch amman-demo \
  --table 12
```

The developer tool must:

- Update the mock POS source.
- Trigger or call the same synchronization application service.
- Not directly fake the customer-facing dining-session state in a way that bypasses lifecycle logic.
- Print the resulting check and dining-session state.

Document this clearly.

---

# 31. API design

Use versioned customer APIs.

Use a consistent response structure.

Success:

```json
{
  "data": {},
  "requestId": "..."
}
```

Error:

```json
{
  "error": {
    "code": "BILL_VERSION_MISMATCH",
    "message": "Your bill changed. Review the latest amount before paying.",
    "retryable": true
  },
  "requestId": "..."
}
```

Do not expose stack traces.

Use correct HTTP statuses:

```text
400 invalid input
401/403 invalid protected integration credentials
404 resource or token not found
409 stale version or concurrency conflict
410 expired share/payment session
422 business rule violation
429 rate limit
502 POS/payment provider error
503 temporary dependency failure
```

## Suggested endpoints

### Table experience

```text
GET /api/v1/tables/[tableToken]/experience
```

Returns:

- Restaurant branding.
- Branch.
- Table display information.
- Active-session summary or null.
- Current remaining amount.
- Current reserved amount.
- Last update/version.

Do not include historical session information.

### Menu

```text
GET /api/v1/tables/[tableToken]/menu
```

Returns branch menu.

Menu data may be cached briefly.

### Active bill

```text
GET /api/v1/tables/[tableToken]/bill
```

Returns only the currently active/nonterminal session.

Use:

```http
Cache-Control: private, no-store
```

### Create payment session

```text
POST /api/v1/payment-sessions
```

Request example:

```json
{
  "access": {
    "type": "table",
    "tableToken": "opaque-token"
  },
  "diningSessionId": "uuid",
  "expectedBillVersion": 4,
  "allocation": {
    "type": "equal",
    "people": 4,
    "shares": 1
  },
  "tip": {
    "type": "percentage",
    "basisPoints": 1000
  },
  "clientRequestId": "uuid"
}
```

Custom request:

```json
{
  "access": {
    "type": "table",
    "tableToken": "opaque-token"
  },
  "diningSessionId": "uuid",
  "expectedBillVersion": 4,
  "allocation": {
    "type": "custom",
    "amountMinor": 5000
  },
  "tip": {
    "type": "none"
  },
  "clientRequestId": "uuid"
}
```

Full request:

```json
{
  "access": {
    "type": "table",
    "tableToken": "opaque-token"
  },
  "diningSessionId": "uuid",
  "expectedBillVersion": 4,
  "allocation": {
    "type": "full"
  },
  "tip": {
    "type": "custom",
    "amountMinor": 1000
  },
  "clientRequestId": "uuid"
}
```

The browser must not send trusted:

- Currency.
- Menu price.
- POS item price.
- Subtotal.
- Tax.
- Service charge.
- Final bill total.
- Final charge total.
- Restaurant payment account ID.

The server derives all authoritative values.

Response example:

```json
{
  "data": {
    "paymentSessionId": "uuid",
    "status": "requires_payment_method",
    "expiresAt": "2026-08-06T12:00:00Z",
    "amount": {
      "currency": "JOD",
      "exponent": 3,
      "billMinor": 5000,
      "tipMinor": 500,
      "chargeMinor": 5500
    },
    "clientAction": {
      "type": "stripe_elements",
      "clientSecret": "..."
    }
  }
}
```

Do not log the client secret.

### Payment status

```text
GET /api/v1/payment-sessions/[paymentSessionId]
```

Require a valid scoped access context.

Return:

- Application payment status.
- Paid amount after success.
- Tip.
- Remaining bill.
- Dining-session status.
- Receipt availability.

### Cancel an abandoned payment

Optional:

```text
POST /api/v1/payment-sessions/[paymentSessionId]/cancel
```

Only release safe, nonprocessing reservations.

Do not cancel a payment already processing without checking provider state.

### Create session share link

```text
POST /api/v1/dining-sessions/[diningSessionId]/share-links
```

Require the table-token access context.

Returns an expiring URL:

```text
/s/[shareToken]
```

### Resolve share link

```text
GET /api/v1/share/[shareToken]
```

Scope access only to the linked dining session.

### Stripe webhook

```text
POST /api/webhooks/stripe
```

Use the raw request body.

Verify the Stripe signature.

Do not JSON-parse the body before signature verification.

Use the Node runtime.

---

# 32. Stripe integration requirements

Use Stripe test mode only.

## Environment protection

Reject live keys for this MVP.

If:

```text
STRIPE_SECRET_KEY starts with sk_live_
```

or:

```text
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY starts with pk_live_
```

fail configuration validation with a clear message unless an explicit future production safety mechanism is designed.

Do not include an `ALLOW_LIVE_PAYMENTS` bypass in the initial prototype unless there is a strong reason.

## PaymentIntent creation

Create exactly one provider payment intent per application payment session.

Use a stable Stripe idempotency key based on the payment-session ID or application idempotency key.

Include safe metadata:

```text
payment_session_id
dining_session_id
branch_id
```

Do not include:

- Raw table QR token.
- Card data.
- Customer private data.
- Full bill details.
- Secret values.

Create the PaymentIntent using:

- Server-authoritative amount.
- Server-authoritative currency.
- Automatic payment methods where compatible with the selected API version.
- Appropriate description or metadata.

## Stripe Elements

On the checkout page:

- Initialize Stripe with the publishable test key.
- Render the Payment Element.
- Optionally render Express Checkout Element above it.
- Hide Express Checkout cleanly when no eligible wallet appears.
- Do not leave an empty visual gap.
- Use Stripe Appearance configuration to fit the restaurant theme without compromising readability.
- Do not place Elements inside another iframe.
- Do not host Stripe.js yourself.

Wallet availability depends on:

- Browser.
- Device.
- Customer wallet.
- Stripe account configuration.
- Payment method.
- HTTPS.
- Registered domain.

Document this.

## Payment confirmation

Use a return URL such as:

```text
/t/[tableToken]/payment/[paymentSessionId]/result
```

Handle:

- Immediate card success.
- 3D Secure.
- Redirect payment methods.
- Processing state.
- Failure.
- Return from redirect.
- Page refresh.

The client result is not authoritative.

After calling Stripe confirmation:

- Route to or remain on a confirming page.
- Poll the application payment-status endpoint.
- Show success only after the application database has processed a verified webhook or an equally safe server reconciliation.

## Webhook events

Handle at least:

```text
payment_intent.processing
payment_intent.succeeded
payment_intent.payment_failed
payment_intent.canceled
```

Record but do not fully build operational UI for:

```text
charge.refunded
charge.dispute.created
```

Map Stripe events into normalized provider events.

Webhook handler rules:

1. Read raw body.
2. Read Stripe signature header.
3. Verify signature using `STRIPE_WEBHOOK_SECRET`.
4. Normalize event.
5. Insert or locate provider webhook event.
6. Return safely on duplicate.
7. Apply application transition transactionally.
8. Return a 2xx only after safe processing or durable recording.
9. Do not apply bill payment based solely on a browser callback.
10. Log request/event IDs without leaking secrets.

## Local webhook testing

Document Stripe CLI usage, for example:

```bash
stripe listen --forward-to localhost:3000/api/webhooks/stripe
```

Document how to copy the local webhook signing secret into `.env.local`.

## Test cards

Document official Stripe test cards, including:

```text
4242 4242 4242 4242
```

Also document at least:

- A declined card scenario.
- An authentication-required scenario.

Do not use real card details.

---

# 33. Checkout UI

Checkout can be a dedicated route, for example:

```text
/t/[tableToken]/checkout/[paymentSessionId]
```

## Summary card

Show:

```text
Bill payment
Tip
Total to pay
```

Example:

```text
Bill payment      JOD 10.000
Tip               JOD 1.000
────────────────────────────
Total             JOD 11.000
```

Also show:

- Restaurant.
- Table.
- Remaining bill before this payment where useful.
- Reservation expiration if close to expiring.

## Tip selector

Place tip selection before the final payment controls.

Use:

```text
No tip
10%
15%
20%
Custom
```

Do not use manipulative copy.

Do not make no-tip visually difficult.

## Payment controls

Show available express wallets first when eligible.

Then:

```text
or pay another way
```

Then Payment Element.

Primary action:

```text
Pay JOD 11.000
```

Disable while submitting.

Prevent double submission.

Use an inline error area with `aria-live`.

## Legal/support copy

Use restrained copy such as:

```text
Your payment details are securely collected by the payment provider.
```

Do not claim PCI certification or regulatory status that has not been established.

---

# 34. Payment result and confirmation UI

## Route

```text
/t/[tableToken]/payment/[paymentSessionId]/result
```

## Initial state

Show:

```text
Confirming your payment…
```

Explain:

```text
This can take a few moments. Do not close this page.
```

Poll the application backend with backoff.

Do not show a green success state based only on URL query parameters.

## Successful partial payment

Show:

```text
Payment successful
You paid JOD 6.000
```

Breakdown:

```text
Applied to bill   JOD 5.000
Tip               JOD 1.000
Remaining bill    JOD 15.000
```

Actions:

```text
View receipt
Share remaining bill
Back to bill
```

## Successful final payment

Show:

```text
Payment successful
This table’s bill is fully paid.
```

Breakdown:

```text
Applied to bill
Tip
Total paid
```

Actions:

```text
View receipt
Done
```

“Done” returns to the table/menu experience.

Because the session is closed, the table page should now show menu-only state.

## Processing for an extended period

After a reasonable polling period:

```text
Your payment is still being confirmed.
```

Provide:

- Retry status.
- Refresh.
- Reference ID.
- Do not suggest paying again immediately.

## Failure

Show:

- Clear failure reason where safe.
- Reservation-release status.
- Retry payment.
- Back to bill.

Never expose a provider stack trace.

---

# 35. Receipt

Provide a server-derived web receipt.

Do not build the receipt from browser state.

Suggested route:

```text
/t/[tableToken]/receipt/[paymentSessionId]
```

or a properly scoped receipt token.

Show:

- Restaurant legal/display name.
- Branch.
- Table.
- Payment date and time in branch timezone.
- Receipt number.
- Bill/session reference.
- Payment reference.
- Bill amount paid.
- Tip.
- Total charged.
- Currency.
- Payment status.
- Provider name in a restrained manner.
- Refund status if relevant.

Do not show:

- Full card number.
- CVC.
- Stripe client secret.
- Raw provider payload.
- Raw table token.

Add print-friendly styling.

Add copy/share receipt actions where supported.

Do not claim that a receipt was emailed.

Email receipt delivery is not part of this MVP unless a real email provider is explicitly added.

List email delivery under the next phase.

Remove the original rating screen.

Do not add a state-only 1–5 star rating.

---

# 36. Session-specific share link

“Ask others to pay” should not expose future guests’ sessions.

Implement a session-specific share link:

```text
/s/[shareToken]
```

The share token must:

- Be high entropy.
- Be stored hashed.
- Be associated with exactly one dining session.
- Have an expiration.
- Be invalidated when the dining session closes.
- Never resolve to a future session.
- Never expose the table’s raw permanent QR token.

The shared experience may show:

- Restaurant.
- Branch.
- Table label.
- Current bill.
- Remaining amount.
- Payment options.

It should not show unrelated historical sessions.

When expired or closed:

```text
This bill link is no longer active.
```

Do not automatically redirect an expired share link to the current table session.

---

# 37. QR token handling

Use cryptographically secure random tokens.

Suggested minimum:

- 24–32 random bytes.
- Base64url or URL-safe encoding.
- No sequential values.

Hash tokens before database lookup.

Use a server-side pepper if implemented.

Never log raw table tokens.

Where structured logging includes a table reference, use:

- Table database ID after authorization.
- Token hint.
- Hash prefix.

Do not include tokens in analytics.

Add:

```http
Referrer-Policy: no-referrer
```

or an equivalently strict policy on tokenized customer pages.

Add no-index metadata:

```text
noindex
nofollow
```

for:

- Table pages.
- Share pages.
- Bill pages.
- Checkout pages.
- Payment-result pages.
- Receipts.

---

# 38. QR generator CLI

Do not create a customer-visible or public admin QR page.

There must be no:

```text
/admin
/admin/qr
/tools/qr customer page
```

Create only a CLI/developer utility.

Suggested path:

```text
scripts/generate-qr.ts
```

Suggested command:

```bash
npm run qr:generate -- \
  --base http://192.168.1.20:3000 \
  --branch amman-demo \
  --tables 1,2,3,4,5,6,7,8,9,10,11,12
```

Features:

- Accept base URL.
- Accept branch code.
- Accept table numbers.
- Accept output directory.
- Generate or rotate secure table tokens.
- Store only the token hash in Supabase for non-demo records.
- Generate PNG QR files.
- Print a concise manifest.
- Warn before rotating an existing token.
- Support a `--force` or `--rotate` flag for deliberate rotation.
- Do not rotate tokens accidentally.
- Do not run automatically during `postinstall`.
- Do not commit private production token manifests.

Suggested output:

```text
public/qr/amman-demo/table-1.png
public/qr/amman-demo/table-2.png
```

For deterministic demo seed data, it is acceptable to have clearly marked public demo tokens in fixtures.

Document that physical-phone testing must use a reachable LAN or HTTPS tunnel address rather than `localhost`.

---

# 39. Demo seed data

Create meaningful demo data for both markets.

## Jordan demo

Restaurant:

```text
Sofra Demo Kitchen
```

Branch:

```text
Amman Demo Branch
```

Configuration:

```text
Country: JO
Currency: JOD
Exponent: 3
Locale: en-JO
Timezone: Asia/Amman
```

Create:

- Tables 1–12.
- A read-only menu.
- At least 5 categories.
- At least 3–5 items in each category.
- Local placeholder images.
- One table with no dining session.
- One table with an active bill.
- One table with a partially paid bill if practical.

Recommended:

```text
Table 1: menu only
Table 12: active open bill
```

## Egypt demo

Restaurant or branch:

```text
Sofra Demo Kitchen
Cairo Demo Branch
```

Configuration:

```text
Country: EG
Currency: EGP
Exponent: 2
Locale: en-EG
Timezone: Africa/Cairo
```

Create:

- Several demo tables.
- A menu.
- At least one active bill.

## Bill content

Use realistic, original demo items.

Do not copy qlub restaurant content.

Example categories:

- Breakfast.
- Starters.
- Mains.
- Sandwiches.
- Desserts.
- Coffee.
- Cold drinks.

Example bill:

```text
2 × Iced Latte
1 × Grilled Chicken Sandwich
1 × Caesar Salad
1 × Chocolate Cake
```

Include:

- Subtotal.
- Service charge.
- Tax/VAT label.
- Total.
- Version.
- POS check ID.

Ensure totals are mathematically consistent.

---

# 40. Demo landing page

## Route

```text
/
```

Create a simple developer-friendly landing page.

It can explain:

```text
Sofra is a mobile restaurant menu and pay-at-table prototype.
```

Provide links to:

- Jordan menu-only table.
- Jordan active-bill table.
- Egypt demo table.

Do not make this a large marketing-site project.

Do not expose admin functionality.

Clearly mark it as a demo when enabled.

Allow disabling the demo landing page through configuration for future deployment.

---

# 41. Money implementation

Create a domain `Money` type.

Example:

```ts
export type CurrencyCode = "JOD" | "EGP";

export type Money = {
  currency: CurrencyCode;
  amountMinor: number;
};
```

Validate:

```ts
Number.isSafeInteger(amountMinor)
```

Never use binary floating point for authoritative money calculations.

Do not do:

```ts
const amountMinor = Number(input) * 100;
```

Create safe helpers:

```text
parseMoneyInput
formatMoney
addMoney
subtractMoney
calculatePercentageTip
calculateEqualShare
```

Use string parsing for decimal input.

Reject more decimal places than the currency allows.

Use `Intl.NumberFormat` for display with explicit fraction digits.

Write extensive unit tests.

## Equal-split rounding

For an available amount that does not divide evenly:

- Use integer division.
- Never over-reserve.
- Allow the final payment to cover the remaining minor units.
- Show the precise server-computed amount after reservation.

Example:

```text
JOD 10.000 / 3
```

Possible shares:

```text
JOD 3.333
JOD 3.333
Final remaining JOD 3.334
```

Use one documented deterministic strategy.

---

# 42. Caching and freshness

Menu data may be cached briefly.

Live bills and payment state must not be publicly cached.

For bill and payment responses use:

```http
Cache-Control: private, no-store
```

Use dynamic rendering or equivalent for:

- Bill pages.
- Checkout.
- Result.
- Receipt where access scoped.
- Share pages.

Do not depend on default framework caching behavior.

Explicitly configure freshness.

When menu data is cached:

- Cache by branch.
- Do not cache the active bill with it.
- Allow revalidation.

---

# 43. Error states to implement

Create polished states for:

## Table and QR

- Invalid QR token.
- Revoked QR token.
- Inactive table.
- Inactive branch.
- Inactive restaurant.

## Menu

- Menu unavailable.
- No categories.
- No search results.
- Item image unavailable.

## Dining session

- No open bill.
- Bill not yet available.
- Bill updated.
- Bill closed.
- Bill cancelled.
- Reconciliation required.
- POS temporarily unavailable.

## Payment

- Stale bill version.
- Requested amount exceeds available amount.
- Another payment reserved part of the balance.
- Payment reservation expired.
- Payment declined.
- Payment cancelled.
- Authentication required.
- Payment processing.
- Payment status unknown.
- Provider temporarily unavailable.
- Currency not supported by configured provider.
- Duplicate client submission.
- Network lost after confirmation.
- Payment succeeded but result page reloads.
- Payment succeeded while the bill gained additional items.
- Bill fully paid by another guest.

## Share link

- Invalid.
- Expired.
- Revoked.
- Session closed.

Every error should have:

- Human-readable message.
- Stable machine code.
- Retryability indicator.
- Safe next action.

---

# 44. Security requirements

Implement a security baseline suitable for a payment prototype.

## Secrets

- Validate environment variables.
- Keep secrets server-only.
- Add `.env.local` to `.gitignore`.
- Do not print secrets.
- Do not commit secrets.
- Do not log Stripe client secrets.
- Do not log raw QR tokens.
- Do not expose Supabase service role.

## Input validation

Validate:

- Tokens.
- UUIDs.
- Allocation type.
- Party size.
- Shares.
- Custom amount.
- Tip.
- Currency-derived precision.
- Provider event structure.
- CLI arguments.

## Origin checks

For sensitive browser POST routes:

- Validate `Origin`/`Host` where appropriate.
- Reject obviously cross-origin requests.
- Do not rely only on client-side controls.

## Rate limiting

Implement a rate-limiter abstraction.

Apply baseline limits to:

- Table resolution.
- Bill polling.
- Payment-session creation.
- Share-link creation.
- Mock POS integration route.

A database-backed limiter is preferable if practical.

If an in-memory limiter is used only for local development:

- Clearly label its serverless limitations.
- Keep the interface replaceable.
- Do not claim it is production-grade.

Hash IP-related keys with a server secret rather than storing raw IP addresses where practical.

## Security headers

Configure appropriate headers, including:

- Content Security Policy compatible with Stripe.
- `frame-ancestors 'none'` unless embedding is intentionally supported.
- `X-Content-Type-Options: nosniff`.
- `Referrer-Policy`.
- `Permissions-Policy`.
- HSTS in production HTTPS environments.
- No-index headers for customer-token pages.

Allow only required Stripe origins in CSP.

Do not copy qlub analytics or third-party tracking origins.

## XSS and untrusted data

- Render restaurant/menu text as plain text.
- Do not use `dangerouslySetInnerHTML`.
- Validate image paths.
- Prefer local demo images.
- Validate dynamic colors.
- Do not allow arbitrary HTML from menu descriptions.

## Payment privacy

Do not store card data.

Do not send card data through application APIs.

Let Stripe Elements collect payment details.

## Database permissions

- Enable RLS.
- Revoke unnecessary function permissions.
- Use unique constraints for idempotency.
- Use transactions for all financial state transitions.

---

# 45. Accessibility requirements

Target WCAG 2.2 AA principles.

Requirements:

- Semantic headings.
- Proper buttons rather than clickable `div`s.
- Form labels.
- Error descriptions.
- Visible keyboard focus.
- Focus management in dialogs and sheets.
- Escape closes noncritical modals.
- `aria-live` for:
  - Bill appearance.
  - Bill updates.
  - Payment processing.
  - Payment success/failure.
- Minimum touch target around 44px.
- Sufficient dynamic color contrast.
- Respect `prefers-reduced-motion`.
- Do not disable browser zoom.
- Images have useful alt text or empty alt when decorative.
- Category tabs are keyboard accessible.
- Search is keyboard accessible.
- Counters have accessible names.
- Currency input has accessible instructions.
- Stripe errors are announced.

Test important screens with keyboard navigation.

---

# 46. Performance requirements

- Keep the initial menu experience fast.
- Do not load Stripe on menu pages.
- Use optimized local images.
- Use `next/image`.
- Lazy-load below-the-fold menu images.
- Server-render the initial table/menu shell.
- Hydrate only interactive areas.
- Use skeletons rather than blocking spinners.
- Avoid huge client bundles.
- Avoid Material UI unless already established.
- Pause background polling when page is hidden.
- Use request deduplication.
- Avoid unnecessary Supabase round trips.
- Add database indexes for token, session, status, and provider lookups.
- Avoid N+1 menu queries.

---

# 47. Logging and observability

Create a small structured logger abstraction.

Include:

- Request ID.
- Route.
- Dining-session ID when authorized.
- Payment-session ID.
- Provider event ID.
- Result status.
- Duration.

Do not include:

- Raw QR token.
- Stripe client secret.
- Service-role key.
- Full webhook body.
- Card information.
- Raw IP if avoidable.
- Sensitive customer data.

Log important state transitions:

```text
dining_session.opened
dining_session.updated
payment_session.reserved
payment_session.provider_created
payment.processing
payment.succeeded
payment.failed
reservation.released
dining_session.paid
dining_session.closed
pos_sync.failed
```

Use neutral internal event names.

---

# 48. Project structure

Use a layered, brand-neutral structure.

A suggested structure:

```text
src/
  app/
    (marketing)/
      page.tsx

    t/
      [tableToken]/
        page.tsx
        loading.tsx
        error.tsx

        bill/
          page.tsx
          loading.tsx

        split/
          page.tsx

        checkout/
          [paymentSessionId]/
            page.tsx

        payment/
          [paymentSessionId]/
            result/
              page.tsx

        receipt/
          [paymentSessionId]/
            page.tsx

    s/
      [shareToken]/
        page.tsx
        bill/
          page.tsx

    api/
      v1/
        tables/
          [tableToken]/
            experience/
              route.ts
            menu/
              route.ts
            bill/
              route.ts

        payment-sessions/
          route.ts
          [paymentSessionId]/
            route.ts
            cancel/
              route.ts

        dining-sessions/
          [diningSessionId]/
            share-links/
              route.ts

        share/
          [shareToken]/
            route.ts

      webhooks/
        stripe/
          route.ts

      integrations/
        mock-pos/
          events/
            route.ts

  components/
    app/
      AppBrand.tsx
      AppFooter.tsx

    restaurant/
      RestaurantHero.tsx
      RestaurantIdentity.tsx
      TableBadge.tsx

    menu/
      MenuSearch.tsx
      CategoryTabs.tsx
      MenuCategorySection.tsx
      MenuItemRow.tsx
      MenuItemSheet.tsx
      MenuSkeleton.tsx

    bill/
      BillHeader.tsx
      BillLineItems.tsx
      BillTotals.tsx
      BillActions.tsx
      BillStatusBanner.tsx

    split/
      SplitMethodSelector.tsx
      EqualSplitControl.tsx
      CustomAmountControl.tsx

    checkout/
      TipSelector.tsx
      PaymentSummary.tsx
      PaymentProviderRenderer.tsx

    payments/
      PaymentStatusView.tsx
      providers/
        stripe/
          StripeElementsForm.tsx
          StripeExpressCheckout.tsx
        mock/
          MockPaymentForm.tsx

    receipt/
      ReceiptView.tsx

    shared/
      Button.tsx
      BottomSheet.tsx
      Dialog.tsx
      ErrorState.tsx
      EmptyState.tsx
      LoadingState.tsx
      MoneyText.tsx

  config/
    app.ts
    env.ts
    currencies.ts
    markets.ts

  domain/
    money/
      money.ts
      format.ts
      parse.ts
      split.ts
      tip.ts

    restaurant/
      models.ts

    menu/
      models.ts

    dining-session/
      models.ts
      states.ts
      rules.ts

    payment/
      models.ts
      states.ts
      rules.ts

  application/
    table-experience/
      resolveTableExperience.ts

    menu/
      getBranchMenu.ts

    dining-session/
      synchronizeDiningSessionFromPos.ts
      closeDiningSession.ts

    payment/
      createPaymentSession.ts
      getPaymentSessionStatus.ts
      applyProviderPaymentEvent.ts
      expirePaymentReservations.ts

    sharing/
      createSessionShareLink.ts
      resolveSessionShareLink.ts

  infrastructure/
    database/
      repositories/
        interfaces.ts

      supabase/
        adminClient.ts
        generatedTypes.ts
        restaurantRepository.ts
        menuRepository.ts
        diningSessionRepository.ts
        paymentRepository.ts
        shareLinkRepository.ts
        webhookEventRepository.ts
        outboxRepository.ts

    menu/
      SupabaseMenuProvider.ts

    pos/
      PosProvider.ts
      MockPosProvider.ts

    payments/
      PaymentProvider.ts
      providerRegistry.ts

      stripe/
        StripePaymentProvider.ts
        stripeClient.ts
        normalizeStripeEvent.ts

      mock/
        MockPaymentProvider.ts

    security/
      tokenHash.ts
      origin.ts
      rateLimit.ts
      requestId.ts

    logging/
      logger.ts

  hooks/
    useTableExperience.ts
    useActiveBill.ts
    usePaymentStatus.ts

  lib/
    api/
      response.ts
      errors.ts
      fetcher.ts

    utils/
      cn.ts
      dates.ts

scripts/
  generate-qr.ts
  mock-pos.ts
  expire-payment-reservations.ts

supabase/
  config.toml
  migrations/
  seed.sql

public/
  brand/
  demo/
    menu/
    restaurants/
  qr/

tests/
  unit/
  integration/
  e2e/

docs/
  architecture.md
  state-machines.md
```

You may improve this layout.

Explain meaningful changes.

---

# 49. Environment variables

Create `.env.example`.

Suggested variables:

```env
# Public application branding
NEXT_PUBLIC_APP_NAME=Sofra
NEXT_PUBLIC_APP_SHORT_NAME=Sofra
NEXT_PUBLIC_APP_DESCRIPTION=Browse the menu and pay your restaurant bill from your phone.
NEXT_PUBLIC_BASE_URL=http://localhost:3000

# Supabase - server only
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# Payment provider
PAYMENT_PROVIDER=stripe

# Stripe test mode
STRIPE_SECRET_KEY=sk_test_xxx
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# Mock POS integration
MOCK_POS_SHARED_SECRET=replace-with-a-long-random-value

# Token hashing
TOKEN_HASH_PEPPER=replace-with-a-long-random-value

# Rate limiting
RATE_LIMIT_HASH_SECRET=replace-with-a-long-random-value

# Runtime behavior
PAYMENT_RESERVATION_TTL_SECONDS=900
NO_SESSION_POLL_INTERVAL_MS=12000
ACTIVE_BILL_POLL_INTERVAL_MS=5000
MENU_REVALIDATE_SECONDS=300
ENABLE_DEMO_LANDING=true
```

Validate environment variables at startup or first use.

Make variables conditionally required:

- Stripe keys required when `PAYMENT_PROVIDER=stripe`.
- Mock payment provider does not require Stripe keys.
- Test/build environments may use safe mocks.

Do not put secret variables in client bundles.

---

# 50. Package scripts

Add scripts appropriate to the repository.

Suggested:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:integration": "vitest run tests/integration",
    "test:e2e": "playwright test",
    "db:start": "supabase start",
    "db:stop": "supabase stop",
    "db:reset": "supabase db reset",
    "db:types": "supabase gen types typescript --local > src/infrastructure/database/supabase/generatedTypes.ts",
    "qr:generate": "tsx scripts/generate-qr.ts",
    "demo:pos": "tsx scripts/mock-pos.ts",
    "maintenance:expire-payments": "tsx scripts/expire-payment-reservations.ts"
  }
}
```

Adapt to remote Supabase if local Docker is unavailable.

Do not silently remove useful existing scripts.

---

# 51. Testing requirements

## Unit tests

Test money logic thoroughly.

Required examples:

- Parse `24.650` JOD.
- Reject `24.6500` JOD.
- Parse `640.00` EGP.
- Reject `640.001` EGP.
- Format zero.
- Format large safe amount.
- Equal split with exact division.
- Equal split with remainder.
- Multiple shares.
- Custom amount at minimum.
- Custom amount above remaining.
- Percentage tip.
- Custom tip.
- Zero tip.
- Maximum tip.
- Tip does not reduce bill.
- Money currency mismatch protection.

Test state-transition rules:

- No session to open.
- Open to partially paid.
- Partially paid to paid.
- Paid to closed.
- Closed cannot accept payment.
- Cancelled cannot accept payment.
- Reconciliation required cannot accept payment.

## Integration tests

Run against local Supabase where available.

Required:

### Session creation

- Scanning does not create a session.
- First POS check creates one session.
- Repeated POS event is idempotent.
- Later POS update modifies the same session.
- New POS check after closure creates a new session.

### Reservation

- Full reservation.
- Equal reservation.
- Custom reservation.
- Stale version returns conflict.
- Amount over available is rejected.
- Two concurrent reservations cannot overpay.
- Expired reservation releases balance.
- Duplicate client idempotency returns same payment session.

### Payment success

- Successful event applies bill allocation.
- Tip stored separately.
- Duplicate webhook is a no-op.
- Final payment changes session to paid.
- Successful POS sync changes session to closed.
- POS sync failure leaves durable retry work.
- Historical bill not returned through permanent table route after closure.

### Payment failure

- Failure releases reservation.
- Cancellation releases reservation.
- Duplicate failure does not double-release.

### Bill update

- POS adds item after reservation.
- Payment succeeds for reserved amount.
- New remaining balance is correct.
- Session remains partially paid.

### Security

- Anonymous Supabase access cannot read/write protected tables.
- Invalid table token returns not found.
- Share token cannot access another session.
- Expired share token fails.
- Raw token is not included in structured log fixtures.

## Component tests

Test:

- Menu search.
- Category navigation.
- Empty search state.
- Bill totals.
- Equal split counters.
- Custom money input.
- Tip selector.
- Payment status states.
- Accessibility labels.

## E2E tests

Use MockPaymentProvider for deterministic tests.

Required flows:

### Menu-only

```text
Open table token with no active session
→ See menu
→ No pay CTA
→ Search menu
→ Open item details
```

### Session appears

```text
Open menu-only table
→ Trigger mock POS open event
→ Poll detects session
→ View bill CTA appears
```

### Full payment

```text
Open active bill
→ Pay full
→ No tip
→ Mock success
→ Bill closes
→ Return to table
→ Menu-only state
```

### Partial equal split

```text
Choose equal split
→ Pay one share
→ Success
→ Remaining balance shown
→ Session stays open
```

### Custom payment and tip

```text
Enter custom bill amount
→ Add custom tip
→ Pay
→ Receipt displays separate amounts
```

### Concurrent/stale state

```text
Open two contexts
→ One reserves/pays
→ Other receives updated balance/conflict
```

### Invalid access

- Invalid QR.
- Expired share link.
- Closed session.

## Manual Stripe checklist

Document:

- Start app.
- Start Stripe webhook forwarding.
- Open active demo table.
- Create Stripe PaymentIntent.
- Pay with test card.
- Complete authentication-required flow.
- Confirm webhook updates the database.
- Confirm result page waits for server status.
- Confirm session closure.

---

# 52. README requirements

Create a comprehensive `README.md`.

It must include:

## Product summary

Explain:

- Same QR is used before and after dining.
- Menu is read-only.
- Customer orders with waiter.
- Waiter’s POS order starts the dining session.
- Full payment closes the session.
- Partial payments keep it open.

## Current working name

Explain that Sofra is a configurable working name.

Explain that internal architecture is brand-neutral.

## Architecture

Explain:

- Next.js customer application.
- Supabase PostgreSQL.
- Repository layer.
- MenuProvider.
- PosProvider.
- PaymentProvider.
- Stripe adapter.
- Mock adapter.
- Dining-session lifecycle.
- Reservation strategy.
- Webhook authority.
- Transactional/outbox behavior.

## Setup

Include:

- Required software.
- Install dependencies.
- Create Supabase project or run local Supabase.
- Apply migrations.
- Seed data.
- Generate types.
- Configure environment.
- Start app.
- Start Stripe CLI listener.
- Generate QR codes.
- Use mock POS CLI.

## Demo routes

List demo table URLs without exposing real secrets.

Explain which demo table is:

- Menu-only.
- Open bill.
- Partially paid.

## Mock POS commands

Show:

- Open check.
- Add item.
- Reset session.

Explain that these simulate waiter/POS activity.

## Stripe test mode

Include:

- Required test keys.
- Webhook secret.
- Test card.
- Decline test.
- Authentication test.
- Wallet limitations.
- HTTPS/domain requirements.
- The fact that live provider approval for Jordan/Egypt is outside the prototype scope.

## Database

Include:

- Migration commands.
- Reset command.
- Seed behavior.
- RLS model.
- Service-role security warning.

## Route map

Document all customer and API routes.

## State machines

Document dining-session and payment-session states.

## Security notes

Explain:

- Opaque QR tokens.
- Hashed storage.
- No direct browser-Supabase access.
- Server-side amount calculation.
- Payment reservations.
- Webhook idempotency.
- No card-data storage.
- No public admin route.
- No analytics in MVP.

## Testing

List all test commands.

## Important deviations

Document any deliberate improvement or deviation from this prompt.

## Next phase

List:

- Real POS integration.
- Foodics/Simphony/Micros adapters.
- Payoneer or alternative payment provider evaluation.
- Production payment-provider onboarding for Jordan/Egypt.
- Restaurant operations portal as a separate protected application.
- Restaurant onboarding.
- Item-level splitting.
- Email receipt delivery.
- Refund operations.
- Dispute handling.
- Restaurant settlement and payouts.
- Platform fees.
- Stripe Connect or alternative marketplace architecture.
- Tip reporting.
- Customer accounts only if justified.
- Arabic only if product research later requires it.
- Additional countries and currencies.
- Proximity/passcode protections if required.
- Production monitoring and alerting.

---

# 53. Additional documentation

Create:

```text
docs/architecture.md
docs/state-machines.md
```

## architecture.md

Include:

- Component/layer diagram in Mermaid.
- Request flow.
- Table resolution.
- POS synchronization.
- Payment creation.
- Webhook processing.
- Database boundaries.
- Provider replacement points.

## state-machines.md

Include Mermaid state diagrams for:

- Dining session.
- Payment session.
- Mock POS check.

Also document edge cases:

- Bill changes during payment.
- Duplicate webhook.
- POS sync failure.
- Reservation expiration.
- Session closure.
- New guests at same table.

---

# 54. Implementation phases

Proceed in this order.

Do not stop after a phase unless blocked.

## Phase 0: repository inspection

- Inspect repository.
- Inspect Git.
- Inspect reference HTML.
- Inspect package manager.
- Present concise implementation plan.
- Proceed.

## Phase 1: scaffold and tooling

- Set up Next.js if needed.
- TypeScript.
- Tailwind.
- ESLint.
- Test tooling.
- Environment validation.
- Brand configuration.
- Base layout.
- Security headers.

## Phase 2: database

- Supabase initialization.
- Migrations.
- Enums.
- Tables.
- Indexes.
- RLS.
- Function permissions.
- Transaction functions.
- Seed data.
- Generated types.

## Phase 3: domain and architecture

- Money module.
- State models.
- Provider interfaces.
- Repository interfaces.
- Supabase repositories.
- Mock providers.
- Application services.
- Error model.

## Phase 4: table/menu experience

- Opaque-token resolution.
- Restaurant theme.
- Menu data.
- Search.
- Category tabs.
- Item rows.
- Item details.
- Polling.
- Menu-only state.
- Bill CTA appearance.

## Phase 5: POS lifecycle

- Mock POS tables/provider.
- Integration endpoint.
- CLI.
- First-order session creation.
- Session updates.
- Session versioning.
- Closure and next-session behavior.

## Phase 6: bill and split

- Bill page.
- Totals.
- Full payment selection.
- Equal split.
- Custom amount.
- Share link.
- Stale bill handling.

## Phase 7: payment reservation

- Atomic reservation.
- Expiration.
- Idempotency.
- Concurrency.
- Payment session APIs.

## Phase 8: Stripe

- Provider adapter.
- PaymentIntent.
- Payment Element.
- Optional Express Checkout.
- Webhook.
- Result polling.
- Success/failure.
- Receipt.

## Phase 9: QR tooling

- Generator CLI.
- Demo QR output.
- Rotation safeguards.
- Documentation.

## Phase 10: testing and quality

- Unit tests.
- Integration tests.
- E2E tests.
- Accessibility review.
- Mobile review.
- Lint.
- Typecheck.
- Build.

## Phase 11: documentation and Git

- README.
- Architecture docs.
- State diagrams.
- Logical commits.
- Push if possible.
- Final implementation report.

---

# 55. Definition of done

The MVP is complete only when all of the following are true.

## Product

- The same permanent table QR supports menu browsing and payment.
- Scanning does not create a dining session.
- A waiter/POS order starts a session.
- Additional orders update that session.
- Menu is read-only.
- Customer orders with the waiter.
- Active bill appears without changing the QR.
- Full payment works.
- Equal split works.
- Custom amount works.
- Tip works.
- Partial payment leaves session open.
- Final payment closes session.
- Next guests do not see the previous bill.
- A later POS check creates a new session.
- Session-specific sharing works or is safely documented if intentionally deferred.

## Architecture

- Sofra is configurable branding.
- Domain code is brand-neutral.
- Supabase is isolated.
- Browser does not access Supabase directly.
- POS is behind an interface.
- Menu is behind an interface.
- Payment is behind an interface.
- Stripe is isolated.
- Payoneer can later be implemented as another provider.
- No customer-facing admin route exists.

## Payments

- Amount is calculated server-side.
- Browser does not choose a trusted final amount.
- Money uses integer minor units.
- JOD and EGP formatting works.
- Payment reservation prevents overpayment.
- Stripe request uses idempotency.
- Webhook signature is verified.
- Duplicate events do not double-apply.
- Client callback alone does not close the bill.
- Tips remain separate.
- Reservation failures release balance.
- Refresh and redirect flows recover safely.

## UI

- Mobile-first down to 360px.
- Original qlub-inspired interaction patterns without copying.
- Restaurant branding is dynamic.
- Menu search works.
- Category tabs work.
- Item details are read-only.
- Loading skeletons exist.
- Sticky bill CTA works.
- Bill page is clear.
- Tip defaults to zero.
- Payment confirmation is server-backed.
- Receipt is server-derived.
- English only.
- No rating screen.
- No false email-receipt claim.

## Security

- Opaque QR token.
- Token hashed in database.
- Service-role key server-only.
- RLS enabled.
- No secrets in repository.
- No raw token logging.
- No client-secret logging.
- No card-data storage.
- No tracking scripts copied from qlub.
- Sensitive endpoints validated and rate limited.
- Customer-token pages no-indexed and not publicly cached.

## Quality

- `npm run lint` passes.
- `npm run typecheck` passes.
- Unit tests pass.
- Integration tests pass where infrastructure is available.
- E2E tests pass.
- `npm run build` passes.
- README is complete.
- Architecture docs exist.
- No unrelated repository work was overwritten.

---

# 56. Final execution behavior

At the beginning of the work, output:

1. Repository assessment.
2. Short implementation plan.
3. Proposed top-level file structure.
4. Confirmed Stripe and Supabase approach.
5. Any unavoidable limitation.

Then proceed immediately.

Do not ask for routine confirmation.

At the end, provide:

1. Summary of what was implemented.
2. Important architectural decisions.
3. Routes created.
4. Database migrations created.
5. Demo tokens/routes and how to test them.
6. Mock POS commands.
7. Stripe setup instructions.
8. Commands executed.
9. Test results.
10. Build result.
11. Git commits created.
12. Push result.
13. Remaining limitations.
14. Important deviations documented in the README.

Be precise and honest.

Do not claim the application is production-approved for live restaurant payments.

Build the strongest test-mode MVP possible within this scope.