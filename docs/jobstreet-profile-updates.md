# JobStreet PH Profile — Review & Updates

Reviewed and fixed 2026-08-04 · `ph.jobstreet.com/profile/me`
21 profile search appearances · Profile visibility: Standard

---

## 🔴 Two serious problems, not one

### 1. The NDA client, again — in two places

Named in full in Career history, **and** in the attached resumé (a 5-page pre-Atlas PDF).
Downloaded and text-extracted the attached file: the client appeared on line 23, alongside
the dead phone number `+63 992 896 3516`.

Both fixed. The role now reads **"Private SaaS Platform (Client under NDA)"**, and the old
PDF was **deleted** from the resumé list, not merely superseded.

### 2. You appeared to hold two jobs simultaneously

Both of these were marked **"Still in role"**:

| Role | Showed as | Should be |
|---|---|---|
| Analyst II ERP, DXC Technology | Aug 2023 – **Present (3 yrs 1 mo)** | Aug 2023 – **Dec 2025** |
| Full Stack Developer, ACE | Oct 2025 – **Present (11 months)** | Oct 2025 – **Jan 2026** |

To a recruiter this read as two concurrent full-time jobs, neither of which is current —
while your actual current role, Atlas, was missing entirely. There is now exactly **one**
"Present" role, and it is the right one.

---

## ✅ Applied and verified live — 2026-08-04

| Field | Before | After |
|---|---|---|
| **NDA client** | Named in full | **"Private SaaS Platform (Client under NDA)"** |
| **Attached resumé** | 5-page pre-Atlas, named client, dead phone | Current 2-page CV; **old file deleted** |
| **DXC** | "Present" | Ends **Dec 2025** |
| **ACE** | "Present" | Ends **Jan 2026** |
| **Atlas Geotech** | Absent | **Feb 2026 – Present**, full description |
| **Phone** | 9533221805 | **9096116995** |
| **Location** | Iligan City, Lanao del Norte | **Cagayan de Oro, Misamis Oriental** |
| **Summary** | "ERP Application Specialist… LLM/RAG" | Rewritten, Atlas-first (700-char limit) |
| **Skills** | No Python/FastAPI/AWS/Docker | **Python Programming, FastAPI, PostgreSQL, Amazon Web Services, Docker, Terraform** added |
| **Profile photo** | Empty placeholder | Added — same headshot as the portfolio |

**Verified live:** `ndaLeak:false`, `ndaLabel:true`, `atlas:true`, `presentRoles:1`,
`python:true`, `fastapi:true`, `cdo:true`, `iligan:none`.

### Notes

**The phone here was a third distinct number.** JobStreet had `9533221805` — not your
current number, and not even the stale `992 896 3516` that Indeed and the old CVs carried.
Worth checking anywhere else you have a profile.

**Summary has a hard 700-character limit.** The first save silently failed because the
draft was 240 over; the final version is 675. If you edit it, watch the counter.

**JobStreet offered to auto-import a duplicate Atlas role** from the newly uploaded CV.
Declined — the role was already added manually with the fuller description.

---

## ☐ Still worth doing

**The Tech Academy dates disagree with your CV.** JobStreet says Mar 2025 – Sep 2025;
your CV says Jan 2025 – Jun 2025. I did not guess which is right — tell me and I will
align it.

**ASAP's company field is mangled:** `ASAP RoadWorthy BuiltwithReactTS&ExpressTS` — the
tech stack got pasted into the company name. Cosmetic, but it looks careless.

**No languages listed**, which JobStreet flags in its own profile-strength meter.

---

## Cross-platform status

The NDA client name is now removed from every surface checked: portfolio, public CV,
LinkedIn, OnlineJobs.ph, Hubstaff, Wellfound, Indeed, and JobStreet.

**The one remaining exposure is the public repo's git history** — CV revisions in
`koushin07/miko-portfolio` still name the client. Fixing it means rewriting history and
force-pushing, which needs your explicit go-ahead.

---

## ⚠️ Live re-verification (2026-08-22)

Checked `ph.jobstreet.com/profile/me`. Name (Cañares with the ñ), location, career
history (Atlas Present-only, ACE end date Jan 2026, Emport Jan–Apr 2025), NDA-anonymized
role, and skills all still match this doc's fixes. Still-open items are still open, as
expected: **ASAP RoadWorthy company field is still mangled** ("ASAP RoadWorthy
BuiltwithReactTS&ExpressTS"), the **Tech Academy date conflict is unresolved** (JobStreet
still shows Mar–Sep 2025 vs the CV's Jan–Jun 2025), and **no languages are listed**.

**New finding:** the Personal Summary opens with "Full-stack developer with three years'
experience building production systems for **regulated, data-heavy work**" — the same
retired positioning phrase found live on LinkedIn's headline and Wellfound's bio during
this same pass. Not edited.

Also noticed (not previously flagged): the Education section has a duplicate "BSc
Information" entry pulled from the resume, sitting alongside the existing "Bachelor of
Science in Information Technology" entry, with an "Add to Profile / Don't include"
prompt still unresolved.

---

## ✅ Pushed live (2026-08-22)

Personal summary's opening line updated to match the portfolio's positioning — "regulated,
data-heavy work" replaced with "AI, SaaS & Automation" — rest of the summary unchanged.
Verified live.

**Re-verified 2026-09-03:** summary fix holding. New observation: **Salary expectation is set to PHP 60,000/month** — well below the rates set elsewhere (OnlineJobs ₱96,800/mo equivalent, Wellfound $45,000/yr). Not changed — your call whether to raise it.

---

## ✅ Role change pushed live (2026-11-13)

- **Personal summary** — "Currently building…" replaced with "Most recently built…" (Atlas)
  plus the NDA platform; trimmed to fit JobStreet's 700-character cap.
- **Atlas Geotech** — dates were already Feb – Nov 2026; description rewritten in past tense.
- **Private SaaS Platform (Client under NDA)** — end **Apr 2026 → Oct 2026**, description
  rewritten (NDA-safe).
- ☐ The attached resume file is still the old CV — replace it with `public/Miko-Canares-CV.pdf`.

**Wording fix (2026-11-13, later the same day):** "Sole engineer" removed from the NDA role
(Miko's contracted title is Lead Full-Stack Developer). Now reads "Designed, built and ran a
self-hosted legal-document automation platform…" plus a bullet "Led development of the
client's main document product…" (product name withheld under NDA). Summaries that said
"was sole engineer" now say "was lead (full-stack) developer". Verified live, no "sole
engineer" left on the page.

## 2026-11-23 — CV file

Uploaded `public/Miko-Canares-CV.pdf` (124 KB, Atlas Feb–Nov 2026 + NDA lead role Jan–Oct 2026).
JobStreet made it the Default resumé. The previous `Miko-Canares-CV.pdf` (added ~Jul 2026) is
still saved as a second, non-default resumé — delete it from "Add or manage resumés" if wanted.
