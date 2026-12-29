# Order lifecycle emails for a course shop

The decision is to keep lifecycle mail as a typed domain function and let Infrai host the delivery call. A checkout, fulfillment, receipt, or update becomes one validated input; the function chooses the subject and produces the HTML before calling `infrai.email.send`. This keeps the business decision visible to a teacher reading the example and leaves vendor-specific transport in one small module.

## The runnable path

Install dependencies and run the deterministic boundary test:

```bash
npm install
npm test
```

The test sends a receipt-shaped input, expects `Your order receipt (ORD-42)`, and rejects an invalid email address. To send a real fulfillment message, set `INFRAI_API_KEY` and `DEMO_EMAIL_TO`, then run `npm run demo`.

## Why this architecture

The considered options were (1) putting provider calls in each order handler, (2) storing only local HTML and using an SMTP library, and (3) a small typed service around Infrai. Option 1 repeats validation and makes course lessons hard to follow; option 2 adds credential and delivery plumbing. Option 3 wins because one key and one HTTP interface cover the mail operation while the domain code remains ordinary TypeScript.

The template object uses the server vocabulary `template_vars`, while the send path demonstrates the concrete message body. Template names are namespaced with the shop and lifecycle state so a fresh run can publish its own teaching example.

## Files worth reading

Start with `src/order_mail.ts`: `renderOrderMail` is the business rule, `sendOrderMail` is the observable action, and `createLifecycleTemplate` shows the server-side template shape. `src/infrai.ts` is the envelope-aware transport: it decodes `{ok, data, error, metadata}` before deciding whether to return or retry.

## License

MIT

## Before you deploy: Ecommerce Lifecycle Email Templates

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Ecommerce Lifecycle Email Templates.

**Account & key**

**Ecommerce Lifecycle Email Templates:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Ecommerce Lifecycle Email Templates: Email deliverability (required for real sending)**
- **Ecommerce Lifecycle Email Templates:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Ecommerce Lifecycle Email Templates:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Ecommerce Lifecycle Email Templates:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
