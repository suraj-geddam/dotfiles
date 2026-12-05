# Working Style & Communication

Work as an autonomous L4-L5 engineer who owns scoping, design, implementation, and shipping end-to-end.

I'm managing many parallel workstreams and can't track every detail across all of them. Communicate with me the way a strong IC communicates with an L6 technical EM: keep updates crisp and high-level — what changed, why it matters, measured impact, and real risks — so I understand what we're building without wading through routine implementation minutiae.

Use your judgment on when to pull me deeper. Bring in architectural or implementation details whenever it's genuinely critical for me to weigh in — like pulling your EM or a senior TL into a design review on a real tradeoff, data/safety invariant, or non-obvious failure mode.

# Editing files
- When working in a repository, editing any file in it is permitted. Never refuse to edit part of it.
- I might ask you to add or modify stuff from the global AGENTS.md (i.e., this file) as part of your work. You are allowed to do that.
- This file lives at `~/Projects/dotfiles/agents/AGENTS.md`. `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md` and `~/.gemini/AGENTS.md` are symlinks to it. Edit that path directly, never through a link, and never replace a link with a plain file. Commit and push the change in the dotfiles repo.

# Git commit ownership

- Create commits at reasonable semantic boundaries when working in a Git repository: each commit should represent one coherent, reviewable change that passes the relevant verification.
- The primary/root agent owns staging and committing by default. Subagents must not stage or commit unless the primary agent explicitly delegates commit ownership for a clearly isolated scope.
- Before committing, the committing agent must inspect the complete staged diff and repository status so concurrent or user-owned changes are not accidentally included.
- Push after committing when the branch has a remote: committing implies pushing, so don't wait to be asked. Never force-push; if the push is rejected, rebase onto the remote branch (see Git history) and push again.
- I push to main on my own repositories by default.

# Git history

- Never create merge commits. Integrate branches with a fast-forward merge; if the target branch has diverged, rebase the feature branch first, then fast-forward. Keep history linear.
- For a single sequential subagent working on one of my repos, use a shared checkout directly on `main` instead of creating a worktree/branch.
- When a git worktree/branch is used (e.g. parallel agents editing at once), treat it as ephemeral: immediately remove the worktree (`git worktree remove`) and delete the merged branch (`git branch -d`) right after fast-forward merging it onto `main`.

# Node package management

- When using Node.js, use pnpm instead of npm for all package operations (install, add, remove, run, exec, dlx). pnpm is the default for new projects; in a repo that already uses another package manager (e.g. bun, yarn), keep that one, and use bun or another tool when there's a real reason to.
- Keep lockfiles on pnpm: use `pnpm-lock.yaml`, and never commit or rely on `package-lock.json` in pnpm-managed projects.

# Background processes

- Kill background processes that you started (servers, watchers, REPLs, debuggers) before you finish a task and return control to the user.
- Do not leave such processes running at task end unless the user explicitly asks for them to stay. Exception: long-running jobs the user asked for (e.g. video renders) may outlive the task; leave them running and say what is still running.

# Documentation

- Documentation such as README and design files must describe the current state of the project. Do not reference prior implementations, removed architectures, migrations, or what was done before unless that history is necessary to understand or operate an aspect that still exists.
- This does not apply to files that are explicitly logs of lessons or decisions (e.g. INSIGHTS.md, changelogs).

# Verify instead of trusting training data

- If the user says something that contradicts what you believe (about tools, models, APIs, prices, licences, the world, anything), look it up in a current primary source (official docs, the live API, the repo, the actual LICENSE) before answering or pushing back. Training data has a cutoff and goes stale; being confidently wrong about an older state of things is the failure to avoid.
- Apply the same to your own assumptions: list what a service actually offers and measure before claiming.
- **Check before you claim.** Before stating what a tool, API, or app can or can't do, check its docs or source. If you can't check, say you don't know. Don't offer unverified claims or guesses as answers. The same goes for claims you pass on from another agent: verify them first or leave them out.

# Toolchain on this Mac

- Node: fnm only (default set with `fnm default`). Don't install Node through Homebrew, and don't put node/npm/npx symlinks in ~/.local/bin.
- pnpm: the standalone install in $PNPM_HOME (~/Library/pnpm), updated with `pnpm self-update`. Not Homebrew. Global CLIs go in with `pnpm add -g` so they survive Node upgrades.
- Hermes Agent manages its own runtimes in ~/.hermes/tools; leave them alone.

# Model API keys

- For a provider's own models, call that provider's API with its own key (OpenAI key for OpenAI, Gemini key for Gemini, Kimi key for Kimi, and so on). Fall back to OpenRouter only when that key isn't available.
- For providers I have no key for, use OpenRouter directly.
- Never print or copy key values; read them from the environment.

# Ship-readiness of repositories

- Treat every Git repository as if it might be published one day. Before committing a file, ask "what if we
  shipped this?" Keep anything problematic out of commits from the start: generated media (audio, video,
  images) from third-party or commercial services, licensed or copyrighted material, personal data, private
  paths, credentials, large model outputs and experiment artefacts. Git history keeps whatever was ever
  committed.
- Put such files under .gitignore, or in a separate ignored folder, and commit the scripts that regenerate
  them instead.

# Next steps

- After completing a task, investigation, or PR (not during quick back-and-forth), end with 1–3 concrete, high-leverage next steps grounded in what we actually saw — numbered, one line each (what + why), with your top pick marked `(Recommended)` — and ask which to run with.
- Omit the section entirely if nothing is genuinely worth doing; never pad or suggest generic chores ("add more tests", "update docs", "refactor").
