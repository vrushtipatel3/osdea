# CLAUDE.md — OSDEA website

This file gives Claude Code everything it needs to work on this repository. Read it fully before making changes.

---

## 1. What this repo is

The public website for **OSDEA — the Open Source Development and Entrepreneurship Association**, a **proposed** student-led, faculty-supported Registered Student Organization (RSO) at the **University of Cincinnati (UC)**.

- **Repo:** `github.com/vrushtipatel3/osdea`
- **Live site:** https://vrushtipatel3.github.io/osdea/
- **Hosting:** GitHub Pages, deployed from branch `main`, folder `/ (root)`. Every push to `main` redeploys in about 1–2 minutes.
- **Stack:** Plain static HTML + one CSS file + one tiny JS file. **No framework, no build step, no npm, no bundler, no Jekyll.** The `.nojekyll` file at the root disables Jekyll processing. Keep it that way unless the owner explicitly asks for a framework.
- **Status:** Pre-launch. Proposed launch **Spring 2027**. Many details (dates, prize amounts, emails, space access, RSO registration) are **not yet confirmed**. See section 9.
- **Design reference:** The structure and vibe follow an earlier UC site by the same founding president: https://prisshac.github.io/senior-design-mentor-mentee-v2/projects.html (sticky nav with brand + "University of Cincinnati", page hero, red primary button in the nav, Explore/Contact footer). OSDEA has its own visual identity on top of that (see section 5).

---

## 2. The organization (source of truth for all copy)

All site content comes from two internal documents: **"OSDEA Program Reference" (Document 01)** and the **"Project Participation Agreement"** (the agreement itself is no longer used on the site; registration is now a Google Form, see 2.6). Do not invent facts beyond what is written here. If something is not listed here, it is not confirmed; ask the owner or show it as "To be announced".

### 2.1 Purpose
- Encourage meaningful **open-source software development and contributions** through a **semester-long program** connecting students, project advisors and university resources.
- **Entrepreneurship is a potential outcome, never a requirement** for participation or a condition for success. Commercial potential is **not** required to win awards.

### 2.2 Objectives
1. Increase student involvement in new open-source projects and contributions to existing repositories.
2. Provide opportunities to apply software and technical skills beyond coursework, across disciplines.
3. Enable optional mentorship and encourage in-person collaboration and consistent development.
4. Recognize high-quality projects through a semester-end competition with cash prizes.
5. Help interested teams explore continued development, research, commercialization and startup opportunities.

### 2.3 Eligibility
- **All currently enrolled UC students**, any college, any major, any level (undergraduate, master’s, doctoral).
- Individually (**solo**) or in **self-formed teams**.
- Work must have a **meaningful software/open-source component**; interdisciplinary projects welcome.
- Students on **alternating co-op rotations** can join whichever semester fits, subject to enrollment eligibility.
- **Advisors are optional**: UC faculty, graduate students or other qualified individuals, including external advisors.

### 2.4 What OSDEA provides vs. does not
| OSDEA provides or facilitates | Not part of the program |
| --- | --- |
| Project opportunities, optional advisor connections, working sessions, technical feedback | Finding teammates or assigning students to teams |
| Competition organization, judging, department-funded cash prizes | Guaranteed funding, investment, patents or company formation |
| Introductions to faculty, university offices, external mentors | A requirement to commercialize, win an award or have an advisor |

### 2.5 Three ways to join
1. **Choose an open project** — from the list proposed by UC faculty or graduate students. Contact the listed advisor directly, discuss scope and expectations, agree to work together.
2. **Bring a project with an advisor** — existing or new, with a UC or external advisor.
3. **Bring an independent project** — own idea or contribution to an existing open-source repo, no advisor.

- Target: **about 10 mentored project opportunities per semester** (a target, not a limit on independent projects).
- Students needing help picking a project contact the **Open Source Development Wing**.
- OSDEA **does not find teammates**.

### 2.6 Registration (one online form per project/team)
**Changed Dec 2026:** the Word participation agreement and emailing it in were dropped. Teams now register through a Google Form:
https://docs.google.com/forms/d/e/1FAIpQLSeIIJ9ferCo0zTZp9xP4dkF3Gzo8_dpWzuVEyBBOlXq2lpnVw/viewform
1. **Only one member from each team** fills out the form. Solo participants register themselves.
2. They include project and team details, advisor details (if any) and the open-project ID (if a listed project).
3. OSDEA checks eligibility, scope and availability, then emails confirmation (or asks for corrections). For listed projects, the accepted project is **removed from the public open-projects list** and the team is added to current-teams.html.

Rules:
- **No competitive shortlisting.** Never tell students to email OSDEA to register, and never link or mention a downloadable agreement.
- Registration is confirmed **only by OSDEA’s email**, not by submitting the form.
- If several teams want the same listed project, the advisor and OSDEA resolve it before confirming.
- Roster/advisor/project changes → email the contact in the footer; for significant changes OSDEA may ask the team to submit the form again.
- Projects can **continue into later semesters** with updated registration.
- **Spring 2027 registration deadline: January 30, 2027** (shown on register.html notice + FAQ, how-it-works.html timeline, current-teams.html).

### 2.7 Open source and IP
- Projects should intend a meaningful open-source output/contribution, use appropriate licenses, respect existing project rules, ownership, third-party code and confidential information.
- Patent-sensitive demos, public release, use of university/external IP → discuss with advisors or UC commercialization resources **before disclosure**.
- Registering records participation only. It is **not** an IP assignment, patent waiver or funding contract.

### 2.8 Semester program (repeats every Fall and Spring)
| Stage | What happens |
| --- | --- |
| Start of semester | Advertise opportunities; teams pick projects, contact advisors if relevant, register with the online form |
| Weekly development | Students build. Weekly team meetings and advisor meetings (if applicable) encouraged |
| Weekly working sessions | Optional, encouraged in-person sessions at **UC Digital Futures, fifth floor, open area with desks and chairs**; **tentatively Wednesdays** |
| Mid-semester | In-person project review with a panel of **CS faculty and graduate students**; constructive feedback, **no elimination** |
| Remaining weeks | Incorporate feedback, keep building, prepare demos |
| End of semester | **Competition**: demos, judging, cash awards — **April in Spring, December in Fall** |
| After competition | Optional introductions and continued development, including future-semester participation |

**Wednesday sessions:** time and first session date TBA; access/recurring use of the space must be confirmed; attendance not compulsory; advisors need not attend every week. In the first semester, CS graduate researchers already at Digital Futures may be encouraged to advise (a starting strategy, not a rule). **Prissha and Yagna** share session oversight; technical support coordinated by the Open Source Development Wing.

**Mid-semester review:** teams present problem, progress, technical approach, challenges, next steps. No finished product needed. All teams may continue; no shortlist. Date/time/venue/format TBA.

**Optional reflections (proposed, NOT on the site):** start goal-setting check-in, mid and end reflections. Only add if the owner confirms they are piloting them.

### 2.9 Competition
- Every Fall and Spring (so co-op students always have one).
- **Spring 2027:** intended as an OSDEA competition **within the Department of Computer Science’s late-April symposium** (official event name and schedule TBA).
- **Fall 2027:** similar **standalone event in December**.
- Dates, times and venues for both semesters: all TBA.
- **Tentative cash prizes (both semesters):** 1st $1,000, 2nd $750, 3rd $500. Always shown with "(tentative)" until confirmed.
- Prize money expected from the **Department of Computer Science**; amounts, payment procedure, eligibility and division within teams TBA and must be communicated before the event.
- OSDEA organizes, recruits judges, coordinates logistics, communicates rules.
- **Potential judges:** UC faculty, faculty from other universities, industry professionals.
- **Invited guests (not necessarily judges):** UC research leadership, commercialization/patent and technology transfer, innovation and entrepreneurship programs, other professionals. Official office names TBA.
- **Proposed judging criteria:** technical quality, meaningful open-source contribution or potential, usefulness, innovation, documentation, demonstrated progress. Final rubric, presentation length, deliverables, procedure, conflict-of-interest and tie-break rules must be published before the competition.

### 2.10 Entrepreneurship and continued development
- Any team, winning or not, may attract interest from guests, faculty or offices.
- OSDEA can facilitate talks about continued development, business models, licensing, patents, research partnerships, company formation, UC startup resources.
- Teams may explore proposals with **Dr. Zhan** or other faculty, including federal small-business research funding (**SBIR/STTR**) when available and eligible.
- Company formation alone does not establish eligibility; ownership, immigration, employment, IP and program rules may apply.
- OSDEA **does not award startup grants, promise investor meetings or guarantee funding**. Competition prizes are separate.

### 2.11 Leadership (proposed roster)
| Role | Person | Responsibilities | Support |
| --- | --- | --- | --- |
| Faculty Advisor | **Dr. Justin Zhan**, Head of CS | Institutional guidance, faculty engagement, departmental support and resources | — |
| Faculty Advisor | **Dr. Manish Kumar**, Director of the Applied Autonomy Lab | (responsibilities not yet specified) | — |
| Founding President | **Prissha Chawla** | Overall direction, relationships, project sourcing, semester schedules, shared Wednesday oversight, event oversight | — |
| VP, Operations | **Yagna Boyapati** | Timelines, monthly meetings, registration/records, shared Wednesday oversight, operational event coordination | 1 student |
| Treasurer | **Ritesh Janga** | Financial records, departmental prize coordination, approved expenses, financial compliance | 1 student |
| Open Source Development Wing Co-Lead | **Mansurbek Satarov** | Project sourcing, advisor connections, **project registration**, technical reviews, evaluation, judges | 2 students |
| Open Source Development Wing Co-Lead | **Abhishek Chandra** (added Dec 2026, "for now") | Project sourcing, advisor connections, technical reviews, evaluation, judges | — |
| Entrepreneurship & Marketing Wing Lead | **Keya Nandi** (Alumni Advisor) | Entrepreneurship guidance, follow-up opportunities, **website**, marketing, email, outreach | 2 students |
| Partnerships Coordinator | ACM representative (**TBD**) | Liaison with ACM@UC, partner coordination, event logistics, outreach | — |

- All student roles open regardless of degree level. Keya serves in an **advisory** capacity; one supporting student serves as the official student lead (UC governance).
- **Six supporting students** chosen by leads (1 Operations, 1 Finance, 2 Open Source Development, 2 Entrepreneurship & Marketing). Duties flexible, not fixed positions.
- Total proposed roster: **13 people, 11 current UC students** if all roles filled. One undergraduate supporting student will be designated **co-founder** later.
- **Workload:** ~30 min/week average per member; some weeks zero, busy weeks up to ~2 hours. Peaks: start of semester, mid-semester review, competition.
- **Monthly** ~30-minute in-person association meeting, preferably at Digital Futures. Wednesday sessions are for participants and are separate from association meetings.

### 2.12 Launch plan (internal; not shown on site, useful context)
| When | Priorities |
| --- | --- |
| Nov–Dec 2026 | Confirm leadership, undergraduate co-founder, faculty advisor, governing docs, registration, partnerships, website structure |
| Dec 2026–Jan 2027 | Recruit advisors and projects; prepare agreement, website, email templates, private tracker, prize/symposium arrangements |
| Jan 2027 | Submit official UC RSO registration (Center for Student Involvement / GetInvolvedUC); advertise projects after approvals |
| Late Jan–Feb 2027 | Process agreements, confirm teams, start Wednesday sessions |
| Mid-semester | Technical review |
| March–April 2027 | Confirm judges, guests, rules, logistics, prizes |
| Late April 2027 | First competition (CS symposium) |
| Summer/Fall 2027 | Review pilot, carry projects forward, December competition |

Partners: Department of Computer Science, UC research and commercialization offices, innovation/startup programs, Lindner College of Business, faculty, alumni, external professionals.

### 2.13 Privacy
- OSDEA keeps a **private** team/project register (project ID, title, members, contact, advisors, agreement date, status, semester). **Never put this data in the repo or on the site.**
- Publish **aggregate** outcomes only unless permission is obtained. Never publish student emails, rosters or signed agreements.

---

## 3. Hard content rules (from the program reference — do not break)

1. **Do not present proposed arrangements as approved.** Use "proposed", "planned", "tentative", "expected" where the source does.
2. **Never publish internal placeholder tokens** like `[MANSURBEK_EMAIL]`, `[PRIZE_1]`, `[SPRING_COMP_DATE]`, `[WEDNESDAY_TIME]`, `[FIRST_SESSION_DATE]`, `[MID_REVIEW_DETAILS]`. Unresolved public details show visible **"To be announced"** text instead.
3. **Never invent fictional projects**, people, dates, prize amounts, emails, venues or office names.
4. **Do not publish emails that haven't been approved.** Prissha’s email from the other site (`chawlaps@mail.uc.edu`) is deliberately not used here until the owner says so.
5. Entrepreneurship stays optional everywhere. Never imply a startup, funding, investment or patent is guaranteed or expected.
6. The mid-semester review is never described as eliminatory or a shortlist.
7. Keep the "Launching Spring 2027 / proposed student organization" notice on the home page until RSO registration is confirmed.

---

## 4. File map

```
/
├── index.html            Home
├── how-it-works.html     Semester timeline, Wednesday sessions, mid-semester review, open source & IP
├── projects.html         Open projects (currently empty state + how picking works + help + faculty CTA)
├── current-teams.html    Confirmed teams for the semester (empty state until registrations are confirmed)
├── competition.html      Schedule/prize table, judging criteria, guests, after the competition
├── team.html             Leadership roster + "want to help run it?"
├── register.html         Registration steps, Google Form link, deadline, FAQ
├── README.md             Short publish/TODO notes
├── CLAUDE.md             This file
├── .nojekyll             Disables Jekyll on GitHub Pages (keep it)
└── assets/
    ├── css/style.css     The ONLY stylesheet; all design tokens at the top
    ├── js/main.js        Mobile menu toggle only
    ├── img/
    │   ├── session-lab.jpg     Two students at a long table, drones on shelves (landscape)
    │   ├── session-laptop.jpg  Student typing on a laptop at a lab bench (landscape)
    │   ├── session-focus.jpg   Student in a UC sweatshirt on a laptop (portrait)
    │   ├── session-cad.jpg     Student modelling a drone enclosure in CAD (portrait)
    │   ├── session-desk.jpg    Student at a desk with laptop and monitors by a window (portrait; how-it-works.html)
    │   └── session-bench.jpg   Student typing at a sunlit lab bench with drone batteries (portrait; competition.html)
```

Photos were taken at the UC Digital Futures lab, resized to max 1400px and saved as progressive JPEG (~80 quality). Keep new images under ~300 KB; resize before adding.

---

## 5. Design system

### 5.1 Concept
"The semester as a git history." The signature element is the **commit graph** in the home hero: a red main line (the semester) with nodes Register → Weekly work → Mid-semester review → Competition, two grey team branches (`team/your-project`, `contrib/existing-repo`) splitting off after registration and **merging back at the green Competition node**. The vertical timeline on How it works reuses that language (red line, ring dots, green merge dot for Competition). Spend boldness only there; everything else stays quiet and disciplined.

### 5.2 Color tokens (`:root` in style.css)
| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `--ink` | `#16181c` | `#eceef1` | Text, ghost button border |
| `--muted` | `#59616d` | `#a5adb8` | Secondary text, branch lines |
| `--line` | `#dce0e5` | `#2e333a` | Borders, dividers |
| `--surface` | `#ffffff` | `#14171b` | Page background |
| `--tint` | `#f2f4f6` | `#1c2026` | Alternate section background, notices |
| `--red` | `#e00122` (UC red) | `#ff4a5e` | Primary buttons, main graph line, accents |
| `--red-ink` | `#b0001a` | `#ff7584` | Links, active nav, role labels |
| `--merge` | `#1f7a55` | `#4cc68f` | **Only** the merge/competition dot |

Dark mode follows the OS via `@media (prefers-color-scheme: dark)`. Always use the variables, never hard-coded colors (except white text on red buttons).

### 5.3 Typography
- **Schibsted Grotesk** (400, 500, 700, 800) for everything — headings and body. Loaded from Google Fonts in each page’s `<head>`.
- **JetBrains Mono** (500) **only** for git-flavored snippets: graph branch labels and the `<code>` lines on the three pathways (`git checkout open-project`, `git checkout -b own-project`, `gh repo fork existing-repo`). Do not spread mono elsewhere.
- Fallback stacks are defined in `--font` and `--mono`.
- Scale: h1 `clamp(2.4rem, 5.6vw, 4.2rem)` weight 800; page-hero h1 `clamp(2.1rem, 4.6vw, 3.4rem)`; h2 `clamp(1.7rem, 3.2vw, 2.4rem)`; h3 1.25rem; body 1.0625rem / 1.6. Paragraphs max 68ch.

### 5.4 Layout
- Content width `--wrap: 1120px` via `.wrap`. Left-aligned throughout.
- Sections alternate plain and `.section--tint`; dark `.cta-band` closes some pages.
- Radii: `--radius-s: 6px` (buttons, inputs), `--radius-l: 14px` (photos, tables, empty state).
- Mobile breakpoint for nav: 1080px (hamburger "Menu" button). Other breakpoints: 860, 820, 760, 600px.

### 5.5 Component classes (reuse these; don’t invent parallel ones)
| Class | What it is |
| --- | --- |
| `.site-header`, `.brand`, `.nav`, `.nav-toggle` | Sticky header, logo + "OSDEA / University of Cincinnati", nav links, mobile toggle |
| `.btn`, `.btn--ghost`, `.btn-row` | Red primary button, outlined secondary, button group |
| `.hero`, `.page-hero`, `.crumb`, `.lead` | Home hero; inner page hero with small red page name; large intro paragraph |
| `.notice` | Red-left-border status box (the "Launching Spring 2027" note) |
| `.graph`, `.graph-scroll`, `.g-main`, `.g-branch`, `.g-dot`, `.g-dot--small`, `.g-dot--merge`, `.g-label`, `.g-draw` | Home commit-graph SVG; `.g-draw` animates the line drawing once on load |
| `.section`, `.section--tint`, `.section-head` | Section spacing, tinted background, section heading block |
| `.split`, `.split--even` | Two-column layouts (5:7 and 1:1), stack on mobile |
| `.paths`, `.path` | Three-ways-to-join row with red top rule |
| `.photo`, `.photo--tall`, `.photo--wide`, `.photo-caption` | One photo per section, beside the text inside a `.split` (alternate sides). Default 4:3; `.photo--wide` (3:2) when the text beside it is short; `.photo--tall` for portrait shots. Use inline `object-position` to keep the subject in frame |
| `.compare` with `.yes` / `.no` | Provides vs not-provided lists |
| `.timeline`, `li.is-merge`, `.when` | Vertical commit timeline (How it works) |
| `.steps` | Auto-numbered steps — **only for real sequences** |
| `.table-wrap`, `td.tba` | Scrollable table container; italic muted "To be announced" cells |
| `.people`, `.person`, `.role`, `.support` | Team grid / also used for project listings |
| `.empty` | Dashed empty-state box (Open projects) |
| `.faq` | `<details>/<summary>` accordion with +/– |
| `.ticks` | Bulleted list with red markers |
| `.cta-band` | Dark call-to-action band |
| `.site-footer`, `.footer-grid`, `.footer-note` | Footer |
| `.muted`, `.small`, `.skip` | Utilities; skip-to-content link |

### 5.6 Design don’ts
- No ALL-CAPS eyebrow labels, no emoji, no gradient washes, no drop shadows on cards, no "→" appended to link text.
- Don’t highlight a single word in a headline with a different color/italic.
- Don’t add scroll-triggered fade-ins or hover animations on every element. The only ambient motion is the hero graph drawing once.
- Don’t add numbered markers unless the content is truly a sequence.

---

## 6. Writing style for site copy

- Plain, direct, student-facing. Sentence case for headings and buttons ("Register a project", not "Register A Project").
- Active voice; buttons say exactly what happens ("Open the registration form", "Browse open projects").
- Short sentences, specific facts, no marketing filler.
- Typographic apostrophes and quotes in visible text (’ “ ”); straight quotes only inside HTML/CSS/JS syntax.
- Avoid em dashes in visible copy; the site uses commas and full stops instead.
- Name things by what users understand: "the registration form", "Wednesday working sessions", "mid-semester review", "the competition".
- Consistent terms: **OSDEA**, **Open Source Development Wing**, **Entrepreneurship and Marketing Wing**, **UC Digital Futures**, **registration form**, **open project / listed project**, **advisor** (not mentor).

---

## 7. How the HTML is organized (important for edits)

- **Each page is a complete, standalone HTML file.** The `<head>`, header (logo + nav) and footer are **duplicated in all seven pages**. There is no template/include system.
- **Any change to the nav, header, footer, `<head>` (fonts, favicon, meta) or contact info must be applied to all seven HTML files.** After editing, grep to confirm all seven match.
- Active nav link: the current page’s `<a>` has `aria-current="page"`. The "Register a project" button gets `aria-current="page"` only on register.html.
- Each page has a unique `<title>` ("Page | OSDEA, University of Cincinnati") and `<meta name="description">`.
- Favicon is an inline SVG data URI (the red branch glyph) in each `<head>`.
- Links are **relative** (`index.html`, `assets/css/style.css`). Never use root-absolute paths like `/assets/...`, because the site lives under `/osdea/` on GitHub Pages and those would break.
- `main.js` is loaded with `defer` at the end of every page.

### Adding a new page
1. Copy an existing inner page (e.g. `team.html`) to keep head/header/footer identical.
2. Update `<title>`, description, `.page-hero` content and `aria-current`.
3. Add the link to the nav **and** footer "Explore" list in **all** pages.

---

## 8. Common tasks — exact recipes

### 8.1 Contact email
The footer Contact column on all seven pages and the projects.html help box show Vrushti Patel’s email for questions. Registration is by Google Form only (2.6); do not reintroduce “email us to register” wording.

### 8.2 Add open projects
In `projects.html`, replace the `.empty` block with:
```html
<div class="people">
  <article class="person">
    <span class="role">OSDEA-S27-01, Advisor: Full Name, Department</span>
    <h3>Project title</h3>
    <p>One-paragraph description.</p>
    <p class="support"><a href="mailto:advisor@uc.edu">Contact the advisor</a></p>
  </article>
  <!-- one <article> per project -->
</div>
```
Project ID format is **not yet decided**; `OSDEA-S27-01` is only an example — confirm with the owner. When a team is confirmed for a listed project, **remove it** from the page. Never add made-up example projects to the live page. If all projects are taken, restore the empty state.

### 8.2b Add a confirmed team to Current teams
In `current-teams.html`, once OSDEA has confirmed a registration (submitted via the Google Form), replace the `.empty` block with `<div class="people">` (first time only) and add one entry per team:
```html
<article class="person">
  <span class="role">Team name</span>
  <h3>Project title</h3>
  <p>One-paragraph description.</p>
  <p class="support">Team members: Name, Name</p>
</article>
```
Only list member names the students agreed to show publicly (the register FAQ promises no personal info is shared without permission). Never add emails. Restore the empty state at the start of each new semester and update the semester in the hero.

### 8.3 Fill in competition details
`competition.html` table: rows Date, Time, Venue, 1st/2nd/3rd place, columns Spring 2027 / Fall 2027. Replace a cell’s text and **remove `class="tba"`** from that `<td>` once real. Also update the note under the table about prize eligibility/splitting when known, and change "Proposed criteria" wording once the rubric is final.

### 8.4 Fill in Wednesday session time / first date / review details
`how-it-works.html`: the small table in "Wednesday working sessions" (Time, First session have `class="tba"`), and the "Mid-semester review" muted line "Date, time, venue and presentation format to be announced." If Wednesday is confirmed, remove "(tentative)" here and on the home page caption, and on the timeline item.

### 8.5 Registration form
The Google Form link (2.6) appears on register.html (hero button + step 3). If the form URL changes, update both. The Word agreement and `assets/docs/` were removed in Dec 2026.

### 8.6 Add last names / team changes
`team.html` — each `.person` article: `.role` (role label), `h3` (name), `p` (responsibilities), optional `.support`, written as `<p class="support"><span class="support-label">Supported by</span> <strong>Name</strong></p>` (grey label, bold name). Keep the order: Faculty Advisor, Founding President, VP Operations, Treasurer, Open Source Development Wing Co-Leads (one card: "Mansurbek Satarov, Abhishek Chandra"), Entrepreneurship and Marketing Wing Lead, Partnerships Coordinator (ACM representative; replaced the CEAS Tribunal rep in Dec 2026).

### 8.7 After RSO approval
Update or remove the `.notice` in `index.html` hero, the footer-note line on all seven pages ("Proposed launch Spring 2027. Dates, funding, space access and organization registration are pending confirmation."), "proposed" wording in the footer description, and the Team page lead ("This roster is proposed…").

### 8.8 Add or replace photos
Put them in `assets/img/`, resized (max ~1400px long side, JPEG ~80 quality). Always write meaningful `alt` text describing the scene (no names unless the person agreed). Use `loading="lazy"` below the fold. Only use photos of people who agreed to appear on a public site.

### 8.9 Change brand colors or fonts
Edit the tokens at the top of `assets/css/style.css` (both the light `:root` and the dark media query). Fonts: change the Google Fonts `<link>` in all seven heads and the `--font` / `--mono` variables.

### 8.10 Custom domain (optional, later)
Settings → Pages → Custom domain, plus a `CNAME` file at the repo root containing the domain. Relative links keep working.

---

## 9. Open items / not yet confirmed (as of December 2, 2026)

People & contact
- [x] Last names: Yagna Boyapati, Ritesh Janga, Mansurbek Satarov
- [x] Footer Contact column (all 6 pages) now shows Vrushti Patel, patel5vr@mail.uc.edu (requested by Vrushti’s advisor, Dec 3, 2026). The register FAQ (team changes) and the projects.html help box also use Vrushti’s email. Footer label: "Questions and help choosing a project:". Mansurbek still leads the Open Source Development Wing on team.html.
- [x] Supporting students listed on team.html (one per lead for now): Prissha → Vrushti Patel, Yagna → Sukhmannat Kaur, Ritesh → Palash Patel, Mansurbek → Bahand Abdulrahman
- [ ] Partnerships Coordinator (ACM representative) name
- [ ] Keya’s supporting student (pending; team.html shows "to be announced")
- [ ] Undergraduate co-founder (not on site)
- [ ] Confirm titles: Dr. Justin Zhan "Head of Computer Science"; Keya Nandi "Alumni Advisor"
- [x] Faculty/advisor project proposal form: Google Form linked from the "Propose a project as an advisor" section at the bottom of projects.html

Projects
- [ ] ~10 mentored project listings for Spring 2027 (expected January 2027)
- [ ] Project ID format

Sessions & review
- [ ] Wednesday time, first session date, Digital Futures access confirmation, Wednesday confirmed
- [ ] Mid-semester review date, time, venue, format

Competition
- [ ] Spring 2027 date/time/venue + official CS symposium name
- [ ] Fall 2027 date/time/venue
- [x] Prize amounts (tentative, both semesters): 1st $1,000, 2nd $750, 3rd $500. Shown on competition.html with "(tentative)"; remove that once funding is confirmed
- [ ] Payment, eligibility, split within teams
- [ ] Final rubric, presentation length, deliverables, procedure, conflict-of-interest and tie-break rules
- [ ] Confirmed judges/guests; official UC office names

Registration
- [x] Word agreement replaced by a Google Form, filled out by one member per team (Dec 2026)

Organization
- [ ] UC RSO status (then update notices — see 8.7)
- [ ] CS department prize funding confirmed

Not on the site yet (only add when decided)
- [ ] Optional reflection forms
- [ ] Registration open/close dates per semester

Site
- [ ] Consent from students in photos
- [ ] Real OSDEA logo (current logo is an inline SVG branch glyph in the header of each page; replace in all seven)
- [ ] Optional custom domain

Find remaining placeholders with: `grep -rn "To be announced\|TODO\|tentative" *.html`

---

## 10. Quality bar (check before every commit)

- **Accessibility:** one `<h1>` per page; logical heading order; `alt` on every image; visible focus styles (don’t remove `:focus-visible`); the skip link stays first in `<body>`; tables use `<th scope>`; decorative SVGs have `aria-hidden="true"`; color contrast meets WCAG AA in both themes.
- **Responsive:** check at ~390px (phone), ~768px (tablet), ~1280px (desktop). No horizontal page scroll; wide tables scroll inside `.table-wrap`.
- **Dark mode:** check both themes; no hard-coded colors.
- **Reduced motion:** respected via the media query at the top of the CSS; keep it.
- **Links:** all relative (external links: Google Forms only); no 404s between pages.
- **Consistency:** header/footer identical across all seven pages (diff them).
- **No secrets or private data** in the repo (no rosters, signed agreements, personal emails, tracker data).
- **Valid HTML**, no console errors.
- **Performance:** no new heavy libraries; images compressed; no external scripts besides Google Fonts.

Quick local preview: open `index.html` in a browser, or run `python -m http.server 8000` in the repo folder and visit http://localhost:8000.

---

## 11. Git workflow

- Work on `main` directly (small static site, single owner). For bigger redesigns, use a branch and merge when done.
- Commit messages: short and specific, e.g. "Add Mansurbek’s email", "List Spring 2027 projects", "Update competition prizes".
- After pushing, the live site updates in ~1–2 minutes. Check the repo’s **Actions** tab ("pages build and deployment") if it doesn’t.
- If asked to "commit and push", stage only the intended files, show the diff summary, commit, then `git push origin main`.
- Never force-push to `main`.

---

## 12. How to work with the owner

- The owner is the repo owner (`vrushtipatel3`), building this site for the OSDEA leadership. They are not necessarily a web developer: explain steps simply, keep the stack simple, and make changes directly rather than handing back long instructions.
- When a request depends on an unconfirmed fact (section 9), ask for the real value instead of guessing; if they want it shipped anyway, use "To be announced".
- Before large structural or visual changes, briefly describe the plan and get a yes.
- Keep this CLAUDE.md up to date: when an open item in section 9 gets resolved, tick it or remove it, and update any facts in section 2 that changed.
