# backbone-website

> Type: **module** — the headless website engine (schema `website`):
> pages/menus/publish, multi-website specificity (ONE resolver + real
> unique(key, website_id)), explicit COW/COU versioning verbs, GDPR
> visitors, turnstile-gated intake verbs, SEO/redirect layer, and the
> declared public read allowlist. Rendering is the webapps'; server-side
> template rendering does not exist.

## Rules
- Schema/model YAML is the source of truth; hand files are user_owned in
  metaphor.codegen.yaml — declare before landing.
- NEVER run cargo from the metaphora root; `cd` into this module first.
- Clippy bar: `cargo clippy --all-targets -- -D clippy::expect_used` EXIT=0.
- Tests: scratch Postgres 127.0.0.1:5433 (WEBSITE_TEST_ADMIN_URL override);
  a missing scratch server panics the suite. NEVER the live 5432.
- The generic-vs-specific fold lives ONLY in
  src/application/service/specificity.rs (grep gate).
- Module dependencies: backbone-portal and backbone-auditlog only. Adding any
  other module edge reopens a frozen contract — see docs/spec.md §Identity.
- The contract of record: docs/spec.md (frozen decisions) + SPEC.md
  (orientation summary). Read both before changing behavior.
- **MUST** read and follow the target repo's own `CLAUDE.md` when working
  across repos — before editing in another repo, read its rules; the more
  local `CLAUDE.md` always wins.

## Enforced here

- `cargo deny check` must pass: the policy, with the reason for every ignored advisory, is [`deny.toml`](deny.toml). Run it locally with `cargo deny check` (needs `cargo install cargo-deny`). Take a fix with `cargo update -p <crate>` (add `--precise <version>` when cargo keeps the older release); ignore an advisory only with a reason, and drop an entry once the lock no longer matches it. The shared crate-release workflow runs it through `scripts/rust-gate.py` (it counts `deny_errors` against `.github/rust-gate.baseline`, held at 0).

<!-- rust-rules:start (full text: metaphora docs/handbook/rust-rules.md) -->
## Rust rules (NS01 to NS12)

Every Rust change follows NS01 to NS12 (types carry meaning, never panic on input, typed errors,
designed ownership, contained unsafe, pure core, structure, naming, reuse, dependencies, proof,
the CI gate). Full text: [`docs/handbook/rust-rules.md`](https://github.com/faridlab/metaphora/blob/main/docs/handbook/rust-rules.md)
in metaphora. Cite the code (for example `NS04`) in reviews and commits.

Enforced here: CI (`crate-release.yml`) runs backbone-framework's `scripts/rust-gate.py` against `.github/rust-gate.baseline` (fmt, clippy warnings and pedantic, non-test `unwrap`/`expect`, `schema doctor` / `undeclared`); each count may only fall, and `unsafe_code = "forbid"` is set in `Cargo.toml` `[lints]`.
<!-- rust-rules:end -->
