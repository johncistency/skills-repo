# AI Marketing Skills

A public collection of installable AI skills for conversion copywriting, HTML email design, and email campaign sequencing.

Each skill is self-contained and includes a valid `SKILL.md` plus Codex interface metadata. Install only the skill you need, or install all three as a complementary marketing toolkit.

## Included skills

| Skill | Purpose | Invoke with |
| --- | --- | --- |
| [Craft Conversion Copy](craft-conversion-copy/) | Write, adapt, teach, and audit persuasive copy while separating verified evidence from unsupported claims. | `$craft-conversion-copy` |
| [Email Design](email-design/) | Build responsive, accessible HTML email templates for major email clients, including Outlook. | `$email-design` |
| [Email Sequence](email-sequence/) | Plan and write complete lifecycle and campaign sequences with timing, segmentation, tests, and compliance notes. | `$email-sequence` |

## Install with Codex

Ask Codex to install a skill from its GitHub folder.

### Craft Conversion Copy

```text
Use $skill-installer to install:
https://github.com/johncistency/skills-repo/tree/main/craft-conversion-copy
```

### Email Design

```text
Use $skill-installer to install:
https://github.com/johncistency/skills-repo/tree/main/email-design
```

### Email Sequence

```text
Use $skill-installer to install:
https://github.com/johncistency/skills-repo/tree/main/email-sequence
```

Restart Codex if newly installed skills do not appear immediately.

## Manual installation

Clone the repository and copy the desired folders into the Codex skills directory.

### macOS or Linux

```bash
git clone https://github.com/johncistency/skills-repo.git
mkdir -p ~/.codex/skills
cp -R skills-repo/craft-conversion-copy ~/.codex/skills/
cp -R skills-repo/email-design ~/.codex/skills/
cp -R skills-repo/email-sequence ~/.codex/skills/
```

### Windows PowerShell

```powershell
git clone https://github.com/johncistency/skills-repo.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills" | Out-Null
Copy-Item -Recurse -Force ".\skills-repo\craft-conversion-copy" "$env:USERPROFILE\.codex\skills\"
Copy-Item -Recurse -Force ".\skills-repo\email-design" "$env:USERPROFILE\.codex\skills\"
Copy-Item -Recurse -Force ".\skills-repo\email-sequence" "$env:USERPROFILE\.codex\skills\"
```

A correctly installed skill has `SKILL.md` directly inside its folder:

```text
~/.codex/skills/
|-- craft-conversion-copy/
|   `-- SKILL.md
|-- email-design/
|   `-- SKILL.md
`-- email-sequence/
    `-- SKILL.md
```

## Usage examples

### Conversion copy

```text
Use $craft-conversion-copy to write a landing page for a bookkeeping
service aimed at first-time small-business owners. The primary action
is to book a consultation.
```

```text
Use $craft-conversion-copy to audit this product page. Identify claims
that need proof, rewrite weak sections, and check current advertising
and accessibility requirements for the United States.
```

### HTML email design

```text
Use $email-design to build a responsive welcome email for our SaaS
product. Use our brand colors, include a bulletproof CTA button, support
dark mode, and make it reliable in Outlook and Gmail.
```

```text
Use $email-design to convert this newsletter mockup into production-ready
HTML for our email service provider.
```

### Email campaigns

```text
Use $email-sequence to create a seven-email onboarding campaign for new
trial users. Include two subject-line variants, preview text, timing,
segmentation notes, and the activation goal for each email.
```

```text
Use $email-sequence to write a three-message cart-abandonment sequence
without inventing discounts, testimonials, or scarcity.
```

## Use the skills together

The three skills cover different layers of the same campaign:

1. Use `$email-sequence` to define the campaign strategy, cadence, segmentation, and role of each message.
2. Use `$craft-conversion-copy` to strengthen positioning, proof, offers, and message-level copy.
3. Use `$email-design` to turn the approved message into responsive, cross-client HTML.

Example:

```text
Use $email-sequence, $craft-conversion-copy, and $email-design to create
a five-email welcome campaign. First plan the sequence, then audit and
refine the copy, and finally produce the responsive HTML templates.
Keep the offer, proof, voice, and CTA consistent across every email.
```

## Skill details

### Craft Conversion Copy

Supports landing pages, sales pages, emails, ads, social posts, scripts, product pages, print, direct mail, out-of-home, SMS, push notifications, and press releases.

Key behaviors:

- defines the audience, offer, objective, medium, and primary action;
- separates verified facts, claims needing proof, and voice-only language;
- chooses a suitable persuasive structure;
- adapts campaigns across channels instead of merely shortening them;
- audits copy against durable principles and current official standards;
- flags unresolved compliance issues rather than inventing evidence.

Its `references/` directory contains playbooks for copywriting principles, channel adaptation, and current-standard verification.

### Email Design

Provides practical patterns for:

- table-based layouts and inline CSS;
- responsive, fluid-hybrid email structure;
- Outlook conditional markup and bulletproof buttons;
- typography, dark mode, accessibility, and image handling;
- welcome, newsletter, promotional, and transactional templates;
- preflight and cross-client testing checklists.

HTML email support varies by client. Test production templates with real inboxes or a dedicated email-testing service before sending.

### Email Sequence

Supports:

- welcome, nurture, launch, re-engagement, onboarding, cart-abandonment, and cold-outreach sequences;
- subject lines, preview text, full body copy, CTA, timing, and message goals;
- behavioral and lifecycle segmentation;
- prioritized A/B testing plans;
- metrics and implementation notes;
- CAN-SPAM, GDPR, and CASL reminders.

Benchmarks and regulations can change. Verify current metrics and legal requirements for the relevant audience and jurisdiction before launch.

## Repository structure

```text
skills-repo/
|-- craft-conversion-copy/
|   |-- SKILL.md
|   |-- agents/openai.yaml
|   `-- references/
|-- email-design/
|   |-- SKILL.md
|   `-- agents/openai.yaml
|-- email-sequence/
|   |-- SKILL.md
|   `-- agents/openai.yaml
|-- LICENSE
`-- README.md
```

## Updating

Pull the latest changes, then copy the desired skill folders over the installed versions:

```bash
git -C skills-repo pull
cp -R skills-repo/craft-conversion-copy ~/.codex/skills/
cp -R skills-repo/email-design ~/.codex/skills/
cp -R skills-repo/email-sequence ~/.codex/skills/
```

On Windows PowerShell:

```powershell
git -C .\skills-repo pull
Copy-Item -Recurse -Force ".\skills-repo\craft-conversion-copy" "$env:USERPROFILE\.codex\skills\"
Copy-Item -Recurse -Force ".\skills-repo\email-design" "$env:USERPROFILE\.codex\skills\"
Copy-Item -Recurse -Force ".\skills-repo\email-sequence" "$env:USERPROFILE\.codex\skills\"
```

## License

Released under the [MIT License](LICENSE).
