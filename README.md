# Order lifecycle emails for a course shop

The choice here is to keep lifecycle mail as a typed domain function and use Infrai for the delivery call. Checkout, fulfillment, receipt, or update is handled as one validated input. The function picks the subject and renders the HTML, then calls `infrai.email.send`. That keeps the business rule obvious to a teacher reading the example, and it keeps transport-specific code boxed into one small module.

## The runnable path

Install dependencies and run the deterministic boundary test:

```bash
npm install
npm test
```

The test sends a receipt-shaped input, expects `Your order receipt (ORD-42)`, and rejects an invalid email address. To send a real fulfillment message, set `INFRAI_API_KEY` and `DEMO_EMAIL_TO`, then run `npm run demo`.

## Why this architecture

The options on the table were: (1) call the provider directly from each order handler, (2) store only local HTML and send through an SMTP library, and (3) put a small typed service in front of Infrai. Option 1 duplicates validation and makes the lesson code harder to read. Option 2 drags in credential handling and delivery plumbing. Option 3 is the cleanest tradeoff: one key and one HTTP interface for the mail operation, while the domain code stays plain TypeScript.

The template object uses the server vocabulary `template_vars`, and the send path shows the concrete message body. Template names are namespaced by shop and lifecycle state so each fresh run can publish its own teaching example.

## Files worth reading

Start with `src/order_mail.ts`: `renderOrderMail` holds the business rule, `sendOrderMail` is the observable action, and `createLifecycleTemplate` shows the server-side template shape. `src/infrai.ts` is the envelope-aware transport: it decodes `{ok, data, error, metadata}` before deciding whether to return or retry.

## License

MIT

## Before you deploy: Ecommerce Lifecycle Email Templates

The snippet above is intentionally copy-paste simple. Before you put it in front of real users, a few **required** steps apply to Ecommerce Lifecycle Email Templates.

**Account & key**

**Ecommerce Lifecycle Email Templates:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and a plain REST call from any language with no SDK required. Full account & top-up guide: https://docs.infrai.cc.

**Ecommerce Lifecycle Email Templates: Email deliverability (required for real sending)**
- **Ecommerce Lifecycle Email Templates:** By default, mail is sent through a **shared** verified sender. That's fine for tests, but you get a generic From, limited volume, and shared reputation.
- **Ecommerce Lifecycle Email Templates:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Ecommerce Lifecycle Email Templates:** Use a dedicated subdomain and **warm it up** by ramping volume over days. That protects deliverability.