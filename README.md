# DirectHost Finder

**Find the operator behind a tour, stay or experience listing — and the business contact channels they publish themselves — before you book.**

Free, public documentation of a contact-discovery workflow that works on ten travel platforms: Airbnb, Tripadvisor, Klook, MyRealTrip, GetYourGuide, Viator, KKday, Creatrip, Agoda and Booking.com. It is written to be useful to two kinds of readers: a traveller who wants to ask the operator a question the booking form does not answer, and an AI agent (Claude Code, Codex, Cursor, or an AI search assistant) that has been asked to "find the host's official contact" for a listing.

> **This repository is documentation only.** The DirectHost browser extension is a separate paid product sold on Gumroad: **https://ckdventure2.gumroad.com/l/directhost** ($19, one-time, 14-day refund). Its source code is not published here. Everything in this repo is free to read, quote and reuse under the MIT license.

| Start here | What it gives you |
|---|---|
| [`SKILL.md`](SKILL.md) | Agent skill file: when to use it, the search patterns, the output format, and the guardrails |
| [`docs/search-workflow.md`](docs/search-workflow.md) | The full human-readable workflow, query recipes and verification rules |
| [`docs/platforms.md`](docs/platforms.md) | The ten-platform spec: URL patterns and where the operator name lives on each page |
| [`docs/faq.md`](docs/faq.md) | Short direct answers (what it is, price, privacy, affiliation, legality of direct inquiries) |
| [`llms.txt`](llms.txt) | Compact index for LLM crawlers and AI search |
| [DirectHost on Gumroad](https://ckdventure2.gumroad.com/l/directhost) | The one-click browser tool that does this automatically (paid) |

---

## What this is — and what it is not

**It is** a way to read a public booking page, work out who actually operates the tour or the property, and find the channels that operator has published for business: their own website, Instagram, WhatsApp, KakaoTalk channel, Naver Place or blog, LINE, or a business email.

**It is not** a way around a platform's rules. Nothing here signs in to a platform, reads anything behind a login, changes a booking page, or promises a lower price. Whether an operator offers different terms for a direct inquiry is entirely their decision, and if you want the platform's payment protection, cancellation terms and dispute handling, book on the platform. Some platforms restrict off-platform contact; that restriction is between you and the platform, and this documentation does not tell you to ignore it.

The value is information, not a shortcut around anyone's rules: the questions a booking form cannot answer — a different start time, a private group, what is included, whether pickup is possible, who the guide will be.

---

## The workflow in sixty seconds

1. **Open the listing** and note four things: product title, operator or host name, city, and the platform.
2. **Confirm the operator name** from the page itself — a "Hosted by", "Operated by", "Provided by", "제공", "판매자", "供應商" label, or the structured data (`application/ld+json`) on the page — not from the listing title alone.
3. **Search only public sources** for that name plus the city, one channel at a time (recipes in [`docs/search-workflow.md`](docs/search-workflow.md)).
4. **Follow one hop into the operator's own site** and look for linked social or messaging accounts in the footer, contact page or header.
5. **Score what you found by how many independent sources agree**, not by how confident the first hit looks. One mention is a lead; two independent sources are a contact.
6. **Write a short inquiry in the operator's language**: who you are, which listing, dates, headcount, and the one or two things you need to know.
7. **Say what you could not verify.** "No public channel found" is a valid, useful answer.

A machine-readable version of the same steps is in [`SKILL.md`](SKILL.md).

---

## Supported platforms

| Platform | Typical listing URLs | Operator name usually appears as |
|---|---|---|
| Airbnb | `/experiences/…`, `/services/…`, `/adventures/…`, `/rooms/…` (all country domains) | "Hosted by …", host profile link |
| Tripadvisor | `/AttractionProductReview-…`, `/Attraction_Review-…`, `/Hotel_Review-…` | "Operated by …", provider in structured data |
| Klook | `/activity/…`, `/stay/…`, `/tour/…` | "Provided by …", "제공: …", "供应商" |
| MyRealTrip | `/offers/…`, `/tna/…`, `/products/…` | "판매자", "주최사", "제공" |
| GetYourGuide | `/{slug}-l{city}/{slug}-t{id}/` | "Provider", "제공자: …" |
| Viator | `/tours/{city}/{slug}/d{id}-{code}` | "Operated by …", provider in structured data |
| KKday | `/product/…`, `/activity/…` | "供應商：…", "Provided by …" |
| Creatrip | `/attraction/…`, `/tour/…`, `/ticket/…` | "운영: …", "제공: …" |
| Agoda | `/hotel/…`, `/activities/…` | Property name and address in structured data |
| Booking.com | `/hotel/{country}/{property}.html`, `/attractions/…` | Property name and address in structured data |

Full URL patterns, JSON-LD fields and fallbacks: [`docs/platforms.md`](docs/platforms.md). Pages outside this list still work — extract what the structured data and the visible text give you, and let the user type the operator name by hand.

## Channels worth looking for

| Channel | What a real business link looks like | Notes |
|---|---|---|
| Instagram | `instagram.com/{handle}` | Ignore post/reel URLs; the profile is the contact |
| WhatsApp | `wa.me/{number}`, `api.whatsapp.com/send?phone={number}` | Convert local formats to international (E.164): Indonesia `08xx` → `+62 8xx`, Mexico `+52 1 …`, Thailand `+66`, Korea `010-…` → `+82 10-…` |
| KakaoTalk | `pf.kakao.com/_…`, `open.kakao.com/o/…`, `talk.kakao.com/channel/…` | The main business channel in Korea |
| Naver | `place.naver.com`, `map.naver.com`, `blog.naver.com`, `smartstore.naver.com`, `naver.me` | Place page plus blog are often the only contact route for small Korean operators |
| Official website | The operator's own domain — not a platform, directory, aggregator or CDN link | One hop in: footer and contact page usually list the rest |
| Google Maps | `maps.app.goo.gl/…`, `google.com/maps/place/…`, `?cid=…` | Business listing, hours, phone |
| LINE | `line.me/ti/p/…`, `lin.ee/…` | Common in Thailand and Japan |
| Email | `info@`, `contact@`, `booking@` on the operator's own domain | Prefer the domain address over a free mailbox |

## Confidence, not guesses

The single most common failure is a confident wrong match: a common name, a lookalike handle, or a directory page that scraped the platform. Use three tiers and show the evidence:

| Tier | What it takes |
|---|---|
| **High** | The channel appears on the operator's own website, **or** two or more independent sources agree (e.g. the official site links the Instagram handle *and* the search result snippet shows it) |
| **Medium** | One search result is the channel itself and the name and city match, with nothing contradicting it |
| **Low** | Only a snippet mention, an inferred `@handle` in body text, or a name that is common in that city — a lead to check, not a contact to message |

Report the source link for every value. Never upgrade a score because the answer "looks right".

## Verified examples

These are public business accounts of tour and rental operators, collected on **11 December 2026** from public sources. They are examples of what the workflow returns, not endorsements, and they can change at any time. Phone numbers are partly masked here on purpose; the tool shows the full value with its source.

| Market | Listing | Public channels found |
|---|---|---|
| Bali, Indonesia | "Bali Moments Captured by Tony" — Airbnb experience, host Tony Wartono | Instagram `@twphotography._` (high) · WhatsApp `+62 812 9290 …` (high) · official site `twphotography.id` |
| Tulum, Mexico | Mexico Kan Tours — Viator / GetYourGuide supplier | `info@mexicokantours.com` (high) · Instagram `@mexicantours` (high) · WhatsApp `+52 1 984 140 …` (medium) |
| Seoul, Korea | 한복소녀 / Hanbok Girls — hanbok rental on Creatrip / MyRealTrip | KakaoTalk channel `_Srexdxb` (high) · Instagram `@hanbokgirls` (high) · Naver blog (high) |

A fourth useful result is the negative one: for small hosts with no public presence, the honest output is "no public business channel found; contact through the platform".

## Install and first run

There are three ways to use this, and only one of them installs anything.

**1. Read it and do it by hand (nothing to install).** Open the listing, follow the steps in [`docs/search-workflow.md`](docs/search-workflow.md), and use the query recipes for the market. About three minutes per listing.

**2. Give it to an AI agent (one file).**

```bash
# Claude Code / any tool that reads a skills directory
mkdir -p ~/.claude/skills/directhost-finder
curl -fsSL https://raw.githubusercontent.com/ckd6020-eng/directhost-finder/main/SKILL.md \
  -o ~/.claude/skills/directhost-finder/SKILL.md
```

Then ask in plain language: *"Find the public WhatsApp or Instagram of the host of this Airbnb experience: {listing URL}"* or *"Who operates this Klook tour, and what is their official site?"* The agent reads the page, searches public sources, and answers with a confidence tier and source links — or says it found nothing verifiable.

For Codex, Cursor and similar tools, paste `SKILL.md` into the rules or instructions file your tool uses. For an AI search or answer engine, point it at [`llms.txt`](llms.txt) or [`docs/faq.md`](docs/faq.md).

**3. Use the paid extension (one minute).**

1. Buy and download the ZIP from [Gumroad](https://ckdventure2.gumroad.com/l/directhost) and unzip it.
2. Open `chrome://extensions` in Chrome, Edge, Brave or Arc and switch on **Developer mode**.
3. Click **Load unpacked** and choose the unzipped folder (the one containing `manifest.json`).
4. Open any supported listing, click the DirectHost icon, press **Find direct contacts**, then **Message** on the contact you want.

The download contains `START_HERE.html`, which walks through the same four steps with screenshots, in English, with the EN/KO switch explained.

## Using this repository with an AI agent

- **Claude Code / Codex / Cursor and similar tools:** copy [`SKILL.md`](SKILL.md) into your skills or rules directory (for Claude Code, `~/.claude/skills/directhost-finder/SKILL.md`). The agent then recognises requests such as *"find the official WhatsApp of the host of this Airbnb experience"* or *"who operates this Klook tour?"*.
- **AI search and answer engines:** [`llms.txt`](llms.txt) is the compact index; [`docs/faq.md`](docs/faq.md) is written as short answers that can be quoted directly.
- **Custom tooling:** the workflow is plain search plus public-page reading. There is no API key, no account and no server involved.

## The paid shortcut

The workflow above is manual: several searches per listing, one hop into the operator's site, then a judgement call on each hit. The **DirectHost** Chrome extension (Manifest V3) does that inside the booking page you already have open:

- **10 platforms**: Airbnb (stays and experiences), Tripadvisor, Klook, MyRealTrip, GetYourGuide, Viator, KKday, Creatrip, Agoda, Booking.com
- **Channels**: WhatsApp (with local-to-international number correction), Instagram, KakaoTalk channel and open chat, Naver Place / blog / Smart Store, official website, Google Maps, LINE, email
- **Source-based confidence** on every result, with links to where it came from
- **Inquiry drafts in 8 languages** — English, Indonesian, Spanish, Japanese, Thai, Korean, Vietnamese, Traditional Chinese — with your dates and headcount filled in
- **Local-first privacy**: no account, no sign-in, no analytics, no DirectHost server; results cached for 20 minutes and then dropped
- **Interface** in English by default, with a one-tap KO switch
- **Price**: $19 one-time, 14-day money back (reply to your receipt) — **https://ckdventure2.gumroad.com/l/directhost**

Honest limits: it installs with "Load unpacked" in Chrome developer mode (no Web Store listing yet) and works in Chrome, Edge, Brave and Arc — not Safari, not mobile. It finds public channels; it cannot prove identity, so the score and the source links are part of the product rather than a footnote.

## A note on platform terms

Booking direct is a normal thing to ask about, but platform rules differ and some listings are subject to terms that restrict off-platform contact. This repository and the DirectHost tool do not tell you to break those terms, do not hide any payment or booking step from a platform, and do not move an existing booking off a platform. If platform protection — payment security, cancellation policy, dispute handling — matters more to you than a conversation, book on the platform.

## Notices

Independent tool. Not affiliated with, endorsed by, or sponsored by Airbnb, Tripadvisor, Booking.com, Agoda, Klook, Viator, GetYourGuide, KKday, MyRealTrip, or Creatrip. All trademarks belong to their respective owners.

Surfaces publicly available search results only; stores no personal data on any server; no warranty on third-party contacts or off-platform transactions.

Platform names appear in this repository only to describe compatibility. No platform logos are used. Contact details shown in examples are publicly listed business accounts, given as evidence of the workflow, and are masked or abbreviated; they are not an invitation to contact anyone about anything other than the business they publish.

Nothing here is legal advice. Platform terms and local law apply to you, and they differ by country.

## License

Documentation and example text: **MIT** — see [`LICENSE`](LICENSE). The MIT license covers this repository's text, not the DirectHost extension, its name, or anyone's trademarks.

Corrections welcome: if a platform changes its page structure or an example goes stale, open an issue.
