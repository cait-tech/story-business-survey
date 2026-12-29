# The Story Business — Author Identity Discovery Survey

Interactive, multi-step web survey styled with **The Story Business** Publisher's Seal branding (**Oxblood Plum `#5C2434`**, **Warm Paper Cream `#FAF5EC`**, **Honey Gold `#D4A14E`**, **Deep Walnut `#2A2022`**).

## Live URL
Once published via GitHub Pages:
`https://cait-tech.github.io/story-business-survey/`

## Personalised Client Links (URL Parameters)
You can customise the recipient email and welcome banner per client without editing any code:

- `?client=Richard%20Evans` — displays a personalised welcome banner and pre-fills the Author Name field.
- `?to=yourname@yourdomain.com` — overrides the default recipient email (`hello@thestorybusiness.au`) on the **Email Snapshot to Cait** button.
- `?step=0` through `?step=8` — opens directly on a specific step.

**Example:**
```text
https://cait-tech.github.io/story-business-survey/?client=Richard%20Evans&to=hello@thestorybusiness.au
```

## Changing the Default Email Permanently
Open `index.html` and edit line 552:
```js
const DEFAULT_RECIPIENT_EMAIL = "hello@thestorybusiness.au";
```

## Embedding on `thestorybusiness.au`
```html
<iframe
  src="https://cait-tech.github.io/story-business-survey/"
  title="Author Identity Discovery Survey — The Story Business"
  style="width:100%; min-height:920px; border:0; border-radius:12px;"
  loading="lazy">
</iframe>
```

## How Responses Are Delivered
All answers auto-save privately in the client's browser (`localStorage`). No third-party backend or database stores client data. On the final step (**Review & Send**), clients can:
1. **Print / Save Branded PDF** (clean A4 summary with all answers + One-Page Snapshot)
2. **Download Full Summary (.md)** (ready to drop into your client folder alongside the Consultant Scoring & Debrief Guide)
3. **Email Snapshot to Cait** (pre-filled `mailto:` draft)
4. **Copy Full Summary** (one-click clipboard export)
