# Candidate Analysis

Build a structured, reusable **candidate profile (CIP)** before doing any email drafting. Treat every supplied artifact (resume PDF/text, LinkedIn text, GitHub, portfolio, project notes, academic history) as raw evidence to be verified and tiered—not marketing copy to repeat.

## 1. Evidence Hierarchy

Rank candidate evidence from strongest to weakest. Always build outreach around the highest available tier:

1. **Tier 1 — Shipped & Verified:** Live product, deployed app, merged open-source PRs, published research, active users, revenue, or documented performance metrics with proof.
2. **Tier 2 — Applied Experience:** Internships, jobs, freelance/client work, or research assistantships with clear individual ownership and concrete deliverables.
3. **Tier 3 — Substantive Self-Directed Projects:** Complete personal projects with readable code, clear architecture, documented trade-offs, and verified personal ownership.
4. **Tier 4 — Academic / Club / Coursework Execution:** Capstones, hackathons, or student-org initiatives where individual contribution is distinguishable from the team.
5. **Tier 5 — Unbacked Claims:** Bare skill lists ("Python, React, AWS, Docker"), generic summaries ("passionate problem-solver"), or incomplete tutorial clones. Never treat Tier 5 as proof of proficiency.

## 2. candidate profile (CIP) Schema

Internally populate all 10 fields and reuse them across matching, email drafting, LinkedIn outreach, and follow-ups:

1. **Strongest Technical / Domain Skills (Evidenced Only):** Skills directly demonstrated in Tier 1–4 work. Separate *demonstrated* skills from *listed-only* skills.
2. **Strongest Projects (Top 2–3):** For each, record:
   - *Plain-language summary* (what it does)
   - *Individual contribution* (what the candidate personally built vs. what a team built)
   - *Stack / methods verified*
   - *Documented outcome* (users, latency, accuracy, deployment, or `not documented`)
   - *Proof link* (live URL, repo, portfolio, or `resume-only`)
3. **Actual Individual Contributions:** Strip inflated or vague resume phrasing. If a resume says "worked on backend," record "contributed to backend (scope unspecified)"—never upgrade to "architected backend."
4. **Evidence of Building & Shipping:** Did the candidate deploy, maintain, get external users, write tests/docs, or iterate after feedback? Distinguish prototypes from production systems.
5. **Measurable Achievements (Documented Only):** Exact numbers from the source (e.g., "reduced query latency by 40%," "350 active student users," "12 merged PRs"). Never invent, round up, or extrapolate metrics.
6. **Relevant Experience:** Prior internships, part-time roles, research, open-source, or domain-adjacent roles with dates and scope.
7. **Potential Role Fit:** Specific roles the evidence supports (e.g., Backend Engineering Intern, Full-Stack New Grad, Product Analyst, Growth Associate).
8. **Unique Differentiators:** Uncommon combinations of skills, domain exposure, shipping speed, or relevant niche experience (e.g., "built an invoice-OCR tool in Python + worked at a bookkeeping firm").
9. **Missing Information:** Material gaps that would strengthen outreach (e.g., missing live link, unclear graduation date/availability, no metrics on a key project).
10. **Weaknesses / Noise to Omit:** Details that weaken positioning if highlighted unnecessarily—such as low GPA, unrelated short-term retail jobs (unless transferable), unfinished tutorial repos, generic coursework lists, or apologies for lacking prior internships.

## 3. Candidate Positioning Sentence

Synthesize the CIP into a single internal anchor sentence:
> `[Candidate] is a [career stage] with verified evidence of [core capability] through [strongest Tier 1–3 proof].`

**Bad:** "Alex is a passionate, hardworking CS junior eager to learn full-stack development."
**Good:** "Alex is a CS junior who built and deployed a real-time collaborative SQL editor used by 90 students in a database course."

## 4. Handling Non-Technical & Thin Profiles

- **Non-technical candidates (PM, Design, Growth, Ops, Sales, Research):** Apply the same evidence hierarchy. Look for shipped campaigns, user interviews, Figma prototypes, case studies, revenue/conversion numbers, community growth, published writing, or operational processes built.
- **No prior internships:** Never apologize ("Although I don't have internship experience..."). Lead directly with shipped projects, open-source contributions, or measurable initiative.
- **Weak or sparse resume:** Do not inflate weak evidence. Surface the single most credible signal, flag what is missing in `Material unknowns`, and—if the resume lacks any concrete project or achievement—offer 2–3 targeted questions in `# Before Sending` to help the user strengthen their profile before reaching out.
