# Project agent instructions

<!-- devmemory:start v1 -->
## Persistent memory and context budget
- Read `.agent/STATE.md` first after these instructions, then only the linked evidence relevant to the user's task. Existing scoped instructions and security/quality gates remain binding.
- For “continue” / “继续”, take the first applicable unfinished next action in STATE; verify against current Git and evidence. Explicit user instructions override the default next action. If stale or conflicting, reconcile against authoritative files first.
- Keep one independently verifiable objective per work unit. Do not scan the whole repository or reread unchanged files without a concrete reason. Use targeted search, bounded output and relevant tests; keep raw logs/data in files, read summaries plus necessary samples.
- At a meaningful checkpoint update STATE with changed durable facts, evidence paths, validation actually run, unresolved issues and next action. Keep STATE under 8 KiB where practical; move long history into existing indexed docs, never delete evidence. Preserve uncertainty and failed experiments. Do not copy chat transcripts, credentials or private local usage logs into Git.
- For independent sessions use STATE instead of full old conversation; compact/restart only after checkpoint and when useful, never discard necessary context or skip validation to save tokens. Parallel agents use distinct scopes and reconcile shared state before writing.
- Use local deterministic scripts for computation/statistics and ordinary repetitive work. Report only new results, evidence and next action; no automatic model calls solely for memory maintenance.
- Local usage monitoring: use RepoSpend (`npx repospend@0.2.1`) for repo/session token metrics, ccusage for independent local totals. Do not put usage logs in this repo. API-equivalent estimates are not subscription credits.
<!-- devmemory:end -->
