# Beacon Media: VSL Funnel (light theme)

A separate funnel from the dark-theme pages in `/pages`. White background, black type, green emphasis. Each file stands alone and gets pasted into GoHighLevel as Custom HTML.

| File | Who sees it |
|---|---|
| `apply.html` | Everyone. Eyebrow, headline, subheadline, VSL, and the built-in application form. |
| `call-booking.html` | Applicants who qualify. Calendly calendar, with their name and email filled in. |
| `confirmation.html` | People who just booked a call. Pre-call video. |
| `resources.html` | Applicants who don't qualify. |

## How the flow works

```
Apply page: watch VSL, then fill out the application (7 short screens, contact details last)
   │  on submit, the answers are POSTed to a GHL Inbound Webhook
   ├── qualified (running paid ads) → Call booking page: Calendly calendar
   │       └── books a call → Confirmation page: pre-call video
   └── not running paid ads         → Resources page
```

The call booking page watches for Calendly's "booked" signal and sends the person to the confirmation page on its own. You don't need to set a redirect inside Calendly, and it works on any Calendly plan.

Name and email are carried from the form to the call booking page in the browser tab (sessionStorage), not in the URL. This needs all funnel pages on the same domain, e.g. all under `beaconmedia.online`.

**Calendly bookings don't go into GHL by themselves.** Connect them with GHL's Calendly integration or Zapier if you want booked calls tagged in GHL.

The qualify/disqualify decision happens in the browser, so the redirect is instant. The result is also sent to GHL as `qualified: yes/no`, so your workflow can tag, assign and follow up.

## Setup (about 15 minutes)

### 1. Publish the Confirmation, Resources and Call Booking pages
In a GHL funnel, create a step for each page. On each one, turn off the default header, footer and theme, add a **Custom Code / HTML** element, paste the full file, publish, and copy the live URL.

Page names and paths: `/apply`, `/call-booking`, `/resources`, `/confirmation`.

Order matters: publish the confirmation page first, paste its URL into `BM_CONFIRMATION_URL` at the bottom of `call-booking.html`, then publish the call booking page.

### 2. Create the GHL webhook workflow
1. **Automation → Workflows → Create Workflow → Start from scratch.**
2. Trigger: **Inbound Webhook**. Copy the webhook URL.
3. Paste that URL into `BM_CONFIG.webhookUrl` in `apply.html` (step 4 below), then submit one test application so GHL can see sample data. Back in the trigger, click **Fetch Sample Requests** and select it.
4. Add a **Create/Update Contact** action and map the fields (see the table below). Map custom fields for the qualification answers. Create them first under Settings → Custom Fields.
5. Add an **If/Else** on `qualified` (`yes` / `no`) and tag, notify, or add to a pipeline.
6. Publish the workflow.

### 3. Publish the Apply page
Same steps as in step 1, after the edits in step 4.

### 4. Edit `apply.html`
At the bottom of the file:

```js
var BM_CONFIG = {
  webhookUrl:   'GHL_INBOUND_WEBHOOK_URL',   // from step 2
  bookingUrl:   'CALL_BOOKING_PAGE_URL',          // from step 1
  resourcesUrl: 'RESOURCES_PAGE_URL'         // from step 1
};
```

Also replace `WISTIA_MEDIA_ID` (2 places in the VSL embed) and every `[PLACEHOLDER ...]`.

## Add-to-calendar buttons (confirmation page)

The confirmation page has Google Calendar, Apple Calendar (.ics, also works in desktop Outlook), Outlook.com and Office 365 buttons. They need the booked time, which Calendly only shares if you turn on its redirect. That's a paid Calendly feature (Standard plan and up):

1. Calendly → your event type → **Booking page options** (in some versions: **Confirmation page**).
2. Choose **Redirect to an external site** and paste your confirmation page URL (`.../confirmation`).
3. Tick **Pass event details to your redirected page**.

With that on, Calendly sends people to the confirmation page with the time in the URL, and the buttons appear with the date and time in the visitor's own time zone. Without it, the call booking page still redirects on its own (after about 2.5 seconds), the buttons stay hidden, and the page tells people to accept the invite Calendly emailed them.

## Fields sent to GHL

| Key | Example |
|---|---|
| `first_name`, `last_name`, `full_name` | Jane / Smith / Jane Smith |
| `email` | jane@acme.com |
| `phone` | +15551234567 (US numbers converted to E.164 format) |
| `industry` | Home services (same key and options as the Bottleneck Analysis, so both fill `contact.industry`) |
| `decision_maker` | Yes, I'm the owner |
| `monthly_revenue_goal` | $50K – $100K / month (create a "Monthly Revenue Goal" custom field in GHL to map it to) |
| `avg_client_value` | $3,000 – $10,000 |
| `monthly_ad_spend` | $20K – $50K / month |
| `best_campaign_roas` | 2x – 3x |
| `qualified` | `yes` / `no` |
| `funnel`, `source_page`, `submitted_at` | for reporting |
| `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, `fbclid`, `gclid` | passed through from the ad URL when present |

## Changing the questions or the qualification rules

Everything lives in `BM_STEPS` in `apply.html`. Each object is one screen. To make an answer disqualifying, add `disqualify: true` to that option:

```js
{ label: 'Under $500K', disqualify: true },
```

Default rule: only someone not running paid ads at all sends the applicant to the Resources page. If you add a question, add a matching custom field in GHL. The `name` value is the key GHL receives.

## Built in
- One question per screen, a progress bar, Back button, and keyboard shortcuts (Enter, or A–E on choice questions)
- Checks for a valid email and a 10-digit phone number
- Honeypot spam trap
- Contact details are asked last, so nothing reaches GHL until the person finishes. Someone who quits halfway isn't captured; that's the tradeoff for a lower-friction start.
- If GHL is slow, the redirect still happens after 4 seconds at most, so nobody gets stuck on a spinner
