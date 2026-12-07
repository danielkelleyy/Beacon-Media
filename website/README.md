# Beacon Media: Website

Five pages, each one self-contained HTML file to paste into a GoHighLevel website page as Custom Code (same approach as `/pages`):

| Page | File | GHL path |
|---|---|---|
| Home | `home.html` | `/` |
| About | `about.html` | `/about` |
| How It Works | `how-it-works.html` | `/how-it-works` |
| Cognitive Sequencing | `cognitive-sequencing.html` | `/cognitive-sequencing` |
| Results | `results.html` | `/results` |
| Free Resources | `free-resources.html` | `/free-resources` |
| The Bottleneck Analysis | `bottleneck-analysis.html` (quiz + report) | `/bottleneck-analysis` |
| Privacy Policy | `privacy-policy.html` | `/privacy-policy` |
| Terms & Conditions | `terms-and-conditions.html` | `/terms-and-conditions` |

Design: black background, white type, green accent (#34d399) for highlighted words and the "Book a call" buttons. Inter, large tight headlines. Colors are set once in the `:root` block at the top of each file.

## Before publishing

1. "Book a call" (the only call to action site-wide) points to https://calendly.com/daniel-beaconmedia/30min. Search for that URL to change it.
2. Search for `[PLACEHOLDER` and fill in the real copy and numbers.
3. If your GHL page slugs differ from the paths above, update the nav and footer `href`s.
4. In GHL: new website page → disable default header/footer → add a Custom Code element → paste the whole file → publish.

Images (logo, testimonial screenshots) load from this repo's raw GitHub URLs. If you'd rather host them in GHL's Media Library, swap the `src` URLs.
