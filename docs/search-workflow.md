# The search workflow — step by step

This is the manual version of what the DirectHost extension automates. It takes a public listing and returns the operator's self-published business channels, with the evidence for each. It uses nothing but a browser, public search and the operator's own public pages.

Time per listing: about three to five minutes. Most of it is spent confirming the operator name, not searching.

---

## Step 0 — Decide what question you are answering

Write down the actual question before searching. It changes which channel you need:

| If the question is… | The best channel is usually… |
|---|---|
| "Can we start two hours earlier?" | WhatsApp or KakaoTalk — instant, and operators answer between tours |
| "Is a private group possible, and what does it include?" | Website contact form or email — needs a written answer |
| "Is this photographer available on our date?" | Instagram DM or WhatsApp |
| "Does the villa have a late checkout?" | The property's own site or phone |
| "Is this the real operator or a reseller?" | The provider field plus the operator's website "about" page |

A short message on a messaging app beats a long email. Name the listing, the date, the headcount, and ask one or two things.

## Step 1 — Extract the four fields from the page

Product title, **operator name**, city, price (optional). Use [`platforms.md`](platforms.md) for where each platform hides the operator.

Show the extracted fields back to the user before searching. This catches the common error — searching the product title instead of the operator — before it costs three wasted searches.

## Step 2 — Build the search terms

Keep the operator name **exactly as written**, including its language. Add the city only when the name is common; adding the country helps when the city name repeats across countries (Tulum, Mexico vs Tulum, Philippines).

| Goal | Query |
|---|---|
| Instagram | `"{operator}" instagram` · `site:instagram.com "{operator}"` |
| WhatsApp | `"{operator}" "{city}" whatsapp` · `"{operator}" wa.me` |
| Official site | `"{operator}" official site` · `"{operator}" "{city}" tours` |
| Email | `"{operator}" "@{guessed domain}"` after the domain is known |
| Korea, KakaoTalk | `"<업체명>" 카카오톡 채널` · `"<업체명>" 오픈채팅` |
| Korea, Naver | `"<업체명>" 네이버 플레이스` · `"<업체명>" 블로그` |
| Korea, booking | `"<업체명>" 예약 문의` · `"<업체명>" 전화번호` |
| Indonesia | `"{operator}" kontak` · `"{operator}" nomor whatsapp` |
| Mexico / Spain | `"{operator}" contacto` · `"{operator}" número whatsapp` |
| Thailand | `"{operator}" ติดต่อ` · `"{operator}" เบอร์โทร` |
| Japan | `"{operator}" 問い合わせ` · `"{operator}" 予約` |
| Vietnam | `"{operator}" liên hệ` |

Two searches are usually enough: one for Instagram or the official site, one for WhatsApp or the local messaging channel. Do not run ten.

## Step 3 — Take one hop into the operator's own site

When a plausible domain appears, open it once and read:

- the **footer** — the business's own social and messaging links live there;
- the **contact** page — phone, WhatsApp, email, address;
- the **about** page — legal company name, which resolves name collisions;
- the **header** — Instagram and KakaoTalk icons.

This single hop is the strongest evidence available: a channel the operator links from its own site is effectively confirmed. It also reveals channels no search would surface, such as a KakaoTalk channel that has no indexable page.

Stop at one hop. Do not crawl the site, and do not follow the operator's clients, partners or staff.

## Step 4 — Classify and discard

Accept: business website on the operator's own domain; Instagram business profile; `wa.me` / `api.whatsapp.com` link; `pf.kakao.com` / `open.kakao.com`; Naver Place, blog or Smart Store; `line.me`; a business email on the operator's domain; a Google Maps business listing.

Discard: the platform itself; travel directories and aggregators that mirror platform content; resellers and affiliates; blog posts that mention the business without linking it; `linktr.ee`-style hubs as a final answer (follow them, then classify what is inside); personal accounts with no business link; anything that only exists behind a login.

## Step 5 — Normalise

**Phones.** Convert to international format using the operator's country code:

| Country | Local | International |
|---|---|---|
| Indonesia | `0812-9290-0070` | `+62 812 9290 0070` |
| Mexico | `984 140 7870` / `+52 1 984 …` | `+52 1 984 140 7870` |
| Thailand | `081 234 5678` | `+66 81 234 5678` |
| Korea | `010-1234-5678` | `+82 10-1234-5678` |
| Japan | `090-1234-5678` | `+81 90-1234-5678` |

**Duplicates.** Merge on the same last nine digits; two spellings of one number are one contact.

**Handles.** Strip post, reel and story paths — the profile is the contact. Note when a handle is a lookalike rather than an exact match.

## Step 6 — Score with evidence

| Tier | Rule |
|---|---|
| High | linked from the operator's own domain, **or** two independent sources agree |
| Medium | one search result is the channel itself, with the name and city matching |
| Low | snippet-only mention, inferred handle, or a name common in that city |

Also record the source URL for every value. If a value has no source URL, it does not go in the answer.

**Downgrade** when: the profile name differs without explanation; the account is personal with no business link; the only hits are directories; the number is truncated; the account has been inactive for years; the same name has two plausible businesses in the same city.

**Upgrade** when: the profile bio names the business or the city; recent posts come from the same place; the domain matches the business name; the phone's country code matches the country of the operator.

## Step 7 — Write the inquiry

Rules that keep it useful and uncontroversial:

- Say which listing you found them on. It tells them where you came from and lets them answer accurately.
- Give date and headcount in the first line.
- Ask at most two questions.
- Write in the operator's language, in a register that fits (Korean 존댓말, Indonesian `Halo`, Spanish `Hola`).
- Say you are happy to book through the platform if that is easier for them. It removes the "is this person trying to cut us out" hesitation and leaves the commercial decision with them.
- No pressure, no haggling script, no request to hide the booking from the platform.

A workable structure: greeting → who you are → the listing and date → the two questions → "happy to book through the platform" → thanks and your name.

## Step 8 — Report, including the gaps

Minimum output: operator, platform, city, the channels with tier and source, and what was not found. If nothing solid turned up, say "no public business channel found; the operator appears to trade only through the platform" — and, if the user wants, suggest asking the operator through the platform's own message thread.

---

## Anti-patterns

| Anti-pattern | Why it fails |
|---|---|
| Searching the product title instead of the operator | Returns the platform's own pages and resellers |
| Accepting the first Instagram hit for a common name | Very often a different person in the same city |
| Taking a phone number from a directory that mirrors the OTA listing | The directory scraped it; the number is often the platform's, not the operator's |
| Treating a link hub as the answer | It is a routing page; the accounts inside are the contacts |
| Reporting a contact without its source | Unverifiable, and impossible to correct later |
| Retrying a blocked search engine five times | The block is deliberate; switch to the manual links or the operator's site |
| Messaging an operator to ask them to cancel a platform booking and rebook privately | Puts the operator in breach of their agreement; never suggest it |
| Presenting a masked or guessed number as confirmed | Worse than "not found" |

## Privacy and terms

- Copy only business channels, not personal accounts. When a report is shared publicly, mask part of a phone number.
- Do not store the collected contacts in a spreadsheet or database as a contact list; this is a per-request lookup, not data collection.
- Do not collect in bulk across listings, hosts or categories.
- Platform terms differ and can restrict off-platform contact. Passing on a public business channel is one thing; arranging to move a booking around a platform's payment or cancellation terms is another, and this workflow does not do it.
- Content on the operator's site belongs to them; quote a line, do not republish their pages.

---

Independent tool. Not affiliated with, endorsed by, or sponsored by Airbnb, Tripadvisor, Booking.com, Agoda, Klook, Viator, GetYourGuide, KKday, MyRealTrip, or Creatrip. All trademarks belong to their respective owners.

Surfaces publicly available search results only; stores no personal data on any server; no warranty on third-party contacts or off-platform transactions.
