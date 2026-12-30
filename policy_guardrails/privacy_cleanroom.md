# Privacy & Clean-Room Policy for Public Portfolio Code

> **Version:** 1.0.0 · **Last updated:** 2026-12-29 · **Owner:** Elviejo Diaz
> **Changelog:** see `CHANGELOG.md`

## Purpose
Keeps this repository publishable: nothing real, private, or attributable
leaks into public code, docs, prompts or examples.

## Scope (when to load)
Load before publishing or pushing anything, and for any task that mentions a
real system, dataset, hostname, or identifier. Pairs with the README index
row "Any task before publishing".

## Rules
1. **Forbidden content.** Files MUST NOT contain: company names, client
   names, real hostnames or URLs (public documentation and this repository's
   own GitHub URL are exempt), real IDs (workspace, account, run, job, cluster,
   endpoint), credentials, tokens, or internal process names.
2. **Authoritative list.** `ci/forbidden_terms.txt` is the single source of
   truth for term matching. It is maintained by the owner; CI fails on any
   match (see `.github/workflows/`). Until the owner supplies the list, the
   file holds placeholder generic entries.
3. **Generic substitutes.** Use fixed generic stand-ins: `acme_corp`
   (fictional company), `sample_org` (fictional team), `example.com`
   (hostnames), `<placeholder>` in command examples.
4. **Synthetic data only.** Demo data MUST come from the public `samples`
   catalog or explicitly generated synthetic data (see
   `platform_blueprints/target_edition.md` rule 6).
5. **Secrets.** No secrets in any file, ever. Configuration MUST use DAB
   variables or placeholders; no real secret-scope names.
6. **Pre-publish check.** Before any commit/push: run the CI lint locally or
   confirm each changed file against rules 1–5.
7. **Leak handling.** If a forbidden term is found post-publish: remove it,
   rotate any exposed credential, and record the fix in `CHANGELOG.md`
   WITHOUT echoing the term itself.

## Examples (good and bad)
**Good:** `acme_corp` in a narrative; `samples.tpch.orders` in a query;
`<TOKEN>` in a curl example; `example.com` as a webhook target.

**Bad:** `https://my-company.azure.com` (rule 1); a real job ID in a doc
(rule 1); a connection string "just for testing" (rule 5).

## Anti-patterns
* "Anonymizing" by abbreviating a real name (`AC` for a client) — still
  attributable.
* Skipping the check for "just docs".
* Echoing the leaked term in the fix commit message.

## Related files
* `ci/forbidden_terms.txt` (term list)
* `.github/workflows/` (CI enforcement)
* `platform_blueprints/target_edition.md` (synthetic data)
* `CHANGELOG.md`
