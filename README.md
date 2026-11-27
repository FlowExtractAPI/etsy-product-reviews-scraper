**[Etsy Product & Reviews Scraper](https://apify.com/dz_omar/etsy-product-reviews-scraper?fpr=smcx63)** extracts complete **Etsy listing and product data** from any listing URL — **product info, shop, pricing, variations, shipping, policies, ratings and media** — and, optionally, the listing's **buyer reviews** with the same filters as the Etsy app. Paste a URL, run, and get clean, structured JSON.

Perfect for **e-commerce sellers**, **market researchers** and **developers** who need full Etsy product and review data without maintaining a scraper.

## What does Etsy Product & Reviews Scraper do?

- **Full listing payload** — one listing-details record per URL, with the complete Etsy response preserved.
- **Buyer reviews** — optional, with sort, star-rating and photo/video filters like the Etsy app.
- **Sub-ratings and seller responses** — item quality, shipping and customer service per review.
- **Per-listing review limits** — `maxReviews` applies to each URL independently.
- **No account needed** — public listing and review data only.
- **Resumable** — completed work is never repeated after a crash or migration.

### What data can you extract from Etsy?

| Category | Fields |
|---|---|
| 🏷️ Product / listing | listing ID, title, full description, URL, price and currency, quantity, when made / made to order, category, tags, personalization, "how it's made" |
| 🎨 Variations & offerings | variation options (size, color, style…), per-variation pricing, offerings, inventory, images by variation |
| 🏪 Shop & seller | shop name, shop rating and review counts, shop policies, seller details, production partners, manufacturers, FAQs |
| 🚚 Shipping & policies | shipping options and costs, structured return and shop policies |
| ⭐ Ratings & reviews | listing rating, star breakdown, photo/video review counts; per review: `rating`, `review`, `date`, buyer name/login, `language`, `subratings`, seller `response`, `is_recommended`, `upvotes_count`, `transaction_id`, `receipt_id` |
| 🖼️ Media | listing images and video, review images/videos, buyer avatars |

### Why scrape Etsy?

- **Competitor & pricing research** — prices, variations, quantities and shop ratings across listings.
- **Product sourcing & trends** — what's selling, how it's made and how it's priced.
- **Review analysis** — buyer reviews with sub-ratings and seller responses for sentiment and quality insights.
- **Catalog enrichment** — hydrate your own product database with full listing details.
- **Shop monitoring** — a competitor's listings, ratings and review trends over time.

### Why use Etsy Product & Reviews Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, webhooks) and **automatic proxy selection** without managing infrastructure.

## How to scrape Etsy products and reviews

1. Open [Etsy Product & Reviews Scraper](https://apify.com/dz_omar/etsy-product-reviews-scraper?fpr=smcx63) in Apify Console.
2. Paste one or more Etsy listing URLs into **Etsy listing URLs** (any locale prefix or query string is fine).
3. Keep **Include reviews** on, or turn it off when you only need product data.
4. Set **Max reviews** per listing (start small: `10`) and any sort, rating or media filter.
5. Click **Start**, then download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape Etsy?

You pay only for the data you receive — no start fee:

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Listing details (per record) | $0.005 | $0.004 | $0.0035 | $0.003 |
| Review | $0.002 | $0.0008 | $0.0006 | $0.0004 |

- **1 listing + 1,000 reviews** cost about **$2.01** on the FREE plan price and **$0.40** on GOLD.
- Turn `includeReviews` off when you only need product data — it's cheaper and faster.
- Test with `maxReviews: 10` first.

## Input and output examples

### Input

```json
{
  "startUrls": [
    { "url": "https://www.etsy.com/listing/1667678858/personalised-engraved-groomsmen-groom" },
    { "url": "https://www.etsy.com/ca/listing/1861242992/embroidered-crown-for-kids-and-childrens" }
  ],
  "includeReviews": true,
  "maxReviews": 500,
  "sort": "Most recent",
  "rating": "5",
  "reviewMedia": "With photos"
}
```

| Field | Default | What it does |
|---|---|---|
| `startUrls` | — (required) | Etsy listing URLs; locale prefixes work too |
| `includeReviews` | `true` | Fetch reviews; when `false`, only the listing-details record is returned and no review requests are made |
| `maxReviews` | `10` | Reviews **per listing**; `0` = all matching. Never limits listing-details records |
| `sort` | Suggested | `Suggested` · `Most recent` · `Highest rated` · `Lowest rated` |
| `rating` | all | Only reviews with a chosen star rating (1–5) |
| `reviewMedia` | Any review | `Any review` · `With photos` · `With videos` |

With two URLs and `maxReviews: 1000` you get **2 listing-details records + up to 1,000 reviews for each listing** (2,002 records). With `includeReviews: false` and one URL you get exactly **1** record.

### Listing details record

`_type: "listing_details"`, one per URL (abridged — the full payload is preserved):

```json
{
  "_type": "listing_details",
  "scraped_listing_id": 1667678858,
  "includeReviews": true,
  "listing": {
    "listing_id": 1667678858,
    "title": "Personalised Engraved Groomsmen Groom Best man Cufflinks",
    "price": "31.10",
    "currency_code": "USD",
    "quantity": 556,
    "when_made": "made_to_order",
    "url": "https://www.etsy.com/listing/1667678858/personalised-engraved-groomsmen-groom"
  },
  "shop": { "shop_name": "MarHappiness" },
  "variations": [ "…" ],
  "shipping": { "…": "…" },
  "listing_rating": { "…": "…" },
  "source_url": "https://www.etsy.com/listing/1667678858",
  "_source": "etsy-product-reviews-scraper"
}
```

### Review record

```json
{
  "_type": "review",
  "scraped_listing_id": 1667678858,
  "rating": 5,
  "review": "Great cufflinks. Looked just as described",
  "date": 1786608327,
  "buyer_real_name": "Beth Belger",
  "buyer_login_name": "bethbelger",
  "language": "en",
  "is_recommended": true,
  "upvotes_count": 0,
  "subratings": { "item_quality": 5, "shipping": 5, "seller_customer_service": 5 },
  "response": null,
  "transaction_id": 5099392452,
  "receipt_id": 4087440613,
  "source_url": "https://www.etsy.com/listing/1667678858",
  "_source": "etsy-product-reviews-scraper"
}
```

Use the **Listing details** and **Reviews** dataset views, or filter on `_type`, to separate the two.

### Listing that no longer exists

A removed or non-existent listing returns a self-describing record instead of a failure, and the other URLs keep processing:

```json
{
  "_type": "listing_details",
  "_status": "not_found",
  "scraped_listing_id": 18336688391,
  "includeReviews": true,
  "error": "Etsy listing 18336688391 does not exist or is no longer available.",
  "etsy_error": "ListingMap with PK listing_id = 18336688391 does not exist",
  "source_url": "https://www.etsy.com/listing/18336688391"
}
```

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Etsy Search Scraper](https://apify.com/dz_omar/etsy-search-scraper?fpr=smcx63)** | Filters & 1,000+ Results |
| **[Etsy Shop Scraper](https://apify.com/dz_omar/etsy-shop-scraper?fpr=smcx63)** | Profiles & Full Catalogs |
| **[Shopee Reviews Scraper](https://apify.com/dz_omar/shopee-reviews-scraper?fpr=smcx63)** | Photos, Videos & Star-Rating Filters |
| **[TikTok Shop Reviews Scraper](https://apify.com/dz_omar/tiktok-shop-reviews-scraper?fpr=smcx63)** | 16 Markets, Photos & Ratings |
| **[DoorDash Reviews Scraper](https://apify.com/dz_omar/doordash-review-scraper?fpr=smcx63)** | DoorDash store reviews: star ratings, ordered items, reviewer profiles & photos |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Do I need an Etsy account?

No. The Actor reads publicly available listing and review data — no login.

### Can I get product details without reviews?

Yes — set `includeReviews: false`. You get one listing-details record per URL and no review charges.

### Can I scrape multiple listings in one run?

Yes. Add multiple URLs to `startUrls`; `maxReviews` applies to each listing independently.

### Does `maxReviews` limit the product data?

No. There is always exactly one listing-details record per URL; `maxReviews` only caps reviews per listing.

### What happens if a run is interrupted?

Results are delivered progressively and progress is checkpointed continuously; details and reviews are tracked as independent phases per listing, so a resumed run never repeats completed work.

| Trigger | What gets saved |
|---|---|
| After each delivered review page | Listing offset + delivered count (encrypted) |
| After listing details are delivered | Details-done marker per listing |
| Abort event | Full state snapshot |

### Which proxy does it use?

Selection is automatic: paying users get a dedicated proxy with automatic failover to Apify Proxy; other users get Apify's datacenter proxy. There is nothing to configure.

### Why was a URL skipped?

| Situation | What you see | What to do |
|---|---|---|
| URL isn't an Etsy listing | Skipped with a warning | Provide a valid `/listing/<id>/…` URL |
| Listing not found / removed | `listing not found — skipping` | Verify the listing still exists |
| No reviews on a listing | `no public reviews for this listing` | Expected for new or low-volume listings |

### Is it legal to scrape Etsy?

The Actor extracts publicly visible data. Comply with [Etsy's Terms of Use](https://www.etsy.com/legal/terms-of-use) and data-protection rules (GDPR, CCPA), and don't use the data for spam, harassment or unsolicited outreach. This is not legal advice.

### Can I use Etsy Product & Reviews Scraper in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, or with the Apify API and client libraries.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — listing and review data any visitor sees, no login, no cookies.
- **Rate limiting** — modest request rates with back-off.
- **Data protection** — no storage of personal information beyond your own dataset.
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by Etsy is implied.

---

*Etsy Product & Reviews Scraper — by FlowExtract API. Turn any website into structured data.*
