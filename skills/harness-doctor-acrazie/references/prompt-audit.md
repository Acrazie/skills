# Prompt audit

## Map what loads

Identify the target surface and model, including skill or agent model overrides if known. Map the instruction sources that actually load (or could load for the requested task): global, ancestor, repository, local, nested or path-scoped rules, imports, skills, custom commands, agents, and plugin prompts. Label each always loaded, scoped, on demand, inactive, or unknown. Prefer a host-native source list; otherwise verify with version-matched docs. Resolve links and imports without opening unrelated targets; report untrusted or out-of-scope targets by path only. Identify tracked, local-only, and managed files separately.

For example, use the [Claude Code memory guide](https://code.claude.com/docs/en/memory) for `CLAUDE.md` and nested discovery; do not assume `AGENTS.md` loads in Claude Code just because it exists. In [Codex](https://developers.openai.com/codex/guides/agents-md), check the global file, override names, and the path from the project root to the launch directory; moving a rule into a child directory does not prove it loads when a root-launched session edits that child.

## Review, then propose small patches

- **Stale facts:** verify named paths, commands, flags, and dependencies against files, manifests, scripts, or official docs. Read the commands; don't run them. Missing generated, ignored, or external files are not by themselves stale. If evidence is insufficient, report uncertainty instead of inventing a replacement.
- **Contradictions:** cite both passages and their effective scopes. Same-scope conflict is different from a valid scoped override. Use Git history for rationale, not as proof that the newest instruction is right. Leave conflicts over safety or intent for a user decision.
- **Duplication:** compare local-only and checked-in guidance by meaning and effective scope. Remove only redundant passages whose replacement is known to load for the same work. Preserve personal overrides and local-only context. A tracked symlink or explicit import to the same canonical source is not an independent copy to trim.
- **Always-loaded bloat:** remove directory maps, stack inventories, or architecture summaries only where the relevant task can recover the same facts from a maintained source. Keep non-obvious constraints, rationale, gotchas, audience and quality requirements. Move subsystem rules to host-supported nested or path-scoped instructions; move repeatable optional workflows to discoverable on-demand skills. Never make mandatory constraints depend on optional skill selection. For shared repositories, verify loading for every affected host before deleting the original; otherwise keep the baseline or propose the move without applying it.
- **Model-specific wording:** flag unnecessary pressure, redundant choreography, and legacy workarounds only when evidence or a test on the target model supports removal. Keep hard guards, documented harness keywords, and rules for demonstrated failures. If the target model is unknown, mark model-specific findings as hypotheses.

For each patch hunk give source lines, evidence, confidence and requested decision. Mark user-scope effects as affecting other projects. For migrations, name which task and launch directory should see the guidance and which should not. Compare always-loaded text before and after (bytes or a labeled token estimate), separately from on-demand text; verify loading rather than claiming savings from file size alone.

Design inspiration: [Flavio Copes’ Doctor Prompt Audit walkthrough](https://flaviocopes.com/claude-code-prompt-audit/) and [Max Nardit’s review of audit findings](https://max.nardit.com/articles/prompt-audit-claude-md).
