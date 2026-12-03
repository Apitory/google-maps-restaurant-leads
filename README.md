# Google Maps Restaurant & Hospitality Leads

Pull **contactable leads for independent restaurants** — sushi bars, Italian kitchens, taquerias, pizzerias, Thai, BBQ and seafood spots — straight from Google Maps, with the public contact details from each restaurant's own website attached.

You get one structured record per restaurant: **place data** (name, category, address, phone, website, rating, review count) **plus the contacts published on the restaurant's website** — emails, phone numbers and social profile links. The input comes prefilled with a cuisine pack covering Austin, Chicago, Denver and Nashville, and the proxy country is prefilled to **US**.

Built for **people who sell to restaurants** — POS and online-ordering vendors, delivery and menu-service providers, food-service reps, beverage and linen suppliers — and for anyone building a prospect list of independent restaurants with working contact details. This engine's contact hit rate is highest in the restaurant vertical: in a Madrid test of the same engine (`restaurante en Madrid`, 15 places), **12 of 15 restaurant websites yielded a public contact (80.0%) and 7 yielded an email (46.7%)**.

## Quickstart

Default input — eight cuisine searches across four cities; swap in your own cuisines and cities:

```json
{
  "searchTerms": [
    "restaurant in Austin",
    "sushi restaurant in Austin",
    "italian restaurant in Chicago",
    "mexican restaurant in Chicago",
    "pizza restaurant in Denver",
    "thai restaurant in Denver",
    "bbq restaurant in Nashville",
    "seafood restaurant in Nashville"
  ],
  "maxPlaces": 300,
  "extractContacts": true,
  "proxyCountry": "US"
}
```

One cuisine (or restaurant type) + one city per term, written exactly as a diner would type it into Maps. To cover several markets, duplicate the pack per city. To go deep on one cuisine (say, every pizzeria in a metro), keep a single term and raise `maxPlaces`. Restaurants are deduplicated by Google place ID across all terms, so overlapping terms never double-charge you.

**Search wording that works well on Maps:** `restaurant`, `sushi restaurant`, `italian restaurant`, `mexican restaurant`, `pizza restaurant`, `thai restaurant`, `bbq restaurant`, `seafood restaurant`, `breakfast restaurant`, `vegan restaurant`, `food truck`, `bakery`, `coffee shop`, `bar`.

## Pricing (pay per event)

| Event | Price | When it is charged |
|---|---|---|
| Actor start | $0.00005 per GB of memory | Once, when the run starts |
| **Place scraped** | **$0.004 / restaurant** | For every restaurant record in the dataset |
| **Lead scraped** | **$0.10 / lead** | **Only** when the restaurant's website yields at least one public email or phone (`contactFound: true`) |

No contact found → no lead charge. No website → no lead charge. You never pay the premium for an empty record.

## How it works

1. **Maps phase (browser).** For each search term, the Actor opens `google.com/maps/search/<term>` in Chromium through Apify Proxy (residential by default, exit IP pinned to the US unless you change `proxyCountry`), dismisses the Google consent dialog if shown, scrolls the results feed and harvests every result card. It then navigates to each place page directly and reads the detail panel. Places are deduplicated by Google place ID across all search terms.
2. **Contact phase (plain HTTP, no browser).** For every restaurant with a website, the Actor fetches the homepage plus up to 3 likely contact pages (discovered from the homepage's own links — `/contact`, `/about`, `/reservations`, …) and extracts:
   - **emails** — `mailto:` links first, then a text pass with placeholder / image-filename / tracker-address filtering and light de-obfuscation (`name [at] domain [dot] com`);
   - **phones** — `tel:` links first, then a conservative text pass;
   - **social links** — Facebook, Instagram, LinkedIn, Twitter/X, YouTube profile URLs (share/intent/post URLs excluded).

   Websites shared by several locations (chains and groups) are fetched once.

If Google serves its bot-detection "sorry" page for a search (rare through residential IPs), the Actor detects it, marks that term `BLOCKED_BY_GOOGLE` in the run metrics and finishes honestly with whatever it has — it does not crash or fabricate results.

## Inputs

| Input | Type | Default | Notes |
|---|---|---|---|
| `searchTerms` | string array | eight-term cuisine pack (Austin / Chicago / Denver / Nashville) | One cuisine or restaurant type + one city per term, typed exactly as in Google Maps. |
| `maxPlaces` | integer | `300` | Cap on unique restaurants across all terms (max 1000). |
| `extractContacts` | boolean | `true` | Turn off for place data only (no lead events are charged). |
| `proxyGroup` | string | `RESIDENTIAL` | Apify Proxy group for the Maps browser phase. Residential is strongly recommended. |
| `proxyCountry` | string | `US` | Exit-IP country. Prefilled to the US; change only when retargeting the pack to another market. |
| `useApifyProxy` | boolean | `true` | Off only for local diagnostics. |

## Output — one record per restaurant

| Field | Description |
|---|---|
| `name` | Restaurant name. |
| `category` | e.g. "Sushi restaurant", "Pizza restaurant" (renders in the exit IP's Google UI language — English with `proxyCountry: US`). |
| `address` | Address as shown on Maps. |
| `phone` | Phone as shown on Maps (website phones are in `_contact.phones`). Every record with a Maps listing phone is callable even without a website hit. |
| `website` | Website URL listed on Maps, or `null`. |
| `rating` / `reviewsCount` | Rating and review count from Maps — your prioritisation signal (a 4.8-star spot with 900 reviews is a different prospect from a 3.9 with 15). |
| `mapsUrl` | Link to the place on Google Maps. |
| `featureId` | Maps feature id (`0x…:0x…`). |
| `placeId` | Google `ChIJ…` place id — the deduplication key. |
| `searchTerm` | Which search produced this restaurant. |
| `contactFound` | `true` when the website yielded ≥ 1 email or phone (the **lead** condition). |
| `_contact` | `{ website, emails[], phones[], socialLinks[], pagesFetched[] }`, or `null` when the restaurant has no website. |

A run summary (restaurants found, websites visited, contact and email hit rates, per-search states such as `RENDERED` / `BLOCKED_BY_GOOGLE`) is stored in the key-value store record `metrics` and printed at the end of the run log.

### Sample record (real output)

From the pre-publish test run (`restaurant in Austin`, 15-place cap): **15 restaurants returned, all 15 with websites, 12 of them with a public contact found on their own website — an 80.0% contact rate (5 of the 15 with an email, 33.3%).** One of the 15, verbatim:

```json
{
  "name": "Odd Duck",
  "category": "New American restaurant",
  "address": "1201 S Lamar Blvd, Austin, TX 78704",
  "phone": "512) 433-6521",
  "website": "http://oddduckaustin.com/",
  "rating": 4.7,
  "reviewsCount": 3883,
  "mapsUrl": "https://www.google.com/maps/place/Odd+Duck/data=!4m7!3m6!1s0x8644b51f9fffcf8b:0xb12c453f1063a7e7!8m2!3d30.254672!4d-97.762051!16s%2Fg%2F1ptxn2gnl!19sChIJi8__nx-1RIYR56djED9FLLE?authuser=0&hl=en&g_ep=EgoyMDI2MTEyMy4wIJJjKgBIAVAD&rclk=1",
  "featureId": "0x8644b51f9fffcf8b:0xb12c453f1063a7e7",
  "placeId": "ChIJi8__nx-1RIYR56djED9FLLE",
  "searchTerm": "restaurant in Austin",
  "contactFound": true,
  "_contact": {
    "website": "http://oddduckaustin.com/",
    "emails": [
      "foh@oddduckaustin.com"
    ],
    "phones": [
      "+15124336521",
      "5124336521"
    ],
    "socialLinks": [
      "https://www.instagram.com/oddduckaustin",
      "https://www.facebook.com/oddduckaustin",
      "https://twitter.com/oddduckaustin"
    ],
    "pagesFetched": [
      "http://oddduckaustin.com/",
      "http://oddduckaustin.com/about"
    ]
  }
}
```

The email came from the restaurant's own `/about` page — the contact-path discovery working end to end. The same 80.0% contact rate was measured independently in this engine's Madrid restaurant test (12 of 15), so the Austin figure is the pattern, not a fluke.

**Cost per lead, in plain numbers:** a 300-restaurant run costs $1.20 in place events. At the measured 80% contact rate (the Austin test run above; the Madrid test measured the same), about 240 of those 300 would also carry the $0.10 lead charge ($24.00) — roughly $0.105 per usable lead, all-in. The lead charge applies only to restaurants whose website yields a public contact. Every run's summary reports its actual hit rate, so you can price your territory list from real numbers, not promises.

## FAQ

**Chains and multi-location groups — do I get duplicates?** Two kinds, two answers. The *same location* surfaced by several of your search terms is deduplicated by Google place ID before anything is pushed or charged — you never pay twice for one restaurant. *Different locations* of a group are separate records on purpose: each location has its own phone, its own reviews and usually its own manager, and for territory selling the location is the buying unit. If several locations share one group website, that site is fetched once and its public contact may appear on each location's record — filter by website domain if you want one row per group.

**Do you charge for duplicates?** No. Deduplication by place ID happens before pushing and charging.

**What if a restaurant has no website?** You get the place record (with the Maps phone, if listed) and pay only the $0.004 place event. For vendors, those records are a campaign of their own — a busy independent with no website and no online ordering is exactly who a menu/ordering pitch is for.

**Can I use it from the API / n8n / Make / Zapier?** Yes — like every Apify Actor it runs via the Apify API and the official integrations. Send the input JSON, read the default dataset when the run finishes. Run it on a schedule to rebuild a city's restaurant list monthly and diff against last month's for new openings and closures.

**Which countries are supported?** Anywhere Google Maps has listings. This pack is tuned for the US (cuisine terms, `proxyCountry: US`); for another market, change the cities in the terms and the `proxyCountry` code to match.

## Limitations (stated plainly)

- **DOM-based extraction.** Google Maps changes its markup regularly; the Actor leans on the most stable hooks available (`div[role="feed"]`, `data-item-id` attributes, the panel `h1`), but a field coming back `null` usually means a selector drifted, not that the data does not exist. Report it and it gets fixed.
- **Website fetching is plain HTTP.** A minority of sites block datacenter IPs or hide contacts behind JavaScript; those come back with empty `_contact` arrays and are **not** charged as leads.
- **Text-derived phones can include false positives.** `tel:`-link phones are reliable; treat text-only numbers as unverified.
- **Public data only.** The Actor collects contact details that restaurants publish on Google Maps and on their own websites. It does not access private data. What you may do with a business's public contact details depends on your jurisdiction's marketing rules — use the output for research, enrichment and consented outreach, and take your own advice before running cold campaigns.

## Support

Questions, cuisine-pack requests, or a field that came back empty? Contact: **apitoryhq@gmail.com** — issues are answered publicly in the Actor's Issues tab whenever possible.

---

*If this Actor saved you a morning of manual list-building, please leave a review — it helps other restaurant-market vendors find it.*

---

## More from Apitory

Same family, different cut:

- [Google Maps Contacts & Leads](https://github.com/Apitory/google-maps-contacts) — run it on Apify: https://apify.com/apitory/google-maps-contacts
- [Google Maps Home Services Leads](https://github.com/Apitory/google-maps-home-services-leads) — run it on Apify: https://apify.com/apitory/google-maps-home-services-leads
- [Google Maps Dentist Leads](https://github.com/Apitory/google-maps-dentist-leads) — run it on Apify: https://apify.com/apitory/google-maps-dentist-leads
- [Google Maps Lead Extractor for Spain](https://github.com/Apitory/leads-negocios-google-maps) — run it on Apify: https://apify.com/apitory/leads-negocios-google-maps
- [Google Maps Real Estate Lead Extractor](https://github.com/Apitory/google-maps-real-estate-leads) — run it on Apify: https://apify.com/apitory/google-maps-real-estate-leads
- [Google Maps Business Contacts for Germany](https://github.com/Apitory/firmen-kontakte-google-maps) — run it on Apify: https://apify.com/apitory/firmen-kontakte-google-maps

- [Google Maps Law Firm Leads](https://github.com/Apitory/google-maps-law-firm-leads) — run it on Apify: https://apify.com/apitory/google-maps-law-firm-leads
- [Google Maps Coffee Shop Leads](https://github.com/Apitory/google-maps-coffee-shop-leads) — run it on Apify: https://apify.com/apitory/google-maps-coffee-shop-leads

- [Google Maps Gym Leads](https://github.com/Apitory/google-maps-gym-leads) — run it on Apify: https://apify.com/apitory/google-maps-gym-leads

- [Google Maps Salon Leads](https://github.com/Apitory/google-maps-salon-leads) — run it on Apify: https://apify.com/apitory/google-maps-salon-leads

- [Google Maps Auto Repair Leads](https://github.com/Apitory/google-maps-auto-repair-leads) — run it on Apify: https://apify.com/apitory/google-maps-auto-repair-leads

- [Google Maps Vet Leads](https://github.com/Apitory/google-maps-vet-leads) — run it on Apify: https://apify.com/apitory/google-maps-vet-leads

- [Google Maps Hotel Leads](https://github.com/Apitory/google-maps-hotel-leads) — run it on Apify: https://apify.com/apitory/google-maps-hotel-leads

- [Google Maps France Leads](https://github.com/Apitory/google-maps-france-leads) — run it on Apify: https://apify.com/apitory/google-maps-france-leads

- [Google Maps Italy Leads](https://github.com/Apitory/google-maps-italy-leads) — run it on Apify: https://apify.com/apitory/google-maps-italy-leads

- [Google Maps No-Website Leads](https://github.com/Apitory/google-maps-no-website-leads) — run it on Apify: https://apify.com/apitory/google-maps-no-website-leads

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
