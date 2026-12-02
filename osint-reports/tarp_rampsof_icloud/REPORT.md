# OSINT Report: tarp_rampsof@icloud.com

| Field | Value |
| --- | --- |
| **Case ID** | `OSINT-EM-tarp_rampsof_icloud` |
| **Target** | `tarp_rampsof@icloud.com` |
| **Authorization** | Investigation requested by operator (stated OSINT task) |
| **Collection window** | 2026-12-02 (UTC) |
| **Classification** | Open-source / public data only |
| **Analyst** | Cursor cloud agent |

---

## 1. Executive summary

Target is a **syntactically valid Apple iCloud Mail address** (`local@icloud.com`). MX for `icloud.com` resolves to Apple mail infrastructure (`mx01/mx02.mail.icloud.com`).

**No public identity, social profile, code commit, paste, news article, or business listing** was found that publishes this exact email or the username `tarp_rampsof` as an owned account with attributable personal data.

**Holehe** (where not rate-limited) returned **no positive “email used” hits**; it confirmed the address is **not registered** on multiple major services (see §5). **Maigret** username sweep across 500+ sites returned **no verified accounts** (one MusicBrainz hit was a **false positive / 404**).

**Mailbox existence on Apple** could **not** be confirmed or denied from open sources (Apple does not expose a public deliverability/existence API). Absence of public footprint does **not** prove the mailbox is unused.

**Confidence:** High for format/domain/MX; High for “no indexed public footprint of this string”; Low for Apple-side mailbox status and owner identity (**unresolved**).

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

## 8. Recommended next steps (authorized / lawful)

1. **HIBP / DeHashed / LeakCheck** with licensed API keys for breach correlation  
2. **Paid email verification** (Reacher, EmailHippo, etc.) for SMTP-level existence (still imperfect for catch-all / Apple greylisting)  
3. **Epieos / OSINT Industries / similar** dashboard lookups if licensed  
4. First-party correlation: CRM, Apple Business Manager, support tickets, invoices mentioning this address  
5. If lawful process exists: Apple legal request channels (not OSINT)  
6. Monitor for future indexing of `"tarp_rampsof@icloud.com"` and `"tarp_rampsof"`

---

## 9. Sources & tooling

- Python `email-validator`, `dnspython` / `dig` (MX/SPF)
- Gravatar hash lookup
- Holehe (`megadose/holehe`)
- Maigret 0.6.7
- Direct HTTP probes: GitHub, Steam, Telegram, Instagram, Pinterest, Twitch, Duolingo, Mastodon, Spotify, etc.
- Cursor WebSearch / WebFetch
- Apple Support documentation on `@icloud.com` / `@me.com` / `@mac.com` aliases

---

## 10. Artifacts

| Artifact | Path |
| --- | --- |
| This report | `osint-reports/tarp_rampsof_icloud/REPORT.md` |
| Machine-readable summary | `osint-reports/tarp_rampsof_icloud/findings.json` |

**Disclaimer:** Public OSINT only. Negative results are time-bound and tool-limited. Do not treat unresolved Apple mailbox status as proof of non-existence.
