<!-- BEGIN MANAGED ARCHITECTURE BASELINE -->
<!-- Generated from hannosirkel/architecture. Do not edit inside these markers.
     Regenerate with: tooling/universe sync-baseline lousydeal -->

Governed by [`architecture`](https://github.com/hannosirkel/architecture).

| | |
| --- | --- |
| Profile | `application-public` |
| Visibility | declared public, currently public |
| Languages | shell, typescript |

**Standards that apply here.** Read a standard before you change something it
governs.

- [Agent operation](https://github.com/hannosirkel/architecture/blob/main/standards/agent-operation.md) — worktrees, branches, multi-agent safety, delegation
- [Security](https://github.com/hannosirkel/architecture/blob/main/standards/security.md) — secrets, public and private boundaries, workflow hardening
- [Code quality](https://github.com/hannosirkel/architecture/blob/main/standards/code-quality.md) — gates, coaching, testing, review cutoff
- [Repository contract](https://github.com/hannosirkel/architecture/blob/main/standards/repository-contract.md) — required files, profiles, skills
- [Work routing](https://github.com/hannosirkel/architecture/blob/main/standards/work-routing.md) — where a change starts, and where a working plan belongs
- [Planning](https://github.com/hannosirkel/architecture/blob/main/standards/planning.md) — how a plan row is sized, the pull-request size gate
- [GitOps and deployment](https://github.com/hannosirkel/architecture/blob/main/standards/gitops-and-deployment.md) — promotion by digest, rollback, the sanctioned secrets path
- Language standards: [shell](https://github.com/hannosirkel/architecture/blob/main/standards/languages/shell.md), [typescript](https://github.com/hannosirkel/architecture/blob/main/standards/languages/typescript.md)

**Never commit to a default branch.** Work in `~/app/.worktrees/lousydeal/<task>`.
Branch from `origin/main`. Open a pull request.

**A working plan for this repository goes in `docs/working/`.** A change
spanning several repositories with no clear owner starts in `architecture`
instead.

**This repository must be safe to publish.** Never commit a password, token, key, kubeconfig,
rendered Secret, or live export. No repository in this universe holds a secret
value, and a private one is no exception.

**Run `habit-hooks` before declaring an edit done.** If it is not on `PATH`:

```bash
uv tool install "habit-hooks[python,typescript]"
```

That command names every language plugin **this universe** uses, not this
repository's. Install it whole: a later install naming fewer extras silently
removes the rest.

<!-- END MANAGED ARCHITECTURE BASELINE -->

## What this repository is

The store behind [lousydeal.com](https://lousydeal.com): a novelty shop that
sells a deliberately poor deal and issues a certificate documenting it. The
premise is absurd; the implementation is not.

It owns the storefront, the backend, the certificate renderer, Baldrick, and
this repository's documentation. It does not own deployment state
(`hannosirkel/deploys`), cluster or DNS configuration (`hannosirkel/orange`),
or any secret value.

At the time of writing it holds the root npm workspace — `package.json`,
`tsconfig.json`, `biome.json`, `vitest.config.ts` and
`scripts/validate` — plus `backend/` and `storefront/`, the Medusa backend
and the Next.js App Router storefront, both under construction module by
module. The catalogue declares `languages: [shell, typescript]` and
`npm_project: true`, and the managed section above is generated from it — so
a change to what this repository contains is not complete until
`tooling/universe sync-baseline lousydeal` has run and its output has landed
here.

## Commands

```bash
npm ci
bash scripts/validate
```

`npm ci` is a prerequisite: `scripts/validate` runs `npm run lint`,
`typecheck` and `test:unit` and needs `node_modules` present first. It
refuses rather than skipping — when a tool it needs is absent, and when the
running Node is older than the `engines.node` floor in `package.json`.

## Local exceptions

**Lint is Biome, not ESLint: typescript-eslint does not accept TypeScript 7.**
The [TypeScript standard](https://github.com/hannosirkel/architecture/blob/main/standards/languages/typescript.md)
makes `eslint` the gate. Every published `typescript-eslint` (`8.74.0` on
`latest`, `8.74.1-alpha.7` on `canary`) declares
`peerDependencies.typescript: ">=4.8.4 <6.1.0"` and refuses TypeScript 7 at
run time. `npm run lint` is `biome lint .` with `biome.json`, which was
translated rule by rule from the ESLint config this replaced. Habit Hooks'
`eslint` sensor has nothing to run, so a Habit Hooks run here reports itself
incomplete for that sensor alone. Re-check with
`npm view typescript-eslint peerDependencies`; when the range admits 7.x,
decide whether to return to ESLint.

**TypeScript 7 has no compiler API.** Medusa's CLI and the source-tree
`redis:preflight` run ts-node, which needs one, on `@typescript/typescript6`,
a backend dev dependency. Keep it until ts-node no longer needs a compiler
API.

## Workflow

A fresh checkout does not carry the secret scan. Enable the tracked
`.githooks/pre-commit` gitleaks hook once per checkout:

```bash
git config --local core.hooksPath .githooks
```

Never bypass it.

## Security and scope

- This repository is public. Never commit a credential, token, private key,
  rendered Secret, live hostname, or per-environment value.
- Nothing that differs between the live and test environments is baked into a
  built artifact. Per-environment values are read server-side at runtime.
- Baldrick has no LLM backend, and is not to be given one. He is scripted
  flows, keyword matching, and response pools. See
  [`docs/current/specification.md`](./docs/current/specification.md) §8.
- Never publish fabricated customers, transaction totals, testimonials, or
  reviews. The public counters report real orders or they do not ship.

## Where things live

| Question | Answer |
| --- | --- |
| What is the product? | [`docs/current/concept.md`](./docs/current/concept.md) |
| What does the shop do? | [`docs/current/specification.md`](./docs/current/specification.md) |
| How is it built? | [`docs/current/architecture.md`](./docs/current/architecture.md) |
| How is it operated and released? | [`docs/current/operations.md`](./docs/current/operations.md) |
| What is open? | [`docs/issues/`](./docs/issues/README.md) |
| Why is it like this? | `docs/decisions/` |

No plan is active; the build initiative closed on 2026-09-27
([decision 017](./docs/decisions/017-close-the-v1-initiative.md)). To start
work, select an item in `docs/issues/` and write its plan in `docs/working/`.

Source comments cite `specification.md` by section (§N), and some cite a
retired plan, such as `docs/working/ld-01-foundation.md:409-417`. Read one at
the last commit that holds it: `git show 1af755e:docs/working/ld-01-foundation.md`.
