# Kalon feedback page

One page that shows the four Kalon goddess packs and asks people which two should launch first, what they would pay, and where they would buy.

## Files

- `index.html`: the whole page (markup, styles, script).
- `packs/`: each sleeve front as two SVGs, a base layer (board and coloured ink) and a foil layer (used as a mask for the gold shimmer).
- `preview.jpg`: the image shown when the link is shared (set in the `og:image` tag, which uses the live address).
- `fonts/`: Cinzel and Jost, self-hosted (both under the SIL Open Font License).

## Google Form connection

Answers are posted to the "Kalon Feedback" Google Form, which writes them to the FEEDBACK tab of the Kalon Business Tracker.

The connection lives in `CONFIG` near the bottom of `index.html`: `formAction` is the form's `formResponse` address and `entries` holds the `entry.NNN` id of each question. Set `formAction` to `""` to run the page in preview mode, which saves nothing.

The option text on the page must match the option text in the form exactly, and no form question may be marked required. Google rejects a mismatched answer without telling the page, so after editing either side, send one test answer and check that it reaches the FEEDBACK tab.

## Hosting

The site is static, with no build step. Any static host works (Vercel, GitHub Pages, Netlify).
