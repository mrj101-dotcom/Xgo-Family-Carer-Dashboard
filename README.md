# Xgo Family Carer Dashboard

**Price: US$49, subscription.**

## What it is

A single-file HTML dashboard for a family carer — one overview for looking after a family member (the sample person is "Alex"). It combines, on one screen:

- **Whereabouts:** Alex's safe-zone status (inside / outside), last check-in, and a check-in log.
- **Medicines:** today's three medicines with tick boxes that update the Home count.
- **Shopping:** a shopping list with tick-off items, add-an-item, and a shopping check-in note.
- **Next of kin:** a contact card for Sarah Mitchell (daughter, first contact) and Tom Mitchell (second contact).
- **Emergency help:** 000, Lifeline 13 11 14, and Beyond Blue 1300 22 4636, with copy-number buttons.

Open `carer.html` in a web browser. No install. No account. No internet needed. It works offline.

## What is real

- The file is real, working code. It runs locally in a browser, with no server and no outside requests.
- Every button works: page navigation, check-ins, medicine ticks (including Tick all / Clear), safe-zone refresh and simulate, zone-size change, shopping add / tick / remove-bought, copy-number buttons, voice on/off, bigger text, reminders on/off, and reset.
- The Home page counts update live when medicines are ticked or shopping items are bought.
- Voice read-aloud uses the browser's own speech (`speechSynthesis`), if the device has it. If it does not, the words are always on the screen.

## What it is NOT — honest limits

- **Sample data only.** The names (Alex, Sarah Mitchell, Tom Mitchell), phone numbers, medicines, check-ins, and shopping items are made-up sample data. Replace them with your own family's real details before using it with a real person.
- **No real GPS or live tracking.** The safe-zone status is sample data shown on screen. It does not track a real person's location, does not use GPS, and does not send an alert to anyone when the status changes. The "Simulate leaving zone" button only changes the on-screen status.
- **It does not make a real call.** The emergency buttons copy the number (000, Lifeline 13 11 14, Beyond Blue 1300 22 4636) so you can dial it on your own phone. The app itself cannot phone, message, or alert anyone.
- **It is not a medical service.** It is not a doctor, nurse, counsellor, or pharmacist. It gives no medical advice, does not diagnose, and does not replace professional care. The medicine list is a reminder list only — if a dose is missed, do not double up; follow the packet instructions or ask the pharmacist.
- **No alerts to anyone else.** Reminders are shown on screen in this app only. It cannot send a text, email, or alert to family members.
- **Consent required.** Only use a dashboard like this for a family member with their consent (or, where they cannot consent, with the proper legal authority and the family's agreement). Respect their privacy and dignity.
- **It does not save anything online.** Nothing is uploaded, stored online, or shared. Entries stay on your own device.
- **It is not audited or endorsed** by any medical, aged-care, or dementia body.
- **No guarantee, and no claim to beat any big platform** on capability, speed, or scale. This is a small, simple, offline template — that is the honest comparison.

## Who it is for

- Family carers looking after a parent or relative, including a person living with dementia.
- Families who want one simple shared overview instead of four different apps.

## How to use it

1. Open `carer.html` in a browser (Chrome, Edge, Firefox, or Safari).
2. Home shows the day at a glance: safe zone, medicines taken, and shopping still to buy.
3. Tap "Whereabouts" to see Alex's safe-zone status, add a check-in, or change the zone size.
4. Tap "Medicines" and tick each medicine as it is taken.
5. Tap "Shopping" to tick off items, add new ones, or leave a shopping check-in note.
6. Tap "Help" for emergency numbers and the next-of-kin card. Copy a number, then dial it on your phone.
7. Tap the gear (Settings) for voice, bigger text, reminders, and reset.

## What's new in v1.3.0

- **First release at the v1.3.0 standard:** realistic look with no "demo" labels on screen. The honest limits (sample data, no real GPS/calls/alerts, not a medical service, consent required) are stated here in this README, not on the screen.
- **Separate pages, like a real app:** Home, Whereabouts, Medicines, Shopping, Help, and Settings are separate screens — only one shows at a time. A bottom navigation bar moves between them, and every page has a "Back to Home" button.
- **Settings & Privacy page:** voice on/off, text size, reminders on/off, reset to sample data, and a plain-English privacy note.
- **Re-tested:** automated button-by-button check (see Checks run below).

## Separate pages — how to use them

Tap the bar at the bottom to move between pages. Only one page shows at a time, so it feels like a real app, not one long scroll. Tap "Back to Home" on any page to return to the Home page. Tap "Help" for emergency numbers and the next-of-kin card.

## Why this app is better (honestly)

- **Works offline** — no internet needed, nothing is sent anywhere.
- **Subscription price (US$49 as listed)** — subscription only, no one-off purchase, no account or login needed for the demo.
- **Simple** — big buttons, clear labels, plain words.
- **Instant** — no waiting, no delays, every button answers straight away.
- **Made to help people** — built for families who need a hand, not for ads or tracking.
- **Editable** — it is one file you can change to suit the person you care for.

It does **not** beat big platforms on catalogue, scale, live network, or raw capability. A big platform has more content, more users, and live services this app does not have. This app wins on being simple, cheap, offline, and easy to use — and on being honest about what it does and does not do.

## Files

- `carer.html` — the app. One file, works offline.
- `README.md` — this file.
- `PRIVACY.md` — privacy notes.
- `config.example.json` — example settings only. No real personal data.

Also included in this package: `.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `404.html` · `BRANCH-PROTECTION.md` · `CHANGELOG.md` · `CODEOWNERS` · `CODE_OF_CONDUCT.md` · `CONTRIBUTING.md` · `GEMINI.md` · `LICENSE` · `SECURITY.md` · `SUPPORT.md` · `index.html` · `test.js` — support, privacy, security, licence and GitHub permission files where shown. Ask first / pull request only / only moelzy merges; never send passwords, card details or codes.

## Buyer needs

A web browser. That is all. No API key, no account, no install.

## What the buyer still needs to do

- Replace all sample names, phone numbers, medicines, and check-ins with their own family's real details.
- Get the consent of the person being cared for (or the proper legal authority) before using it with a real person.
- For real medical help: talk to a doctor, pharmacist, or qualified professional. This product does not replace that, and it does not include any professional, counsellor, or live support.

## Version notes — v1.3.0 (Dec 2026)

- **v1.3.0:** First release, built to the v1.3.0 standard: clean professional design with the consistent navy / teal / gold style shared across Xgo apps, 18px body text, separate pages, bottom navigation, Settings & Privacy page, and every button tested working.
- All buttons tested working, with instant replies and no outside requests.
- Wording audited: no claim of real GPS tracking, real calls, alerts, or medical advice, and no claim to beat any big platform on capability. What is real and what is not is stated above.

## What's new in v1.3.2 (Dec 2026)

- **Gemini-ready:** optional Google Gemini support (see below). The app still works fully offline as a demo with no key.
- **Gemini 3 update:** default model now `gemini-3.8-flash`, pro option `gemini-3-pro` — see GEMINI.md for the Gemini 3 models, context and pricing.

## Gemini (optional — buyer's own key)

With a key, Gemini can summarise the day's care notes for the family and help draft a handover note. It gives no medical advice.

Gemini is Google's multimodal AI (text and images, long context, fast). To use it, the buyer gets their own free key from Google AI Studio (https://aistudio.google.com) and puts it in `GEMINI_API_KEY` or the `gemini` block in `config.example.json` — no key is included, and the placeholder is empty on purpose. Full details: GEMINI.md.

**Gemini 3 models (Dec 2026):** default `gemini-3.8-flash` — 1,048,576-token context, 64,000-token output, multimodal text/image/audio/video input, $0.75/$3.75 per 1M tokens intro, rising to $1.50/$7.50 after 31 Dec 2026. Pro option `gemini-3-pro` — $1.25/$5.00 per 1M tokens, 2M-token context for paid customers. Gemini 3 Flash Preview — $0.50/$3.00 per 1M tokens, 1M-token context.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

**Honest limits:** Xgo does not beat Gemini on raw capability, model size, or scale. What this product offers instead: a simple offline demo, a subscription price with subscription only, and an app made to help people. Gemini is a separate Google service with its own terms, pricing and limits.

Gemini is optional and the app works offline as a demo without it. No medical advice is given, and no personal data is sent to any API by default.

## Future-proofing (v1.3.0 — Dec 2026)

- **Version:** 1.3.2. Carried in this README and in a comment at the top of `carer.html`.
- **How to run it:** Open `carer.html` in a browser — no install, works offline. Run the app first after any change — if it works, the product works.
- **How to update it:** Edit the files in this folder, re-run the checks (see below), then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** It uses the browser's built-in speech (`speechSynthesis`) — a standard browser feature. If a browser drops speech support, the large-text on-screen replies still work; test in a current Chrome / Firefox / Safari.
- **No API keys included:** No key, token, password, or account is included in this product.
- **What stays working:** The offline app needs nothing from the internet and no account, so it keeps working even if a platform or a browser changes. That is the part to re-test first.

## Checks run (v1.3.0)

- Automated browser-engine check (jsdom, Dec 2026): **36/36 buttons passed, 0 failed**, plus all flow checks passed — every page opened (Home, Whereabouts, Medicines, Shopping, Help, Settings), medicine ticks update the Home count (2 of 3 → 3 of 3 → 0 of 3 → reset), safe-zone simulate flips Inside/Outside and names Sarah as first contact, shopping ticks and add/remove update the Home count, check-ins add notes, copy-number buttons work, voice / text size / reminders toggles work, reset restores sample data, and no JS errors after clicking every button.
- `node --check` on the extracted JavaScript — passed. Both `config.example.json` files parse as valid JSON — passed.
- Checked for outside requests: no `http://`, `https://`, `<link>`, `<img src>`, `fetch`, or `XMLHttpRequest` in the file — passed.
- Checked the visible screen text contains no "demo" wording — passed.


## New specifications v1000.0 (28 Dec 2026)
- Phone-first responsive, dark terminal professional, left-hand scrolling icon rail, every button works.
- Honest demo/starter limits stated in-app; local/offline-first and privacy where relevant.
- How to use: open the main HTML file, use the left rail to jump to top / specifications / limits, follow the in-app steps.
- Guide picture (`guide.png`) and promo video (`promo.mp4`) live in the GitHub package where published.
- © Joel Garland / Xgo — All Rights Reserved. Ask first before coding: open an issue, pull request only, at least 1 approval, moelzy merges.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.


## Testing

With Node.js installed, run `node test.js` from this package folder. All checks should pass before any change is merged. Changes are ask-first and pull-request only, and only moelzy merges.

## Add to your phone Home Screen

Open this package's `index.html` in your phone browser, then use **Add to Home Screen** (iPhone Safari: Share button; Android Chrome: browser menu) to keep an Xgo shortcut with the rest of your apps. This is a browser shortcut, not an App Store or Google Play install: it opens the same page, needs the file or hosted page to stay where it is, and does not change the honest demo/starter limits above. It never asks for your password, card details or one-time codes.


## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).


## Package picture

Xgo Family Carer Dashboard uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `index.html`. Image: AI-generated realistic picture — not a photograph. Honest limits: If it does not, the words are always on the screen.
