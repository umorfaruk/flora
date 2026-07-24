# Flora & Jemis — fundraising page

## Files

| File | What it's for |
|---|---|
| `index.html` | The page itself |
| `flora-photo.jpg` | Photo used on the page — keep this filename |
| `flora-link-preview.jpg` | Thumbnail WhatsApp shows when the link is pasted — keep this filename |
| `flora-whatsapp-card.jpg` | Square image to post directly in WhatsApp groups (not needed by the site) |

## Publish it

1. Create a new **public** repository on GitHub, e.g. `flora`.
2. Upload `index.html`, `flora-photo.jpg` and `flora-link-preview.jpg` to the root of the repo.
3. Go to **Settings → Pages**, set Source to `Deploy from a branch`, branch `main`, folder `/ (root)`, Save.
4. Wait 1–2 minutes. Your link will be `https://YOUR-USERNAME.github.io/flora/`.

## Edit before publishing

Open `index.html` and search for `EDIT ME`. There are three places:

- **The share URL** — near the top, replace both `https://YOUR-USERNAME.github.io/flora/` lines with your real address. Without this the WhatsApp link preview will not show the image.
- **Donation details** — the "How to give" section: GoFundMe or other link, mobile money number, bank details. Delete any channel you are not using.
- **Contact email** — appears twice (medical note and footer).

## Sharing on WhatsApp

Post `flora-whatsapp-card.jpg` as an image, then paste the link underneath. Suggested caption:

> Flora cleans the offices at the UN Mission in Juba. After nine years of waiting, she and her husband have been referred for IVF in Kampala. They need USD 10,000 — anything helps. Their story: [your link]

If the link preview image doesn't appear at first, WhatsApp has cached the old version — adding `?v=2` to the end of the link forces a refresh.
