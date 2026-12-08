# Beacon Media: VSL Funnel (light theme)

A separate funnel from the dark-theme pages in `/pages`. White background, black type, green emphasis. Each file stands alone and gets pasted into GoHighLevel as Custom HTML.

| File | Who sees it |
|---|---|
| `landing.html` | Everyone. Eyebrow, headline, subheadline, VSL, and the built-in application form. |
| `confirmation.html` | Applicants who qualify. |
| `resources.html` | Applicants who don't qualify. |

## How the flow works

```
Landing page: watch VSL, then fill out the application (8 short screens)
   │  on submit, the answers are POSTed to a GHL Inbound Webhook
   ├── every answer passes   → Confirmation page (?first_name=... adds a personal greeting)
   └── any answer disqualifies → Resources page
```

The qualify/disqualify decision happens in the browser, so the redirect is instant. The result is also sent to GHL as `qualified: yes/no`, so your workflow can tag, assign and follow up.

## Setup (about 15 minutes)

### 1. Publish the Confirmation and Resources pages
In a GHL funnel, create two steps. On each one, turn off the default header, footer and theme, add a **Custom Code / HTML** element, paste the full file, publish, and copy the live URL.

### 2. Create the GHL webhook workflow
1. **Automation → Workflows → Create Workflow → Start from scratch.**
2. Trigger: **Inbound Webhook**. Copy the webhook URL.
3. Paste that URL into `BM_CONFIG.webhookUrl` in `landing.html` (step 4 below), then submit one test application so GHL can see sample data. Back in the trigger, click **Fetch Sample Requests** and select it.
4. Add a **Create/Update Contact** action and map the fields (see the table below). Map custom fields for the qualification answers. Create them first under Settings → Custom Fields.
5. Add an **If/Else** on `application_status`:
   - `partial`: the person gave contact details but didn't finish. Tag `vsl-app-abandoned`, and optionally start a follow-up after a delay.
   - `complete`: branch again on `qualified` (`yes` / `no`) and tag, notify, or add to a pipeline.
6. Publish the workflow.

### 3. Publish the Landing page
Same steps as in step 1, after the edits in step 4.

### 4. Edit `landing.html`
At the bottom of the file:

```js
var BM_CONFIG = {
  webhookUrl:   'GHL_INBOUND_WEBHOOK_URL',   // from step 2
  qualifiedUrl: 'CONFIRMATION_PAGE_URL',     // from step 1
  resourcesUrl: 'RESOURCES_PAGE_URL',        // from step 1
  sendPartial:  true                          // capture abandoned applications
};
```

Also replace `WISTIA_MEDIA_ID` (2 places in the VSL embed) and every `[PLACEHOLDER ...]`.

## Fields sent to GHL

| Key | Example |
|---|---|
| `first_name`, `last_name`, `full_name` | Jane / Smith / Jane Smith |
| `email` | jane@acme.com |
| `phone` | +15551234567 (US numbers converted to E.164 format) |
| `company_name`, `website` | Acme Co / acme.com |
| `industry` | Home services (same key and options as the Bottleneck Analysis, so both fill `contact.industry`) |
| `decision_maker` | Yes, I'm the owner |
| `revenue_goal_6mo` | $250K – $500K (same key and options as the Bottleneck Analysis; map to `contact.6month_revenue_goal`) |
| `avg_client_value` | $3,000 – $10,000 |
| `monthly_ad_spend` | $20K – $50K / month |
| `best_campaign_roas` | 2x – 3x |
| `application_status` | `partial` or `complete` |
| `qualified` | `yes` / `no` (only on `complete`) |
| `funnel`, `source_page`, `submitted_at` | for reporting |
| `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, `fbclid`, `gclid` | passed through from the ad URL when present |

## Changing the questions or the qualification rules

Everything lives in `BM_STEPS` in `landing.html`. Each object is one screen. To make an answer disqualifying, add `disqualify: true` to that option:

```js
{ label: 'Under $500K', disqualify: true },
```

Default rules: not running paid ads, or ad spend under $5K a month, sends the applicant to the Resources page. If you add a question, add a matching custom field in GHL. The `name` value is the key GHL receives.

## Built in
- One question per screen, a progress bar, Back button, and keyboard shortcuts (Enter, or A–E on choice questions)
- Checks for a valid email and a 10-digit phone number
- Honeypot spam trap
- Abandoned-application capture (`sendPartial`)
- If GHL is slow, the redirect still happens after 4 seconds at most, so nobody gets stuck on a spinner
