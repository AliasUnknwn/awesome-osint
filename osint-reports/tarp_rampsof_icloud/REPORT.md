# OSINT Report: tarp_rampsof@icloud.com

| Field | Value |
| --- | --- |
| **Case ID** | `OSINT-EM-tarp_rampsof_icloud` |
| **Target** | `tarp_rampsof@icloud.com` |
| **Authorization** | Investigation requested by operator (stated OSINT task) |
| **Collection window** | 2026-12-02 (UTC); next-step pass same day |
| **Classification** | Open-source / public data only |
| **Analyst** | Cursor cloud agent |

---

## 1. Executive summary

Target is a **syntactically valid Apple iCloud Mail address** (`local@icloud.com`). MX for `icloud.com` resolves to Apple mail infrastructure (`mx01/mx02.mail.icloud.com`).

**No public identity, social profile, code commit, paste, news article, or business listing** was found that publishes this exact email or the username `tarp_rampsof` as an owned account with attributable personal data.

**Holehe** (where not rate-limited) returned **no positive “email used” hits**; it confirmed the address is **not registered** on multiple major services (see §5). **Maigret** username sweep across 500+ sites returned **no verified accounts** (one MusicBrainz hit was a **false positive / 404**).

**Next-step pass (see §11):** Hudson Rock reports **no info-stealer association**; LeakCheck public + h8mail free sources report **no breach/compromise hits**; mailcheck.ai confirms MX/professional mailbox provider metadata (not mailbox existence); direct SMTP RCPT to Apple **timed out** from this host; `@me.com` / `@mac.com` variants show the same Holehe negatives. Weak brand pivot: **rampsofamerica.com** (GoDaddy, created **2024-11-22**, “Launching Soon”) — **no proven link** to this email.

**Mailbox existence on Apple** remains **unknown**. Owner identity remains **unresolved**.

**Confidence:** High for format/domain/MX and no indexed public footprint; Medium for “no free-source breach/stealer hit”; Low for Apple-side mailbox status and owner identity.

---

## 2. Normalization & parsing

| Field | Value |
| --- | --- |
| Email (normalized) | `tarp_rampsof@icloud.com` |
| Local-part | `tarp_rampsof` |
| Domain | `icloud.com` |
| Provider | Apple iCloud Mail / Apple Account ecosystem |
| Hide My Email relay? | **No** (those use `@privaterelay.appleid.com`) |
| Possible alias vs primary | Could be primary **or** one of up to three `@icloud.com` aliases |
| Legacy siblings to check | `tarp_rampsof@me.com`, `tarp_rampsof@mac.com` (only if account predates modern iCloud eras) |

### Local-part linguistics

| Tokenization | Notes |
| --- | --- |
| `tarp` + `_` + `rampsof` | Underscore split |
| Possible reading **“tarp ramps of …”** / **“tarp / ramps of”** | Matches industrial **truck tarp / tarp-return-ramp** vocabulary and also **skate mini-ramp + tarp cover** hobby language |
| Distinctiveness | Medium–high; uncommon invented handle |

Related vanity domains probed (no A/NS records observed this run): `tarpramps.com`, `tarpsof.com`, `rampsof.com`, `tarp-ramps.com`, `tarprampsof.com`, `tarp-rampsof.com`.

---

## 3. Domain / mail infrastructure

| Check | Result |
| --- | --- |
| MX | `10 mx01.mail.icloud.com.` / `10 mx02.mail.icloud.com.` |
| SPF | `v=spf1 redirect=_spf.icloud.com` |
| Syntax + deliverability (library) | `email-validator` accepted domain as deliverable |
| Gravatar (MD5 `cb9fe155a73985bbbe67486948aab207`) | **404** — no public Gravatar profile |

---

## 4. Open-web & username footprint

### 4.1 Exact-match web search

Queries for `"tarp_rampsof@icloud.com"`, `tarp_rampsof`, and close variants returned **no indexed pages** naming this account. Hits were generic tarp/ramp industry or Reddit skate-ramp tarp threads — **not** this handle.

### 4.2 Platform username probes (`tarp_rampsof`)

| Platform | Result |
| --- | --- |
| GitHub user / API | **404** not found |
| GitHub commit search `author-email:` | **0** commits |
| GitLab | Bot wall / inconclusive |
| Keybase | **404** |
| Twitter / X | **404** |
| Steam `/id/` | **Error / profile not found** |
| Pastebin `/u/` | **404** |
| Instagram | Login wall; mobile API **Page Not Found** |
| Pinterest | API message **User not found** |
| Twitch | Generic site shell — **no profile evidence** |
| Telegram `t.me/tarp_rampsof` | Contact stub with **default** Telegram logo, **empty** description — **no public profile content** (likely unused or non-attributable) |
| Spotify user URL | **404** |
| Duolingo email lookup | `{"users":[]}` |
| Mastodon.social search | No accounts |
| PyPI | Challenge page / inconclusive |
| MusicBrainz (Maigret) | Claimed hit → **404 Editor not found** (false positive) |
| Venmo / Cash App / About.me / Linktree | Not found / empty |

### 4.3 Maigret summary

- Database: 16,668 sites; top-511 scan + retries  
- **Verified accounts:** 0 (after discarding MusicBrainz false positive)  
- Bot-protection error rate noted (~14% on retry batch)

---

## 5. Email registration checks (Holehe)

Holehe checked ~121 sites. Most returned **rate limit `[x]`**.  

**Legend line only** produced a `[+]` string — **no authentic “email used” positives** were recorded.

### Confirmed **not registered** (`[-]`) — selected

Adobe · Amazon · Archive.org · Docker · Envato · Flickr · Gravatar · HubSpot · LastPass · Office 365 · Proton Mail (`protonmail.ch`) · Spotify · Twitter · Wattpad · Zoho · and others listed in analyst capture `/tmp/email_osint/holehe2.txt`.

**Implication:** This iCloud address has **not** been used (or not detectable) as a signup email on those services. It may still be an active Apple mailbox used only inside Apple’s ecosystem, or a newly created / rarely used alias.

### Breach / reputation APIs

| Source | Result |
| --- | --- |
| Have I Been Pwned API | **401** — API key required (not available this environment) |
| Emailrep.io | Returned HTML landing page (no machine-readable free JSON) |
| Paste dump search host | DNS failure this run |

**Breach status: unknown** (tooling-limited), not “clean.”

---

## 6. Identity attribution

| Attribute | Finding |
| --- | --- |
| Owner legal name | **Unresolved** |
| Phone / address | **Unresolved** |
| Employer / business | **Unresolved** (semantic link to tarp/ramp industry is **hypothesis only**) |
| Social graph | **None found** |
| Apple Account display name | **Not publicly available** |

---

## 7. Analytic notes & hypotheses

1. **Privacy posture:** Pattern is consistent with a **low-public-footprint Apple identity** (iCloud-only mail, no third-party signups detected on Holehe negatives).
2. **Handle semantics:** `tarp` + `rampsof` may be occupational (truck tarp systems / return ramps) or recreational (covering a skate ramp). Neither hypothesis is evidenced by records tied to this email.
3. **False friends:** Industrial sites selling “tarp return ramps” and Reddit “tarp over mini-ramp” threads are **topical noise**, not subject hits.
4. **Telegram stub:** Presence of a `t.me/tarp_rampsof` URL with default branding is **weak**; do not treat as confirmed Telegram user without in-app resolution.

---

## 8. Remaining next steps (need keys / access)

Completed free/next-step work is in **§11**. Still blocked without credentials or first-party data:

1. **HIBP / DeHashed / LeakCheck paid API** (full breach corpus)  
2. **Paid interactive SMTP verifier** that can reach Apple (Hunter credits, Reacher, EmailHippo) — this host’s port-25 probes timed out  
3. **Epieos / OSINT Industries** licensed dashboards  
4. First-party correlation: CRM, tickets, invoices, Apple Business Manager  
5. Lawful process to Apple (not OSINT)  
6. Continued monitoring of `"tarp_rampsof@icloud.com"` / `tarp_rampsof` / `rampsofamerica.com`

---

## 9. Sources & tooling

- Python `email-validator`, `dnspython` / `dig` (MX/SPF)
- Gravatar hash lookup
- Holehe (`megadose/holehe`) — including `@me.com` / `@mac.com` variants
- Maigret 0.6.7
- h8mail (free/public sources)
- Hudson Rock Cavalier free OSINT API
- LeakCheck public API
- mailcheck.ai email metadata API
- Direct HTTP probes: GitHub, Steam, Telegram, Instagram, Pinterest, Twitch, Duolingo, Mastodon, Spotify, etc.
- WHOIS/whois.vu for `rampsofamerica.com`
- Cursor WebSearch / WebFetch
- Apple Support documentation on `@icloud.com` / `@me.com` / `@mac.com` aliases

---

## 10. Artifacts

| Artifact | Path |
| --- | --- |
| This report | `osint-reports/tarp_rampsof_icloud/REPORT.md` |
| Machine-readable summary | `osint-reports/tarp_rampsof_icloud/findings.json` |

---

## 11. Next-step pass results (executed)

### 11.1 Breach / stealer / paste

| Source | Result |
| --- | --- |
| **Hudson Rock** `search-by-email` | **Not associated** with a computer infected by an info-stealer; `stealers: []` |
| **LeakCheck** public API | `{"success": false, "error": "Not found"}` |
| **h8mail** (free/public) | **Not Compromised** / no results (Scylla down; Hunter public API error) |
| **HIBP** | API key required / web 403 from this environment — **not completed** |
| **DeHashed / IntelX** | Auth or 405 — **not completed** |

### 11.2 Deliverability / existence

| Source | Result |
| --- | --- |
| **mailcheck.ai** | `mx: true`, provider iCloud (professional grade), `disposable: false`, `public_domain: true`, `spam: false`, `alias: false` — **domain/MX hygiene only**, not RCPT proof |
| **SMTP** to `mx01/mx02.mail.icloud.com:25` | **Timeout** from this host (Apple/network filtered) |
| **Hunter Email Verifier** | UI requires interactive free check; automated scrape did not return a status for this address |
| **WhoisXML email API** | API key required |

### 11.3 Legacy Apple domains

Holehe on `tarp_rampsof@me.com` and `tarp_rampsof@mac.com`: **no authentic `[+]` hits**; same style of `[-]` negatives (Amazon, Spotify, Twitter, Gravatar, Office365, Proton, etc.).

### 11.4 Semantic business pivot — `rampsofamerica.com`

| Field | Value |
| --- | --- |
| Site | https://rampsofamerica.com/ — **“Launching Soon”** + email signup |
| Registrar | GoDaddy.com, LLC |
| Created | **2024-11-22** |
| Expires | **2027-11-22** |
| NS | `ns59/ns60.domaincontrol.com` |
| A | `76.223.105.230`, `13.248.243.5` (GoDaddy parking/builder pattern) |
| Link to target email | **Not established** (no WHOIS email, no site contact using `tarp_rampsof@icloud.com`) |
| Corp filings named “Ramps of America” | **No clear active match**; do not confuse with FL **ON RAMP OF AMERICA INC** (inactive) or **RAMPS, LLC** / Amramp |

Treat as a **low-confidence naming hypothesis** only (`rampsof` ≈ “ramps of”).

### 11.5 Outcome of next-step pass

- Strengthens assessment that the address has **minimal third-party / stealer / free-breach exposure**
- Still **does not name an owner**
- Still **does not prove** the iCloud mailbox is live
- Remaining high-value moves require **paid APIs** or **first-party records**

**Disclaimer:** Public OSINT only. Negative results are time-bound and tool-limited. Do not treat unresolved Apple mailbox status as proof of non-existence.
