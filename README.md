# AllRatesToday Currency Rates for Shopify

A free Shopify app with two theme app blocks:

- **Currency converter**: an amount, from and to currencies and a swap button. On a product page it starts with the product's price in the store currency.
- **Official exchange rate**: one currency pair exactly as a central bank published it, with the publication date. For example, the European Central Bank's EUR/USD reference rate.

Rates come from [AllRatesToday](https://allratestoday.com). The blocks fetch them in the shopper's browser. The app requests no access scopes and stores no data. Each widget shows an "Exchange rates by AllRatesToday" link.

The app home (the page merchants see in the Shopify admin) is served by allratestoday.com: `/api/shopify/app` renders an embedded page with App Bridge and setup links that open the theme editor with a block added; `/api/shopify/session` verifies the App Bridge ID token, does a token exchange and reads the shop's name and currencies (nothing stored); `/api/shopify/webhooks` verifies and acknowledges the compliance webhooks.

## Layout

```
shopify.app.toml                       app config (client_id filled by `shopify app config link`)
extensions/currency-widgets/
  shopify.extension.toml               type = "theme"
  blocks/currency-converter.liquid     converter block
  blocks/official-rate.liquid          official rate block
  assets/widget.js                     minified copy of https://allratestoday.com/widget.js
  assets/official-rates.js             minified copy of https://allratestoday.com/official-rates.js
  locales/en.default.json
```

`assets/*.js` are minified copies of the site's scripts, so they stay under Shopify's 10 KB limit for app-block JavaScript. When `public/widget.js` or `public/official-rates.js` changes on the site, minify it again (`npx terser <file> --compress --mangle -o assets/<file>`) and redeploy. Then replace the `API_BASE` detection at the top of the copy with the constant `"https://allratestoday.com"`: Shopify serves these files from its own CDN, so detecting the API host from the script URL sends every request to Shopify. Also convert `rem` sizes to `px` (1rem = 16px), because many themes set a smaller root font size.

## Deploy (once, by the owner)

1. Create a free [Shopify Partner account](https://www.shopify.com/partners) and a development store.
2. In this folder: `npm install`, then `npx shopify app config link` and choose **Create a new app**. This fills in `client_id`.
3. `npx shopify theme check --path extensions/currency-widgets` (should report no offenses).
4. `npx shopify app dev` to try the blocks on the development store, then `npx shopify app deploy` to release a version.
5. Set the app's secrets on the site Worker: `wrangler secret put SHOPIFY_API_KEY` (client ID) and `wrangler secret put SHOPIFY_API_SECRET` (client secret), both from the Partner Dashboard.
6. In the Partner Dashboard, open the app → **Distribution** → **Shopify App Store** and fill in the listing (icon 1200×1200, 3 to 6 screenshots at 1600×900, a demo screencast, privacy policy URL `https://allratestoday.com/privacy-policy/`), then submit for review.

### Run your own copy

Developers can deploy this app to their own store without our listing: run `shopify app config link` → **Create a new app**, point `application_url` at your own host (or remove the app home and keep only the extension), then `shopify app deploy` and install it with **Custom distribution**.

## Merchant setup

1. Open the install link and install the app.
2. Go to **Online Store → Themes → Customize**.
3. Open a product template (or any page), click **Add block** in a section, and choose **Currency converter** or **Official exchange rate** under **Apps**.
4. Set the target currency (converter) or the central bank code and currency pair (official rate), then **Save**.

Central bank codes: [allratestoday.com/central-bank-rates-api/institutions/](https://allratestoday.com/central-bank-rates-api/institutions/). Developer guide for Shopify, including estimated local prices and a nightly price sync: [allratestoday.com/docs/integrations/shopify/](https://allratestoday.com/docs/integrations/shopify/).

## License

MIT.
