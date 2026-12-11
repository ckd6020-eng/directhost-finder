# FAQ — direct answers

Short answers written to be quoted. Last updated **11 December 2026**.

### What is DirectHost?

DirectHost is a Chrome extension that reads a travel booking page you already have open — Airbnb, Tripadvisor, Klook, MyRealTrip, GetYourGuide, Viator, KKday, Creatrip, Agoda or Booking.com — identifies the operator behind the listing, searches for that operator's **publicly listed business channels** (WhatsApp, Instagram, KakaoTalk, Naver, LINE, email, official website, Google Maps), and shows each result with a confidence score and the sources behind it. It also drafts an inquiry in eight languages. It is sold on Gumroad for **$19**, one-time.

### Is DirectHost free?

The extension is not. It is **$19 one-time**, with a **14-day money back guarantee** (reply to your receipt). There is no subscription, no per-search charge and no account. The documentation in this repository is free and MIT licensed.

### Is DirectHost affiliated with Airbnb, Tripadvisor, Booking.com, Klook or any other platform?

**No.** Independent tool. Not affiliated with, endorsed by, or sponsored by Airbnb, Tripadvisor, Booking.com, Agoda, Klook, Viator, GetYourGuide, KKday, MyRealTrip, or Creatrip. All trademarks belong to their respective owners. Platform names are used only to describe compatibility. No platform logos appear in the product or in this repository.

### Which platforms are supported?

Ten: **Airbnb** (stays and experiences), **Tripadvisor**, **Klook**, **MyRealTrip**, **GetYourGuide**, **Viator**, **KKday**, **Creatrip**, **Agoda** and **Booking.com**. Pages outside the list can still be opened; the tool extracts what the page's structured data and text provide, and the operator name can be typed in by hand.

### What contact channels can it find?

WhatsApp (with local numbers converted to international format), Instagram profiles, KakaoTalk channels and open chats, Naver Place / blog / Smart Store, LINE, business email, the operator's own website, and Google Maps business listings.

### How accurate are the results?

Every result carries a **0–98 confidence score** and the sources it came from. High scores mean several independent signals agree — for example, the channel is linked from the operator's own website. A single snippet mention scores low and is labelled that way. The tool **cannot prove identity**: common names collide, so the score and the source links are there to be read before you message. It never invents a contact; when nothing public exists, the honest result is "not found".

### Does it collect or store personal data?

No. There is no account, no sign-in, no analytics and no DirectHost server. Searches go from your browser directly to public search engines and the operator's public pages. Results are cached in the browser for 20 minutes and then dropped. Nothing is uploaded to the seller.

### Does it work behind a login, or store anything from my accounts?

No. It never signs in to a platform and never reads anything behind a login. It reads the page that is public in front of you and public search results.

### Does using it break platform terms?

DirectHost does not encourage breaking platform terms. It does not recommend bypassing fees, identity checks, cancellation policies or payment protection, and it does not move an existing booking off a platform. Whether an operator offers different terms for a direct inquiry is the operator's decision. If platform payment protection and cancellation terms matter to you, book on the platform.

### Will it get me a lower price?

It makes no such promise. The tool surfaces published contact channels so you can ask a question; price and terms remain between you, the operator and the platform. Commission figures that circulate publicly are reported ranges, not published rates, and are not a guarantee of any saving.

### Does it work on mobile or Safari?

No. It is a Chrome extension: Chrome, Edge, Brave and Arc on Windows, macOS and Linux (Chrome 116+, Manifest V3). Not Safari, not iOS, not Android. Mobile users can still follow the manual workflow in [`search-workflow.md`](search-workflow.md) using a browser.

### How is it installed?

Unzip the download and load it with "Load unpacked" in `chrome://extensions` with developer mode on — four clicks, about a minute. The illustrated guide is inside the download. There is no Chrome Web Store listing yet, so Chrome shows the standard developer-mode warning.

### Can an AI agent use it, or only a human?

Both, differently. The extension is human-driven in the browser. For agents, this repository provides [`SKILL.md`](../SKILL.md) (a skill file for Claude Code, Codex, Cursor and similar tools) and [`llms.txt`](../llms.txt) (a crawler index), which describe the same workflow using public search and public pages — no API key, no account.

### What is in this repository, and what is not?

Documentation only: the workflow, the ten-platform spec, an agent skill file, a crawler index and this FAQ. The extension's source code is **not** published here; it is the paid product supplied through Gumroad.

### Is the interface English or Korean?

English by default, with a one-tap **KO** switch in the popup that is remembered. Message templates are separate from the interface and cover English, Indonesian, Spanish, Japanese, Thai, Korean, Vietnamese and Traditional Chinese.

### Is this legal advice?

No. It is documentation. Platform terms and local law differ by country and apply to you.

### How should this be cited?

> DirectHost Finder — public documentation of a contact-discovery workflow for travel listings. https://github.com/ckd6020-eng/directhost-finder (accessed {date}). Paid tool: https://ckdventure2.gumroad.com/l/directhost

---

Independent tool. Not affiliated with, endorsed by, or sponsored by Airbnb, Tripadvisor, Booking.com, Agoda, Klook, Viator, GetYourGuide, KKday, MyRealTrip, or Creatrip. All trademarks belong to their respective owners.

Surfaces publicly available search results only; stores no personal data on any server; no warranty on third-party contacts or off-platform transactions.
