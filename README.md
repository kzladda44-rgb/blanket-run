# 🧣 Blanket Run

**Sardi me kisi ko garam rakho.** Blanket Run connects people who want to donate
blankets and jackets in winter with the collection points and communities that
need them most — and lets local volunteers claim and complete the pickups.

Built for **Winter Hacks (WeMakeDevs × AWS)**, December 2026.

**Live app:** https://blanket-run.pages.dev/ · **AI Helper (Amazon Bedrock via PartyRock):** https://partyrock.aws/u/kzl10037587/4azczv7vEmLI/Blanket-Run-Helper-for-Winter-Donations

> **Honest demo note:** this build stores entries only in your browser
> (`localStorage`). The pre-loaded entries are clearly labelled **sample** —
> no real donations are moved by this demo yet.

## The problem

Every winter, two things happen in the same city at the same time:

- Households have extra blankets, quilts and jackets sitting in cupboards.
- Night shelters, railway-station help desks and mohalla drives are short of
  exactly those things — and donors don't know *where* the need is most urgent
  or *how* to get items there.

Donation drives usually run on scattered WhatsApp forwards. Blanket Run puts
the three sides — **donors, needs, volunteers** — on one simple board.

## Features

- **❤️ Donate** — offer a blanket/quilt/jacket/sweater/caps/shawl with quantity,
  city, area and how a volunteer should reach you (drop-off, WhatsApp or call).
- **📍 Needs Board** — collection points and community requests, urgent needs
  (people sleeping outside tonight) sorted to the top. Anyone running a
  shelter or drive can post a need.
- **🛵 Volunteer pickups** — claim a pickup near you, coordinate with the
  donor, drop it at the nearest collection point, mark it delivered.
- **Live counters** — donations offered, open needs, pickups done.
- **Works offline-ish** — single HTML file, no build step, data persists in
  `localStorage`, fully mobile-friendly.

## How AWS is used

**Blanket Run Helper — an AI agent on Amazon Bedrock, built with PartyRock.**
PartyRock is AWS's no-code AI app builder powered by Amazon Bedrock. The helper
takes a donor's city/area and what they want to give, and replies with:

1. What is most needed right now (blankets vs jackets vs caps…) and why,
2. The kind of collection point to look for nearby (night shelter, station
   help desk, community hall) and what to check before going,
3. A short, practical packing/handover checklist.

Try the AI helper: **https://partyrock.aws/u/kzl10037587/4azczv7vEmLI/Blanket-Run-Helper-for-Winter-Donations** *(link added after publishing)*

The split is deliberate: the foundation model (Amazon Bedrock via PartyRock)
handles guidance and conversation; the deterministic board logic (donations,
needs, pickup states) runs in auditable client-side code. PartyRock needs no
AWS account and no credit card, which makes it genuinely accessible to
student builders.

## Tech

- HTML / CSS / vanilla JavaScript — one file (`index.html`), zero dependencies
- `localStorage` persistence; core logic written as pure, testable functions
- Amazon Bedrock via PartyRock for the AI helper agent

## Screenshots

<!-- Add screenshots here before submission: Donate tab, Needs Board, Volunteer tab -->

| Donate | Needs Board | Volunteer |
| --- | --- | --- |
| _screenshot_ | _screenshot_ | _screenshot_ |

## How to run

Just open `index.html` in any browser. Or serve it:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Roadmap

- Real backend (accounts, verified collection points, city-wise boards)
- Map view of needs and pickups
- Hindi-first interface
- SMS/WhatsApp alerts for urgent needs near a donor

---

*Estimates and sample entries are labelled as such. Final handover always
depends on the collection point's own rules — please call ahead.*
