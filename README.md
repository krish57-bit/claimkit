# ClaimKit

Turn your Flipkart, Amazon.in, Swiggy and Zomato orders into a GST-aware expense claim: a one-page claim PDF and a CSV for Excel. Everything stays in your browser. No account, no server, no tracking.

![ClaimKit statement](docs/1-statement.png)

## What it does

- Reads the orders pages you already have open on Flipkart, Amazon.in, Swiggy and Zomato
- Lets you check and edit every bill before it's saved
- Sort bills into **Claim** or **Personal**; ClaimKit learns your choices
- Splits GST into CGST, SGST/UTGST and IGST from your state and the seller's, checks seller GSTINs, adds HSN/SAC codes
- Makes a one-page claim PDF with totals in figures and words, a declaration and signature lines
- Flags duplicates, old bills and bills over your limits; each bill can only be claimed once
- Back up and restore all your data as a file

## Install (Chrome, Edge or Brave)

1. Download **claimkit-1.0.0.zip** from the [latest release](https://github.com/krish57-bit/claimkit/releases/latest).
2. Unzip it. You get a folder called `claimkit-1.0.0`. Keep it somewhere it won't be deleted (not Downloads): ClaimKit runs from this folder.
3. Open `chrome://extensions` (in Edge: `edge://extensions`).
4. Turn on **Developer mode** (top right in Chrome, left side in Edge).
5. Click **Load unpacked** and choose the `claimkit-1.0.0` folder.
6. Click the puzzle-piece icon in the toolbar and pin **ClaimKit**.

A welcome page opens: pick your state (needed for the GST split) and you're set.

## Use it

1. Open your order history on one of the four sites (on Zomato: your name → Profile → Order History).
2. A ClaimKit card shows how many new bills it found. Click **Scan & review**, check them, and **Save**.
3. In ClaimKit, mark each bill **Claim** or **Personal**, then click **Prepare claim PDF**.

Flipkart Minutes orders don't show an order number in the list: click one to open it, then click the ClaimKit icon → **Scan this page**.

## Updating

Download the new zip, unzip it over the old folder (same location), then click the reload ↻ button on ClaimKit in `chrome://extensions`. Your data is kept. Back it up first anyway: ClaimKit → Settings → Download backup.

## Good to know

- Your data lives only in this browser profile. Clearing site data for extensions, or removing ClaimKit, deletes it. Back up regularly.
- ClaimKit makes a reimbursement claim, not a GST tax invoice. GST that the site didn't print is estimated and marked as such.
- If a site changes its pages, scanning may stop working until ClaimKit is updated. Please [open an issue](https://github.com/krish57-bit/claimkit/issues).

[Privacy policy](https://krish57-bit.github.io/claimkit-privacy/) · ClaimKit is not affiliated with Flipkart, Amazon, Swiggy or Zomato.
