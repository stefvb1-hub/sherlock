# OSINT recon note — handle `alphalane07`

**Date:** 2026-08-17
**Method:** Sherlock v0.16.0 (installed from this repo, `pip install -e .`), run against the
built-in 475-site database, followed by manual verification of every raw hit.
**Scope:** Read-only checks of public profile URLs. No login, no scraping of private data,
no automation beyond what Sherlock and a handful of manual `curl`/API checks do by default.

## 0. Environment constraint (read this first)

The sandbox this scan ran in enforces an egress allowlist at the network-proxy layer. Direct
probes of 19 major platforms Sherlock checks — Twitter/X, Instagram, TikTok, Reddit, Pinterest,
Stack Overflow, Medium, dev.to, Twitch, Steam, Telegram, Keybase, Behance, Dribbble, Flickr,
SoundCloud, Spotify, YouTube — all failed with `403` at the CONNECT stage (`gateway answered 403
to CONNECT (policy denial)`), confirmed via the proxy's own status endpoint. Only dev-infra
domains (github.com, gitlab.com, package registries, etc.) pass through cleanly.

**Consequence:** Sherlock could not actually reach ~97% of the sites in its database from this
environment. It does not report those as errors by default — a blocked/failed request and a
genuine "not found" are both just... not printed. So the raw "2 results" Sherlock returned is not
a real coverage number; it's whatever survived a heavily filtered network path, and (see below)
even those two didn't hold up under manual check. **This is a full-coverage scan in name only.**
A real run needs to happen from an unrestricted network — the results below should be treated as
a methodology dry-run, not a completed recon.

## 1. Raw Sherlock output

```
[+] Wikidot: http://www.wikidot.com/user:info/alphalane07
[+] furaffinity: https://www.furaffinity.net/user/alphalane07
```

Re-running produced an inconsistent result (only Wikidot on the second pass) — itself a signal
that these "hits" are network noise, not stable detections.

## 2. Manual verification of the raw hits — both are false positives

Sherlock's detector for both sites is `errorType: "message"` — it fetches the profile URL and
declares the account **claimed** unless a specific "not found" string appears in the response
body (Wikidot: `"User does not exist."`; FurAffinity: `"This user cannot be found."`). It does
**not** check the HTTP status code.

Direct re-check:

| Site | Direct curl result | Real meaning |
|---|---|---|
| wikidot.com/user:info/alphalane07 | `HTTP 403` | Bot-protection/WAF page, not the real profile HTML — never contained the "not found" string, so Sherlock defaulted to "claimed" |
| furaffinity.net/user/alphalane07 | `403`, CONNECT tunnel rejected | Blocked by the sandbox's own egress policy before it ever reached FurAffinity — same failure mode, same false "claimed" |

**Conclusion: zero verified "account exists" hits from the Sherlock run.** Both positives are
artifacts of a blocked/challenged request being misread as a successful profile fetch — this is
a known Sherlock failure mode on sites that gate with a WAF or interstitial instead of a clean
404.

## 3. Supplementary manual checks (sites reachable from this sandbox)

| Site | Check | Result |
|---|---|---|
| GitHub | `github.com/alphalane07` (HTML) | `403` — bot-detection block, inconclusive either way |
| GitHub | REST API | Not usable here — this session's GitHub API access is scoped to the configured repo (`stefvb1-hub/sherlock`) only, arbitrary user lookups are rejected by the proxy |
| GitLab | `gitlab.com/api/v4/users?username=alphalane07` | `[]` (empty) — **real negative signal**: no GitLab account registered under this exact handle |

GitLab's is the only fully trustworthy data point from this session: it's a clean API call
against an unrestricted endpoint with an unambiguous machine-readable answer.

## 4. Clusters

None. With zero surviving positive hits there is nothing to cluster, and nothing to call a
generic-name collision vs. a dormant shell — that triage only starts once there's at least one
confirmed profile with visible content (bio, avatar, join date) to compare against another.

## 5. Confidence rubric (for use once real data exists)

| Level | Criteria | What would raise it | What would lower it |
|---|---|---|---|
| **High — likely same person** | Same distinctive handle on ≥2 platforms **and** matching non-generic signal (identical bio text/links, same avatar image, cross-links between the profiles) | A profile's bio linking directly to another hit; reused avatar hash; consistent real name | Any one signal contradicts (different name, avatar clearly different subject) |
| **Medium — plausible, unconfirmed** | Distinctive handle reused, but profile is thin (no bio/avatar) or only one corroborating signal | Activity timestamps clustering around the same period across platforms; matching writing style/topics | Long dormancy with zero content; handle format common enough to be coincidental |
| **Low — generic-name collision** | Handle follows a common pattern (name+digits, e.g. `firstnamelastname07`) on a high-volume platform, no distinguishing content | N/A — treat as noise unless strong corroboration appears | — |
| **Unverifiable / dormant shell** | Account exists (per platform) but is empty, private, or the fetch was blocked | Any successful content fetch | Persisted blank state over a long observation window |

Applied here: nothing clears even "Low" — there is no confirmed existing account to rate.

## 6. Leads worth manual review

1. **Wikidot & FurAffinity** — re-check from a network that isn't policy-blocked. If either
   genuinely resolves to a 404/"not found" page (likely, given the false-positive mechanism
   above), drop them; if a real profile renders, triage it fresh.
2. **GitHub** — the HTML block was a bot-detection 403, not a verdict. Worth a manual browser
   check of `github.com/alphalane07` since GitHub is high-signal for a dev-adjacent handle and
   wasn't actually resolved either way here.
3. **Re-run Sherlock end-to-end from an unrestricted host** — this environment's egress policy
   makes it structurally incapable of a real sweep; treat this session's output as a
   methodology/tooling validation, not a completed recon.

## 7. Explicit caveats

- **False-positive risk is high and already materialized twice in this run** — both raw hits
  were network artifacts, not real detections. Don't trust a bare `[+]` line from Sherlock
  without a manual re-check, especially on sites using WAF/interstitial pages.
- **A thin or blocked result is not proof of absence.** Nothing here should be read as "alphalane07
  doesn't exist on Twitter/Instagram/etc." — those checks never actually ran; they were blocked
  before leaving the sandbox.
- All checks performed were read-only GETs against public profile URLs — no auth, no write
  actions, no bulk/aggressive scraping.
