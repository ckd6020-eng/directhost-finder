# Platform spec — ten travel platforms

What to read on each listing page to get four fields right: **product title**, **operator name**, **city**, **price (optional)**. The operator name is the one that decides the whole search, and it is usually not in the page title.

General order of preference on every platform:

1. **Structured data** — `<script type="application/ld+json">`: `Product` / `Service` / `TouristTrip` / `Hotel` / `LodgingBusiness` / `Activity`, with `name`, `provider` or `brand`, `offers.price`, `address` / `areaServed`.
2. **Provider label in the visible page** — the localised wording listed per platform below.
3. **Provider or host profile link** — the anchor that points to the seller's own page on the platform; its label is usually the business name.
4. **Fallback** — OpenGraph metadata and body text near the booking box; if the name still is not clear, ask the user.

Pages are single-page apps on most of these platforms. If the HTML arrives empty, the structured data or a short wait for render is more reliable than a DOM query.

---

## 1. Airbnb

- **Domains**: `airbnb.com`, `airbnb.co.kr`, `airbnb.co.id`, `airbnb.co.uk`, `airbnb.co.jp`, `airbnb.jp`, `airbnb.com.au`, `airbnb.fr`, `airbnb.de`, `airbnb.es`, `airbnb.mx`, `airbnb.co.th`, `airbnb.com.tw`, `airbnb.com.sg`
- **Listing paths**: `/experiences/{id}`, `/services/{id}`, `/adventures/{id}`, and `/rooms/{id}` for stays
- **Operator**: "Hosted by {name}" on experiences and services; on stays the host's first name only, with a link to the host profile (`/users/show/{id}`). The host's full business name, if any, appears in the profile or the listing description.
- **City**: the location line under the title ("Canggu, Indonesia"), also `address.addressLocality` in structured data.
- **Note**: the listing title often reads like the host's brand ("Bali Moments Captured by Tony"). Treat "by …" as a hint, confirm with the "Hosted by" line before searching.
- **Channels that matter here**: Instagram and WhatsApp. Photographers and small experience hosts are almost always reachable on one of the two.

## 2. Tripadvisor

- **Domains**: `tripadvisor.com`, `tripadvisor.co.kr`, `tripadvisor.co.uk`, `tripadvisor.co.jp`, `tripadvisor.com.au`, `tripadvisor.ca`, `tripadvisor.in`, `tripadvisor.com.mx`
- **Listing paths**: `/AttractionProductReview-{id}-…` (bookable product), `/Attraction_Review-{id}-…` (attraction), `/Hotel_Review-{id}-…`
- **Operator**: "Operated by {name}", or the supplier name in the booking widget; structured data usually carries a `provider`.
- **City**: breadcrumb and the address block.
- **Note**: Tripadvisor frequently sells the same product through a partner (Viator, GetYourGuide, Klook). Check which supplier the booking box names — that supplier, not Tripadvisor, is the operator to search.

## 3. Klook

- **Domains**: `klook.com`, `klook.cn`
- **Listing paths**: `/activity/{id}`, `/stay/{id}`, `/tour/{id}`
- **Operator**: "Provided by {name}", Korean "제공: {name}", Simplified Chinese "供应商：{name}"
- **City**: location line and the destination breadcrumb
- **Note**: Klook aggregating a local operator is common; the "Provided by" name is the search key, not the product title. For Korean and Taiwanese products the same operator often has a Naver Place or LINE presence alongside the site.

## 4. MyRealTrip (마이리얼트립)

- **Domain**: `myrealtrip.com`
- **Listing paths**: `/offers/{id}`, `/tna/{id}`, `/products/{id}`
- **Operator**: "판매자" (seller), "주최사" (organiser), "제공" (provided by); often a named travel agency or a single guide
- **City**: 상품 위치 / 지역 line
- **Note**: Korean-language pages; the operator may be a registered agency with its own domain, or an individual guide reachable only by KakaoTalk. Korean query recipes work better than English ones here.

## 5. GetYourGuide

- **Domains**: `getyourguide.com`, `getyourguide.co.uk`, `getyourguide.de`, `getyourguide.es`
- **Listing paths**: `/{slug}-l{cityId}/{slug}-t{id}/` — the city slug in the path is a reliable city signal
- **Operator**: "Provider" / "Operated by" in the product details block, and `provider` in structured data
- **Note**: supplier pages exist on GetYourGuide itself; the operator's own website is often one search away and links the rest of its channels.

## 6. Viator

- **Domains**: `viator.com`, `viator.com.mx`
- **Listing paths**: `/tours/{City}/{slug}/d{id}-{CODE}`; the `-{CODE}` suffix is the product code
- **Operator**: "Operated by {name}" or the supplier name in the "What's included" / supplier block; structured data `provider`
- **Note**: Viator supplier names are usually complete company names ("Mexico Kan Tours"), which makes the search easy and the identity check simpler.

## 7. KKday

- **Domain**: `kkday.com`
- **Listing paths**: `/product/{id}`, `/activity/{id}`
- **Operator**: Traditional Chinese "供應商：{name}", English "Provided by"
- **City**: destination breadcrumb
- **Note**: Taiwanese and Japanese products often use LINE as the main channel; Korean products use KakaoTalk.

## 8. Creatrip (크리에이트립)

- **Domain**: `creatrip.com`
- **Listing paths**: `/attraction/{id}`, `/tour/{id}`, `/ticket/{id}`
- **Operator**: "운영: {name}" (operated by), "제공: {name}"
- **City**: 서울 / 부산 etc. in the location line
- **Note**: inbound-Korea listings; small operators frequently have no website, only a KakaoTalk channel and a Naver blog. A "no website found, KakaoTalk channel found" result is normal and useful.

## 9. Agoda

- **Domains**: `agoda.com`, `agoda.co.kr`
- **Listing paths**: `/hotel/…`, `/activities/…`
- **Operator**: for hotels, the property itself — name and address in structured data (`Hotel`, `LodgingBusiness`). For activities, the supplier is usually not shown; fall back to the activity title plus city.
- **Note**: for independent hotels and villas the property's own site is the channel to find; for chain hotels, the brand site is the answer and a direct search adds little.

## 10. Booking.com

- **Domains**: `booking.com`
- **Listing paths**: `/hotel/{country}/{property}.html`, `/attractions/…`
- **Operator**: property name and address from structured data; the "Property information" block names the operator for managed villas and apart-hotels
- **Note**: many Booking.com properties are small family-run guesthouses whose own site is a single page with a WhatsApp number — exactly the case this workflow is for.

---

## What counts as "the operator" — and what does not

| Use this | Not this |
|---|---|
| Company or trading name shown in the provider/host field | The platform's own name or its local subsidiary |
| Name in the product title only when the provider field is empty and the title clearly names the business | A guide's first name alone |
| The reseller named on the booking box, when the page is a marketplace of marketplaces | A directory site that republished the listing |
| The business's own domain | A link hub (`linktr.ee`, `beacons.ai`) as the final answer — follow it to the underlying accounts |

## Fallbacks when extraction fails

1. Read `og:title` / `og:description` and the `h1`.
2. Search the product title plus city for "{title} supplier" or "{title} operated by".
3. Ask the user to paste the operator name from the page — the search itself is unaffected.
4. If the page is region-locked or requires a login, do not bypass it; ask the user to share the page or the operator name.
