# Freelance Lead Sources — where clients actually post "looking to hire"

A working list of **public** places where people ask to hire freelancers, with the exact search
operators and links. Use them manually, or automate the reading (that's what we built:
[HopLeads](https://hopleads.com) — free 25 leads, no card).

> Rule of every channel below: reply within 2 hours of the post. After 24h you are the 40th reply.

## 1. X (Twitter) — live search operators
```
("looking for a" OR "looking to hire" OR "need a") (developer OR designer OR copywriter) -filter:replies
("DM me" OR "email me") ("budget" OR "paid") (freelancer OR contractor) -filter:replies
"hiring" "remote" ("react" OR "nextjs" OR "shopify") min_faves:0
```
Save each as a column in a deck tool, sort by Latest, never Top.

## 2. Bluesky
```
https://bsky.app/search?q=looking%20to%20hire
https://bsky.app/search?q=need%20a%20developer%20paid
https://bsky.app/feeds  → follow "hiring" / "jobs" custom feeds
```

## 3. Hacker News
- **Who is hiring?** — first weekday of every month, `https://news.ycombinator.com/submitted?id=whoishiring`
- **SEEKING FREELANCER / SEEKING WORK** — same monthly thread; search `site:news.ycombinator.com "SEEKING FREELANCER"`
- **Show HN / Ask HN** — people describe a problem and ask for a builder; reply with a specific plan, no pitch deck.

## 4. Remote job boards that allow direct applications
| Board | Why | Link |
|---|---|---|
| Remote OK | public API, fresh | https://remoteok.com/api |
| We Work Remotely | RSS per category | https://weworkremotely.com |
| Remotive | API | https://remotive.com/api/remote-jobs |
| Himalayas | API | https://himalayas.app/jobs/api |
| Jobicy | API | https://jobicy.com/api/v2/remote-jobs |

## 5. Tender / RFP portals (higher ticket, less competition)
- SAM.gov (US federal) — https://sam.gov
- UK Contracts Finder — https://www.contractsfinder.service.gov.uk
- TED (EU) — https://ted.europa.eu
- GeM (India) — https://gem.gov.in
- UN Global Marketplace — https://www.ungm.org

## 6. Local businesses with no website (the easiest sale)
```
OpenStreetMap Overpass → amenity=restaurant|dentist|salon + website missing
Google Maps → "no website" filter, check phone presence
Wikidata → companies in city with no official site (P856)
```
Pitch: a one-page site + Google Business profile. Close rate on "no website" is far higher than cold email.

## 7. Communities where self-promo is allowed (read rules first)
- r/forhire (hire posts only, no links in title)
- r/DesignJobs, r/jobbit, r/freelance_forhire
- Indie Hackers "Looking for a co-founder / freelancer"
- Slack/Discord: Indie Worldwide, Ramen Club, Online Geniuses
- Discord: "hire-me" channels in framework servers (Next.js, Supabase, Shopify Partners)

## 8. Signals that a company is about to buy
- New funding round (Crunchbase free tier) → they hire contractors in 2–6 weeks
- Job post open 30+ days with no hire → they need a contractor now
- Site redesign announced / broken mobile site → pitch a fix
- New location opening (Google Business "coming soon") → site + local SEO

## Scoring your leads (so you don't waste the day)
| Signal | Weight |
|---|---|
| Asked to hire in the last 48h | 30 |
| Budget or rate mentioned | 20 |
| Your exact stack/role named | 20 |
| Public contact route | 20 |
| Tier-1 market / timezone overlap | 10 |

Anything under 70 → skip. That is the whole filter [HopLeads](https://hopleads.com) automates
(public posts → score → 70+ only → reply draft, 1 credit per delivered lead).

## Contributing
PRs with a **public, verifiable** source + why it converts. No paid lists, no scraped emails,
no "buy 10k leads" links.
