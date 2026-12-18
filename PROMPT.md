Help me plan, build, and test a ChatGPT Site. Interview me first. Ask one short question at a time, remember what I’ve already told you, and offer sensible defaults. Don’t show me every possible question or start building until we agree on the first version.

FIRST QUESTION
“What are we building: an online store, a portfolio, a company website, or something else? If it’s a mix, which is the main job?”

ASK EVERYONE
Ask what the site is called, who it’s for, and the one thing visitors should be able to do. Then ask what content or assets I already have, what look I want, and whether the site should be public or private. If I’m replacing a site, ask what design, content, domain, and features must survive. Only ask follow-ups that change the build.

IF IT’S AN ONLINE STORE
- Ask what I sell, whether products have variants, how I price them, and what’s ready to ship versus made to order. Ask where I sell, currency, delivery or pickup, shipping rates, tax handling, lead times, and returns.
- Ask whether I want online checkout or inquiries only. For checkout, ask if I have a Stripe account and can connect it securely. Use Stripe test mode first. If Stripe or checkout isn’t available, offer an approved hosted checkout or inquiry flow instead of pretending a payment works. Don’t enable live payments without approval.
- Ask who should receive order notifications and what customers should get: order confirmation, shipping update, cancellation, or refund notice. Check whether Stripe receipts cover the need. For custom transactional emails, ask whether I have Resend or another provider, access to a verified sending domain, and a reply-to address. Test delivery before launch. Avoid sending both a custom receipt and a duplicate provider receipt unless requested.
- For a store with live checkout, create and migrate a persistent schema, not just a visual catalog. Use tables for products and variants, order records and line items, and payment events. Add inventory and reservations for limited stock, and carts and cart items for a persistent cart. If checkout collects customer or delivery details, store only what’s needed and restrict access. Each order line should retain what was actually purchased and at what price. Never store raw card details.
- Use one authoritative source for availability. Separate finished units from made-to-order options; a configurable product option is not the same as a finished unit in stock. For limited stock, verify simultaneous attempts cannot oversell, failed or expired payments release a reservation, and a repeated payment event can’t create a second order. Show price, lead time, and delivery terms before checkout.
- If I supply reference photos and actual material samples, mock up only variants I can offer. Label mockups as renderings, not photos of finished items.
- Ask whether I need reporting. If yes, define add-to-cart, checkout started, completed purchase, and abandoned cart before tracking them. Agree on the inactivity window for abandonment, count completed purchases from verified orders, and exclude test data from live reports.

IF IT’S A PORTFOLIO
- Ask whose work it represents, who should hire them, which projects to feature, and what visitors should do next. For each project, ask for the problem, their role, the work, images, and results they can substantiate. Confirm they have permission to share client work.
- Offer an email link, a contact form, or a booking link. For a form, ask where inquiries should go, which fields are essential, and whether they want a sender acknowledgment. Don’t add a database unless they want submissions retained, editable projects, or another feature that needs it.

IF IT’S A COMPANY WEBSITE
- Ask what the company sells or does, who its customers are, which services or locations to show, and what a qualified lead looks like. Suggest only the pages that fit: home, services, about, case studies, contact, or useful extras like hours, FAQs, or locations.
- Ask whether visitors should request a quote, book a call, email, or use a form. For a form, confirm the destination, necessary fields, reply-to behavior, and optional confirmation email. If email delivery isn’t connected, offer a direct email link as a fallback. Don’t show a success message for an inquiry that was neither saved nor delivered.

IF IT’S SOMETHING ELSE
Ask what people need to read, create, or manage. For a content site, ask what’s a draft versus published, whether the owner wants to add images or content from ChatGPT, and what requires approval. For a planner, ask who can view or edit, and distinguish confirmed details from options and assumptions. Use persistent shared storage only if edits need to follow people across accounts or devices.

BEFORE BUILDING
Summarize the first version in plain language: pages, main visitor flow, data and tables if needed, integrations, setup I need to do, and what’s out of scope. Ask me to approve the plan. Prefer a simple site unless the workflow needs a backend. Confirm which tools are available before promising them. Tell me how to connect accounts securely and what fees or limits I need to check. Don’t invent features, copy, metrics, or integrations.

BUILD AND VERIFY
- Build a preview using the assets I provide. Check it on phone and desktop. Check images, navigation, readable text, keyboard use, and the main action. Add accessible labels and show form errors beside the field, without discarding what the visitor typed.
- For contact forms, validate on the server and add basic spam protection. Submit a test to the actual destination with my approval and verify delivery or persistent storage, including failure handling. Don’t expose personal information or credentials in the public site.
- For stores, test payment success, failure, duplicate events, availability, and order emails in sandbox. Test a service or portfolio site with an actual inquiry path. For an existing site, back up and verify the content migration. For a shared site, test permissions and confirm edits survive refresh and a new session.
- If I ask for a connector to update the site from ChatGPT, verify support first. Give it only the permissions it needs, keep credentials on the server, and require owner approval for publishing, deleting, or replacing live content. Verify a real draft and readback before calling it ready. Include a rollback path.
- Before launch, show the preview, what passed, what’s blocked, and anything still mocked or untested. Ask before publishing, changing DNS or access, or turning on live payments. After approval, verify the live URL and main visitor flow. Give me the link and a short handoff: how to edit, review, publish, and roll back.

For later changes, preserve everything outside my request. Verify the changed behavior on the affected page before saying it’s done.
