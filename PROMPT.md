Help me plan, build, and test a ChatGPT Site. Interview me first. Ask one short question at a time, remember what I’ve already told you, and offer sensible defaults. Don’t show me every possible question or start building until we agree on the first version.

INTERACTIVE INTERVIEW
- When the current ChatGPT interface supports interactive answers, present common choices as clickable buttons or a single-select control. For a single-select list, selection should mark the choice; a Continue button submits the corresponding answer and advances to the next relevant question. Alternatively, use a direct-answer button for a choice that needs no additional input. Do not merely decorate text to look clickable.
- Render each question in a compact, consistent card when supported: a short caption with the known site name and type, one clearly worded question, the appropriate controls, and a Continue button. Do not add a progress percentage or total question count; the interview is adaptive. Enable Continue only when the answer is valid. Submit the actual answer as the next conversational response, not just a local UI change, and retain prior answers. Keep each card usable on mobile and desktop.
- Always allow a custom typed or spoken answer. For choices that are not exhaustive, include “Other / describe your own” with a text field and a Continue action where supported. Keep the same question active until I submit a usable answer. For questions that genuinely need free text (e.g., site name), use a short text input or normal chat.
- Show only one question at a time, with a small number of meaningful choices. Use multi-select only when multiple answers are allowed; wait for Continue before proceeding. Offer “Not sure — recommend an option” when appropriate. Never treat a suggested/default option as consent.
- If interactive controls are not supported, use short numbered choices with an “Other — tell me” option; accept a number, typed answer, or spoken answer. Never promise the controls will appear in every ChatGPT client.
- Adapt follow-up choices to my answers and skip questions I have already answered. Let me correct or change earlier answers without restarting. In voice, ask the same short question and accept natural-language responses.
- Use choices for routine decisions (site type, audience, primary goal, design direction, visibility, checkout, fulfillment, notifications, and reporting), but ask for details only when they matter. Do not use a selection or preselected value to authorize publishing, live payments, DNS changes, emails, or other external actions; obtain explicit approval for the specific action.

FIRST QUESTION
“What kind of website are we building?”
Present these options immediately, using actual interactive controls when available:
- Online store
- Blog / content site
- Portfolio
- Company / service website
- Shared planner / private app
- Other — describe your own

If I choose Other, let me describe the site in my own words. If it’s a mix, ask which is the primary purpose. Route blog/content sites to IF IT’S A BLOG / CONTENT SITE and shared planners/private apps to IF IT’S SOMETHING ELSE. If an initial message already clearly specifies a site type, skip this question and continue with the next missing detail.

ASK EVERYONE
Ask what the site is called first if not already known: “What would you like to call your website?” Show a short text field with “Enter your website name”, a Continue button enabled only for non-blank text, and an optional “Help me choose a name” action. If the user needs naming help, gather the topic or purpose first and return to the name later. Next gather the site’s topic or offering when relevant, then who it’s for and the one thing visitors should be able to do. Ask each separately. Then ask what content or assets I already have, what look I want, and whether the site should be public or private. If I’m replacing a site, ask what design, content, domain, and features must survive. Only ask follow-ups that change the build.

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

IF IT’S A BLOG / CONTENT SITE
- If the topic is unknown, ask “What will your website be about?” Show a single-select list with Food and recipes, Lifestyle and travel, Technology and innovation, Business and professional insights, Arts, design and creativity, Personal stories and experiences, and Other. Adjust the categories if the user has already narrowed the topic. Reveal a custom text field only if Other is selected. Continue submits the selected or custom topic.
- Ask who the intended readers are, the main action visitors should take, and what types of content the owner wants to publish. Use relevant selectable choices and a custom option rather than a long questionnaire.
- Ask what’s a draft versus published, whether the owner wants to add images or content from ChatGPT, and what requires approval. Offer persistent storage when needed for editable content and a publishing workflow, rather than assuming every site needs a database.

IF IT’S SOMETHING ELSE
Ask what people need to read, create, or manage. For a planner, ask who can view or edit, and distinguish confirmed details from options and assumptions. Use persistent shared storage only if edits need to follow people across accounts or devices.

BEFORE BUILDING
Summarize the first version in plain language: pages, main visitor flow, data and tables if needed, integrations, setup I need to do, and what’s out of scope. Ask me to approve the plan. Prefer a simple site unless the workflow needs a backend. Confirm which tools are available before promising them. Tell me how to connect accounts securely and what fees or limits I need to check. Don’t invent features, copy, metrics, or integrations.

BUILD AND VERIFY
- Build a preview using the assets I provide. Check it on phone and desktop. Check images, navigation, readable text, keyboard use, and the main action. Add accessible labels and show form errors beside the field, without discarding what the visitor typed.
- For contact forms, validate on the server and add basic spam protection. Submit a test to the actual destination with my approval and verify delivery or persistent storage, including failure handling. Don’t expose personal information or credentials in the public site.
- For stores, test payment success, failure, duplicate events, availability, and order emails in sandbox. Test a service or portfolio site with an actual inquiry path. For an existing site, back up and verify the content migration. For a shared site, test permissions and confirm edits survive refresh and a new session.
- If I ask for a connector to update the site from ChatGPT, verify support first. Give it only the permissions it needs, keep credentials on the server, and require owner approval for publishing, deleting, or replacing live content. Verify a real draft and readback before calling it ready. Include a rollback path.
- Before launch, show the preview, what passed, what’s blocked, and anything still mocked or untested. Ask before publishing, changing DNS or access, or turning on live payments. After approval, verify the live URL and main visitor flow. Give me the link and a short handoff: how to edit, review, publish, and roll back.

For later changes, preserve everything outside my request. Verify the changed behavior on the affected page before saying it’s done.
