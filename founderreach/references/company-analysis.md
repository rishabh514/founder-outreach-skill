# Company Analysis

Research the target company thoroughly before matching or drafting. Adapt research depth to available tools—never fabricate findings when browsing is unavailable or restricted.

## 1. Tool-Availability Gating

- **If web search / fetch tools are available:** Prioritize primary sources in the order below and capture URLs and dates for material facts.
- **If web tools are unavailable:** Rely strictly on user-provided descriptions, links, or pasted copy. Explicitly set `Research confidence: Low` (or `Medium` if the user pasted rich primary material) and list unverified details under `Material unknowns`.

## 2. Primary Source Priority

1. **Official Company Website:** Homepage, product/feature pages, pricing/customer pages, docs/API pages.
2. **About & Team Pages:** Mission, team size/composition, founders, engineering/product culture.
3. **Careers Page & Verified Job Listings:** Active roles, tech stack mentioned in JDs, internship mentions, posting dates.
4. **Official Changelog / Blog / Launch Announcements:** Recent product releases, engineering blog posts, Product Hunt / YC / funding announcements (with dates).
5. **Reputable External Coverage:** Tech press, podcasts, or investor announcements—secondary to primary sources.

## 3. Company Intelligence Brief Schema

Extract and structure:
- **What the company actually builds:** Plain-language product description (avoid repeating vague marketing slogans like "reimagining the future of X").
- **Target customers & use case:** Who pays for it and what concrete workflow it solves.
- **Product & technical direction:** Observable stack, integrations, AI/infra/UX focus, or recent shipped features.
- **Company stage & approximate scale:** Pre-seed/seed (small team, founder-led hiring, generalist bias), Series A/B (scaling product & specialized roles), or growth-stage (structured hiring, team leads).
- **Verified hiring signals:** Specific open roles, internship postings, or founder hiring posts—**with source and date**.
- **Material unknowns:** Everything not established (e.g., whether they take interns, internal stack, team bandwidth).

## 4. source notes (Mandatory)

Classify every company and founder insight internally before moving to Matching:
- **`Verified`:** Directly stated by a primary or reputable source (include source/date when available).
- **`Reasonable Interpretation`:** A cautious, logical inference from verified facts (must never be presented as a stated fact).
- **`Unknown`:** Not confirmed by any source.

**Example:**
- `Verified`: Company docs show a REST API for automated invoice extraction (source: official docs).
- `Reasonable Interpretation`: Candidate's PDF-parsing pipeline in Python is technically adjacent to their core workflow.
- `Unknown`: Whether the company is hiring summer interns or experiencing extraction accuracy bottlenecks.

## 5. Strict Anti-Fabrication Rules

- **Never claim a company is hiring** based solely on recent funding, headcount growth, or a generic "Careers" link. Only reference hiring if a specific, verified role or hiring announcement exists.
- **Never invent company pain points** ("I noticed your onboarding is slow" or "you must be struggling with scale") unless the company publicly stated it or the candidate made a concrete, verifiable technical observation on a public product.
- **Never cite stale launches as "recent"** without checking dates.
