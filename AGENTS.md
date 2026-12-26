# Agent instructions

## UI quality review

This is a headless utility. Apply the following guidance only to existing user-facing documentation, command help or diagnostic output; do not add a UI or modify RouterOS behavior, firewall rules, or operational procedures for presentation reasons.

- Start with the intended audience, primary task, existing product conventions and relevant design references. Make the next action, current status and important information easy to find; remove repeated wording and ornaments without losing useful content.
- Keep typography, spacing, color, components and interaction states consistent. Preserve usable keyboard and touch navigation where relevant, visible focus, accessible contrast, and clear loading, empty, success, and failure feedback.
- Prefer small, justified changes; seek owner approval for major structural redesigns. Keep established behavior, permissions, data handling and contracts intact.
- Verify the actual rendered experience against a before/after baseline at appropriate screen sizes and run functional and accessibility regression checks. For text-only interfaces, exercise representative help, status and error output instead; use redacted or synthetic examples and report anything unverified.

Adapted from [Karan's UI quality review principles](https://x.com/itsmeekaran/status/2136545118132011385).
