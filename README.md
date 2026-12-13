# FounderReach

**Write founder outreach that starts with genuine fit, not a generic cold-email template.**

FounderReach is an AI skill for students, fresh graduates, and job seekers reaching out to startup founders, CEOs, and hiring leads about internships, full-time roles, or exploratory conversations.

It reviews the candidate's evidence, researches the company and founder when tools are available, checks whether there is a credible connection, and drafts three distinct outreach approaches.

## What it does

- **Builds a candidate profile** from a resume, LinkedIn information, GitHub repositories, portfolio, or project notes.
- **Researches the target** using available public sources and clearly marks facts, interpretations, and unknowns.
- **Checks candidate–company fit** before writing. If the fit is weak, it says so rather than inventing a connection.
- **Drafts three approaches:** Direct & High-Signal, Value-First & Project-Led, and Warm & Founder-Aware.
- **Can also help with** LinkedIn connection notes, follow-up messages, and revisions.

## Install the skill

1. Download the latest **`FounderReach-Installable-Skill.zip`** from the repository's [Releases](../../releases) page.
2. Open Claude and go to **Settings → Capabilities → Skills** (the exact labels may vary by Claude version/account).
3. Choose the option to upload or add a skill, then select the downloaded ZIP.
4. Enable FounderReach and start a chat with your resume or background and the company you want to contact.

The installable ZIP contains the `founderreach/` skill folder with its `SKILL.md` and required reference files. Do not upload the whole GitHub source ZIP as the skill if your skill uploader expects a standalone skill package.

## Use it

Give FounderReach any useful combination of:

- Your resume or a short summary of your experience
- LinkedIn profile text, GitHub profile/repositories, or portfolio
- The target company website and founder/CEO name or public profile
- The role you're interested in and any relevant availability or location details

You do not need every item to get started. If a LinkedIn page cannot be accessed, paste the relevant profile text instead.

## Built-in principles

- No invented projects, metrics, responsibilities, founder interests, company facts, or hiring signals.
- Clear separation between verified facts, reasonable interpretations, and unknown information.
- A real fit check before drafting; weak matches are not dressed up as strong ones.
- Drafting only: FounderReach does not send emails or contact anyone by itself.
- No promises of guaranteed opens, replies, or interviews.

## Repository structure

```text
FounderReach/
├── README.md
└── founderreach/
    ├── SKILL.md
    ├── LICENSE.txt
    └── references/
        ├── candidate-analysis.md
        ├── candidate-company-matching.md
        ├── company-analysis.md
        ├── email-frameworks.md
        ├── follow-up-strategy.md
        ├── founder-research.md
        ├── github-analysis.md
        ├── linkedin-outreach.md
        ├── personalization-rules.md
        ├── quality-evaluation.md
        └── role-positioning.md
```

## License

FounderReach is released under the [MIT License](founderreach/LICENSE.txt).
