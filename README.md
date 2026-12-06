# AllRatesToday Currency Converter for Shopify

A free Shopify app with two theme app blocks:

- **Currency converter**: an amount, from and to currencies and a swap button. On a product page it starts with the product's price in the store currency.
- **Official exchange rate**: one currency pair exactly as a central bank published it, with the publication date. For example, the European Central Bank's EUR/USD reference rate.

Rates come from [AllRatesToday](https://allratestoday.com). The blocks fetch them in the shopper's browser. The app has no backend, requests no access scopes and stores no data. Each widget shows an "Exchange rates by AllRatesToday" link.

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

`assets/*.js` are minified copies of the site's scripts, so they stay under Shopify's 10 KB limit for app-block JavaScript. When `public/widget.js` or `public/official-rates.js` changes on the site, minify it again (`npx terser <file> --compress --mangle -o assets/<file>`) and redeploy.

## Deploy (once, by the owner)

1. Create a free [Shopify Partner account](https://www.shopify.com/partners) and a development store.
2. In this folder: `npm install`, then `npx shopify app config link` and choose **Create a new app**. This fills in `client_id`.
3. `npx shopify theme check --path extensions/currency-widgets` (should report no offenses).
4. `npx shopify app dev` to try the blocks on the development store, then `npx shopify app deploy` to release a version.
5. In the Partner Dashboard, open the app → **Distribution** → **Custom distribution**, and generate an install link for each store.

Extension-only apps can only use **custom distribution**: an install link per store, not a public App Store listing. A public listing needs a regular app that uses Shopify's APIs (App Store requirement 2.2.1), with an embedded admin page (App Bridge), OAuth on install and in-app setup instructions.

## Merchant setup

1. Open the install link and install the app.
2. Go to **Online Store → Themes → Customize**.
3. Open a product template (or any page), click **Add block** in a section, and choose **Currency converter** or **Official exchange rate** under **Apps**.
4. Set the target currency (converter) or the central bank code and currency pair (official rate), then **Save**.

Central bank codes: [allratestoday.com/central-bank-rates-api/institutions/](https://allratestoday.com/central-bank-rates-api/institutions/). Developer guide for Shopify, including estimated local prices and a nightly price sync: [allratestoday.com/docs/integrations/shopify/](https://allratestoday.com/docs/integrations/shopify/).

## License

MIT.
