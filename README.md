# Craft Conversion Copy

An installable AI skill for writing, adapting, teaching, and auditing persuasive copy with research-led direct-response principles and current channel standards.

The skill supports landing pages, sales pages, emails, ads, social posts, video and audio scripts, product pages, print, direct mail, out-of-home, SMS, push notifications, and press releases. It separates verified facts from unsupported claims, adapts campaigns to the chosen medium, and finishes substantive work with a practical quality checklist.

## What it does

- Defines the audience, offer, conversion objective, medium, and primary action.
- Separates verified facts, claims that need proof, and voice-only language.
- Selects a suitable persuasive structure without exposing a rigid formula.
- Produces finished copy before supporting analysis.
- Adapts one campaign across different channels instead of merely shortening it.
- Audits the result against durable copywriting principles.
- Checks current official platform, accessibility, disclosure, and regulatory standards when browsing is available.
- Flags assumptions and unresolved compliance issues instead of inventing evidence.

## Install with Codex

Ask Codex:

```text
Use $skill-installer to install the skill from:
https://github.com/johncistency/skills-repo/tree/main/craft-conversion-copy
```

Restart Codex after installation if the skill does not appear immediately.

## Manual installation

Clone the repository, then copy the skill folder into your Codex skills directory.

### macOS or Linux

```bash
git clone https://github.com/johncistency/skills-repo.git
mkdir -p ~/.codex/skills
cp -R skills-repo/craft-conversion-copy ~/.codex/skills/
```

### Windows PowerShell

```powershell
git clone https://github.com/johncistency/skills-repo.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills" | Out-Null
Copy-Item -Recurse -Force ".\skills-repo\craft-conversion-copy" "$env:USERPROFILE\.codex\skills\"
```

The installed folder should contain `SKILL.md` directly:

```text
~/.codex/skills/craft-conversion-copy/SKILL.md
```

## Use it

Invoke the skill explicitly with `$craft-conversion-copy`, or make a request that matches its description.

Examples:

```text
Use $craft-conversion-copy to write a landing page for a bookkeeping
service aimed at first-time small-business owners. The primary action
is to book a consultation.
```

```text
Use $craft-conversion-copy to audit this product page. Identify claims
that need proof, rewrite the weak sections, and check current advertising
and accessibility requirements for the United States.
```

```text
Use $craft-conversion-copy to adapt this campaign into a welcome email,
three paid-social ads, an SMS message, and a 30-second video script.
Keep the offer and proof consistent across every format.
```

```text
Use $craft-conversion-copy to teach me how to improve these headlines.
Explain the principle behind each edit and suggest a useful A/B test.
```

## Helpful inputs

The skill can infer minor details, but stronger inputs produce stronger copy:

- objective and primary call to action;
- audience and awareness level;
- offer, price, terms, guarantee, and differentiator;
- verified product facts, research, testimonials, and performance data;
- channel, placement, geography, jurisdiction, and length constraints;
- brand voice, prohibited language, and required disclosures.

When important evidence is missing, the skill uses explicit placeholders rather than fabricating proof, results, testimonials, urgency, or scarcity.

## Repository structure

```text
craft-conversion-copy/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── current-standards.md
    ├── handbook-principles.md
    └── medium-playbook.md
```

- `SKILL.md` contains the core workflow and triggering description.
- `agents/openai.yaml` provides Codex interface metadata.
- `references/handbook-principles.md` covers research, frameworks, proof, offers, and editing.
- `references/medium-playbook.md` covers channel-specific adaptation.
- `references/current-standards.md` guides live verification against official sources.

## Current-standard checks

Rules for advertising, email, search, accessibility, disclosures, and platform distribution can change. For publication-ready work, allow the agent to browse and ask it to state:

- the date checked;
- the platform, market, and jurisdiction;
- the official sources consulted;
- unresolved legal, policy, or accessibility issues.

The skill provides a structured review, not legal advice or a guarantee of platform approval.

## Updating

Pull the latest repository changes and replace the installed folder:

```bash
git -C skills-repo pull
rm -rf ~/.codex/skills/craft-conversion-copy
cp -R skills-repo/craft-conversion-copy ~/.codex/skills/
```

On Windows PowerShell:

```powershell
git -C .\skills-repo pull
Remove-Item -Recurse -Force "$env:USERPROFILE\.codex\skills\craft-conversion-copy"
Copy-Item -Recurse -Force ".\skills-repo\craft-conversion-copy" "$env:USERPROFILE\.codex\skills\"
```

## License

Released under the [MIT License](LICENSE).
