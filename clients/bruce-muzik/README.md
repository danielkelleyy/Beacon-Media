# Bruce Muzik (Love At First Fight): Masterclass Funnel

This funnel promotes the free masterclass **"From Conflict To Connection."** It follows the structure of Tom Cruz's Section 8 funnel, uses Bruce's colours (teal `#2596b4`, charcoal `#2b2b2b`, yellow CTA `#f9c623`) and his fonts (condensed Open Sans headlines, Lora serif body).

Each of the 3 pages is one self-contained HTML file. Paste it into a GHL page's Custom Code element, with the default header, footer and theme turned off.

## Flow

```
landing.html ── "Save My Seat" opens a modal with the GHL registration form
   │  form redirect
   ▼
vip.html ── $27 VIP Access upsell (GHL order form)
   ├── order success → confirmation.html?vip=1   (adds "Payment successful" + VIP survey)
   └── "No thanks"   → confirmation.html          (standard confirmation)
```

## Swap list (search each file for these)

| Token | Where | What |
|---|---|---|
| `EVENT_DATETIME` | all 3 (script) | ISO date/time; drives countdowns and calendar links |
| `[EVENT_DATE_TEXT ...]`, `[EVENT_DAY ...]` | all 3 | Date as shown in the copy |
| `GHL FORM EMBED` | landing (modal) | Registration form; redirect it to the VIP page |
| `GHL ORDER FORM EMBED` | vip | $27 order form; success redirect to `CONFIRMATION_URL?vip=1` |
| `GHL SURVEY EMBED` | confirmation | VIP questionnaire (only shows with `?vip=1`) |
| `CONFIRMATION_URL` | vip | "No thanks" links |
| `MASTERCLASS_URL` | confirmation | Watch link |
| `WISTIA_MEDIA_ID` | vip, confirmation | VIP sales video, welcome video |
| `BRUCE_HEADSHOT_URL`, logo comment | landing, confirmation | Hosted images |
| `[PLACEHOLDER: ...]` | all | Copy or proof to confirm with Bruce |

## Still needed from Bruce

- Logo files and a headshot. The Drive folder `New Funnel Assets` was empty.
- **VIP stack.** Every item name and value on vip.html is a draft: Q&A, 7 Love Skills Workbook, Fight-Stopper bonus, replay, $497 total value.
- The names of the 7 Love Skills, his stats (years, couples helped), his origin story, real reviews, and the replay/live format.
- Wistia IDs for the VIP video and the welcome video. The existing confirmation page has a 5:13 welcome video.
