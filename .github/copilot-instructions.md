# GitHub Copilot Instructions

Repository discovery expects Copilot to locate this file for repository-wide instructions. The authoritative policy is [AGENTS.md](../AGENTS.md); this adapter does not duplicate it.

- Before implementation, explicitly inspect this file and [AGENTS.md](../AGENTS.md), then report which instructions were available, loaded, inspected, and verified. Do not infer loading or compliance from discovery alone.
- Apply `AGENTS.md` when it is loaded; a link or file presence does not prove loading or adherence.
- Use repository instructions before user instructions only where the host's precedence rules permit; resolve conflicts by asking the human owner.
- Load detailed standards and templates only when relevant to the current task.
- Verify instruction loading and behavior in the active VS Code/Copilot environment before claiming compatibility.
- Never report agent completion as human acceptance.

These instructions guide Copilot but do not replace testing, review, or human approval.
