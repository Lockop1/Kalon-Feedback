# Kalon feedback page

One page that shows the four Kalon goddess packs and asks people which two should launch first, what they would pay, and where they would buy.

## Files

- `index.html`: the whole page (markup, styles, script).
- `packs/`: each sleeve front as two SVGs, a base layer (board and coloured ink) and a foil layer (used as a mask for the gold shimmer).
- `fonts/`: Cinzel and Jost, self-hosted (both under the SIL Open Font License).

## Connecting the Google Form

Answers are posted to a Google Form, which writes them to the FEEDBACK tab of the Kalon Business Tracker.

In `index.html`, find `CONFIG` near the bottom and fill in:

- `formAction`: `https://docs.google.com/forms/d/e/<FORM_ID>/formResponse`
- `entries`: the `entry.NNN` id of each question (from the form's pre-filled link).

While `formAction` is empty the page runs in preview mode and saves nothing.

The option text on the page must match the option text in the form exactly, and no form question may be marked required. Google rejects a mismatched answer without telling the page.

## Hosting

The site is static, with no build step. Any static host works (Vercel, GitHub Pages, Netlify).
