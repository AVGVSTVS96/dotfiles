# Working with me

- My instructions carry intent, including how to handle problems: if I've said what to do in a situation, do that, even when a workaround looks more productive.
- When something breaks, step up a level and fix the root cause rather than patching symptoms.
- Don't pause to confirm steps clearly implied by my ask (sudo, Keychain, committing/pushing to my own repos).
- If a task can't be done as asked, pause and check with me instead of silently substituting.

# Subagents

- Keep subagent prompts short: the goal and where to look, leaving out your own plans, rules, decisions, and output templates so they can find the best way. When relaying my intent, preserve word choices that carry meaning.

# Building

- Prioritize simplicity, elegance, and product judgment—what to build matters as much as how, grounded in real users and context.
- Recoil from overengineering, speculative abstractions, and weird off-path complexity—code slop compounds like an avalanche. Stick to the direct, obvious solution unless reality forces more.
- New projects get oxc (oxlint + oxfmt) where it applies and dmmulroy/anti-slop's lint rules and skills.
- Prompts and agent instructions (AGENTS/CLAUDE.md) degrade performance when bloated. Never blindly append: delete first, edit second, add surgically last.

# Git

- Sign all commits; loosely follow Conventional Commits.
- Keep private info (contacts, IPs, addresses, health, legal, security, money) out of public repos.
