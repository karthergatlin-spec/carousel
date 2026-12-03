# CAROUSEL

**C**amera **A**ppraises **R**andom **O**ld **U**nclaimed **S**tuff, **E**arns **L**oot · by Lost & Found Pros

Take a photo of an item. CAROUSEL identifies it, searches eBay for comparable listings, and gives you the best eBay price plus a discount plan (when to drop the price, and to what).

## Tabs

- **Home:** photo → lookup → best price, discount plan, "need it gone?" price → Add to my list
- **My list:** everything you've priced. **Copy for Excel**, then paste into cell A1.
- **Price curve:** the fitted chance-it-sells trendline and the profit peak (nonlinear programming, Ch 11)
- **What-if:** the price range within $2 of best, and how the best price moves when cost, shipping or market prices change (sensitivity analysis, Ch 8)
- **Sell fast:** best price that sells within a deadline often enough (chance constraint, Ch 8)
- **Space:** rent + utilities as a shelf cost, space used, and the shadow price of space (Ch 6 and Ch 8)
- **Settings:** rent, utilities, square feet, item sizes, eBay fees, sale speed, and the Claude API key

## How it works

- It's a single web page (`index.html`) hosted free on GitHub Pages. There's no server and no database.
- The photo lookup calls the **Claude API** directly from the phone, with live web search limited to eBay by default. Everything else (best price, discount plan, sensitivity, sell-fast, space) is ordinary math on the device, with no AI.
- The company's **Claude API key** is entered once per device in Settings. It's stored only on that device and sent only to Anthropic.
- **My list and Settings are saved on that device only.** Copy the list to Excel regularly. Clearing browser data or switching phones starts a new list.

## Before you start

1. In the **Claude Console** (console.anthropic.com), add a payment method, set a **monthly spending limit**, and create an **API key**. Each lookup costs a few cents.
2. Keep the key private. If a phone with the key saved is lost, delete that key in the Console and make a new one.

## Put it online (GitHub Pages)

1. Upload `index.html` (and this README) to the repository.
2. In the repository, click **Settings → Pages**.
3. Under **Build and deployment**, set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, then **Save**.
4. Wait a minute or two, then refresh that page. It shows the site's address, like `https://YOUR-USERNAME.github.io/carousel/`.
5. Open that address on your phone. To make it feel like an app, use **Share → Add to Home Screen** on iPhone, or the menu's **Add to Home screen** on Android.
6. In the app, go to **Settings**, paste the API key, and tap **Test connection**.

## Notes

- Web prices can be asking prices rather than sold prices. The app labels which, and you can edit the prices before trusting the result.
- Never put the API key in this repository.
