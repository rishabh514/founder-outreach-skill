# Email Quality Check

Run this structured evaluation internally on **every** drafted email before presenting output to the user.

> **Important:** These scores measure **editorial quality and factual integrity**, NOT predicted open or reply rates. Never display a score as a probability of getting a response.

## 1. Ten-Dimension Editorial Rubric (0–2 per dimension, Max 20)

Score each dimension strictly:
- `0` = Missing, inaccurate, or violates a core rule
- `1` = Partially effective, slightly generic, or could be tighter
- `2` = Sharp, verified, natural, and directly serves the outreach goal

| # | Dimension | What `2` Looks Like |
|---|---|---|
| 1 | **Personalization** | Specific to this founder/company without feeling creepy or templated. |
| 2 | **Candidate Relevance** | Immediately clear why *this* candidate fits *this* role or problem space. |
| 3 | **Evidence Quality** | Includes at least one concrete, verifiable proof point (project, metric, shipped deliverable) with accurate ownership. |
| 4 | **Company Relevance** | Grounded in what the company actually builds/sells—not generic startup praise. |
| 5 | **Opening Strength** | First 1–2 sentences earn attention with zero unnecessary opening lines or cliché greetings. |
| 6 | **Clarity** | Purpose, sender identity, and ask are obvious in a 10-second mobile scan. |
| 7 | **Brevity** | Within target word range (70–130 words default); zero bio-dump or filler. |
| 8 | **Authenticity** | Sounds like a sharp, respectful human—zero AI clichés, zero over-the-top flattery. |
| 9 | **CTA Quality** | Exactly one clear, low-friction ask proportional to the relationship and hiring evidence. |
| 10 | **Factual Accuracy** | 100% of candidate and company claims trace directly to supplied material or verified sources. |

## 2. Issues that require a rewrite (Automatic Mandatory Revision)

Regardless of total score, an email **fails automatically** and MUST be rewritten before output if ANY of the following occur:
1. **Factual Accuracy < 2:** Any invented metric, unverified founder reference, or unsupported company claim.
2. **Inflated Ownership:** "Worked on" rewritten as "led," "architected," or "built from scratch."
3. **Fake Hiring Signal:** Implies or states the company is hiring without a verified, dated source.
4. **Fabricated Pain Point:** Claims the company has a bug, bottleneck, or roadmap gap that was not verified.
5. **generic AI-sounding wording Violation:** Contains banned filler ("I hope this email finds you well," "passionate," "esteemed," "synergy," empty flattery).
6. **Multi-Ask Overload:** Contains more than one primary ask or demands a long meeting upfront.
7. **Strategy Collapse:** Two or more of the three email versions use the same opening hook and structure with only wording tweaks.
8. **Missing Gap Disclosure:** Research was thin or LinkedIn was blocked, yet the Outreach Brief fails to note it.

## 3. Revision Threshold & Loop

- **Passing bar:** Total score **>= 17/20**, **zero** Hard-Fail Vetoes, and **no dimension scored 0**.
- **If a draft scores < 17 or triggers a veto:** Identify the exact failing dimension(s), revise the draft internally, and re-check until it passes—never hand an unrevised failing draft to the user.
- **Final read-through:** Check word count, subject length, generic wording, unnecessary links, and any placeholders before presenting the drafts.
