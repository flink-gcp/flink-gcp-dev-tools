# Shared asset inventory

The initial extraction used flink-connector-gcp commit `90a35b9322b703247e2d501a18ec16f676f68bd8` and flink-datastream-protobuf merge commit `1fa0b876d935aca36b77d8f79e3371e6e47693e8`.
The Codex metadata was added from the later connector commit listed in the inventory below.
The source repositories use Apache-2.0 with `The flink-gcp authors` as the project copyright holder.

| Shared source | Origin | Consumer responsibility |
| --- | --- | --- |
| Four `skills/*/SKILL.md` procedures | Connector `.agents/skills/` at `02c4bd594d2b774cc24b0c0194c1834dd5032120` | Repository identity, verification commands, supported versions and available reviewer tools |
| Four `skills/*/agents/openai.yaml` metadata files | Connector `.agents/skills/` at `43d6980cdb25d641155b909a63dcfb15591eb14e` | Preserve the shared names and invocation prompts when synchronizing |
| `templates/PULL_REQUEST_TEMPLATE.md` | Identical WHAT/WHY template in both projects | Fill both sections and include relevant validation |
| `hugo/assets/_custom.scss` | Connector `docs/assets/` | Keep the supported `BookTheme` and highlighting configuration |
| `hugo/assets/_chroma-light.scss` and `_chroma-dark.scss` | Connector Hugo-generated palettes | Regenerate in the shared source with `just docs-chroma` |
| `hugo/assets/theme-toggle.js` | Connector `docs/assets/` | Integrate with the module's theme control |
| `hugo/assets/search.js` | Hugo Book v0.14.0 `assets/search.js`, with its MIT notice | Remove local search overrides to receive the shared readiness fix |
| Two `hugo/layouts/_partials/docs/inject/` partials | Connector documentation layout | Deliberate composition if a site overrides these hooks |
| `scripts/central-portal.py` | Identical code in both consumers' `scripts/`; see [Repository tools](#repository-tools) | Release workflow wiring, staging commands, credential mapping and their tests |
| Hugo Book import and mounts in `hugo/hugo.toml` | Identical `docs/hugo.toml` blocks in both projects at the commits below | No `ignoreImports` on the module and no separate Hugo Book import |
| `theme-notices` shortcode and `hugo/assets/dev-tools/notices/` | Both projects' site licenses pages and `hugo-book-version` shortcodes | A hidden site licenses page with the site's own licence statement |
| `tests/site/test_site_hugo_book.py` | Protobuf `docs/tests/test_examples.py` fixture tests for the theme | Remove the duplicated theme tests |

The theme restrictions, notices and tests come from flink-connector-gcp commit `f9553c59ebfd701da56286a9fb8eb4d28fae73a1` and flink-datastream-protobuf commit `86357e7e753a5160f0b99447b2f7c32413f43bb9`.
The notice texts are unchanged; the module's shortcode starts after each page's statement about the site's own sources.
The guard, now inside the shortcode, also rejects a Hugo Book import owned by another module, and its error messages name ADR-0002 instead of a consumer's guide, and ADR-0002 here records the notice policy that both projects' ADRs stated.

The skill directories include Codex UI metadata so synchronization preserves the connector's required display names and invocation prompts.
The initial shared skills copied the compact procedures extracted for the protobuf library.
That extraction omitted operational detail from the connector's original skills and changed the default unavailable-reviewer policy.
The restoration uses the connector version named above, retaining its procedures, decision conditions, exceptions, concrete examples and historical evidence inside the four SKILL.md files.
Consumer-specific commands are bindings in the consumer's existing guidance; they do not replace shared workflow rules.
Both projects retain the distinct review rounds, a different authoring/review model for the independent round, inline records, and current CI requirements.

The planned `flink-sql-launcher` is another prospective consumer of these workflow skills and documentation assets.
Its SQL configuration model, command modes, packaging, and integration tests remain in that project.

The following components remain with their consumers:

- Maven parent usage, dependencies, API compatibility policy, packaging, and publication configuration.
- Connector-specific skills, module guidance, cloud test settings, and optional MCP configuration.
- Hugo content, source-snippet shortcodes and validators, versioned-site assembly, Javadoc generation, and Pages deployment.
- Repository tools under `scripts/` other than those listed in [Repository tools](#repository-tools), and the tests of every tool's repository bindings.
- Tool pins needed by a particular repository's commands and workflow jobs.
- Repository identity, credentials, personal agent settings, and private memory.

The source theme assets retain their behavior; comments omit measurements tied to the original site's content and clarify visibility and loading behavior.
Hugo Book remains a pinned module dependency.
The shared search override adapts its v0.14.0 asset with one readiness guard; the existing completion callback searches input entered during loading.
Its source retains the upstream MIT notice, and theme updates must review the override.

## Release updates

The `Update consumers` workflow proposes each release tag to the consumers in its matrix, as the [ADR amendment](adr/0001-share-development-assets.md#amendment-propose-each-release-to-the-consumers-from-a-bot) records.
A consumer in that matrix provides:

- a root `justfile` that imports a tracked `dev-tools.just` copied from `examples/`;
- exactly one `dev_tools_revision := "<full SHA>"` line in that justfile;
- a `dev-tools-sync` recipe that installs from that pin, as the README shows;
- a Hugo site in `docs/` whose `go.mod` and `go.sum` pin the module at the same commit;
- a `.github/PULL_REQUEST_TEMPLATE.md` with `## WHAT` and `## WHY` headings, if it has a template;
- `flink-gcp-bot` installed with contents and pull-requests write;
- the review rule for the bot's PRs in its own guidance.

A consumer joins with a line in both jobs' matrices.

## Restoration coverage

The source for every row below is the connector commit named in the procedure inventory.
Each original section remains in the same named skill and under the same heading.
There is no new summary layer or separate reference file carrying omitted procedure text.
The original skill names, selection descriptions, examples and completion checklists remain; the Apache-2.0 metadata and existing Codex UI metadata are retained.
A source-link preface distinguishes historical connector observations from current consumer instructions.
Review records use the user's required inline format with an empty review body and the review API comments array; historical incident descriptions retain their original meaning.
The approval step in the original flow diagrams does not request authorization again when the user has already supplied it.

| Skill | Original section retained | Adaptation within that section |
| --- | --- | --- |
| `push-pr-branch` | What goes wrong | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. |
| `push-pr-branch` | The procedure | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. Added after the restoration: step 4 also copies the squashed commits' authorship and disclosure trailers into the message file. |
| `push-pr-branch` | The gate, before every push | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. |
| `push-pr-branch` | Conflict-only refresh fast path | Full verification and uncovered compatibility-version checks use the consumer commands; the original `just verify-flink 1.20.4` example, every proof condition and comparison remain. |
| `push-pr-branch` | The fourth check, once the pull request exists | Issue templates and the GraphQL query use the current owner/repository; original connector incidents remain attributed examples. |
| `push-pr-branch` | Recovery, when the gate fails | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. Added after the restoration: the rebuilt commit's message file also carries the backup branch's trailers, selected as in step 4. |
| `push-pr-branch` | Why this is a skill and not a checker | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. |
| `self-review` | What to review | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. |
| `self-review` | The three lenses, kept apart | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. |
| `self-review` | Verify before acting | Dependency inspection uses the consumer toolchain; the original Maven command remains an explicit example. |
| `self-review` | Act on it | Verification and mutation-batch applicability use the consumer check policy; the complete connector command list remains as the source example. |
| `self-review` | Record it | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. |
| `self-review` | Done when | Checklist retained; mutation-batch applicability uses the consumer check policy, and other items retain their original conditions. |
| `self-review-round-two` | Step 1: extract the claims | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. |
| `self-review-round-two` | Step 2: the outward lenses | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. |
| `self-review-round-two` | Step 3: pay the deferred measurements | Supported versions come from the consumer compatibility policy; both connector Flink minors remain the original example. |
| `self-review-round-two` | Step 4: sweep the prose the diff did not touch | Rendered backing sources use the consumer location; the connector validation module remains the original example. |
| `self-review-round-two` | Scope | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. |
| `self-review-round-two` | Record it | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. |
| `self-review-round-two` | Done when | Checklist retained; mutation-batch applicability uses the consumer check policy, and other items retain their original conditions. |
| `independent-review` | Prerequisite | The plugin is the original optional command adapter and its recorded skip reason remains; the author/reviewer pairing determines the independent route when the round runs. |
| `independent-review` | Run it | Original plugin commands and their failure explanations remain conditional on that adapter; other routes owe the same isolation and result-collection evidence. |
| `independent-review` | What its findings are, and are not | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. |
| `independent-review` | No small-change carve-out | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. |
| `independent-review` | When no second model is available | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. |
| `independent-review` | Record it | Procedure and conditions retained; source links and the shared inline-record convention apply where referenced. |
| `independent-review` | Done when | Plugin flags are conditional on that adapter; the identity, isolation, collection and review-loop requirements remain. |

The introductions and pre-section instructions are retained as well: review ordering, frozen base/head selection, separate lenses, and the source explanations of why each round exists.
Relative connector ADR references resolve to the original files at the frozen source commit, and numerical historical issue/PR references identify the connector repository.
These links preserve attribution; they do not require another checkout to execute the skills.
Commands that operate on a consumer repository resolve its identity and guide locally.

The unavailable-reviewer exception is restored: record why the round could not run, and the PR may still become Ready after its other required checks and self-reviews complete.
The original prerequisite's recorded skip reason for an unavailable plugin remains valid.
A running or uncollected review is incomplete and does not qualify.
An available reviewer who authored part of the change is not independent; the original alternative-model/human rule still applies.
Consumer updates must document this same default rather than keeping a connector-only override.

## Repository tools

The comparison used flink-connector-gcp commit `f9553c59ebfd701da56286a9fb8eb4d28fae73a1` and flink-datastream-protobuf commit `86357e7e753a5160f0b99447b2f7c32413f43bb9`.
Both follow the same layout: executables with hyphenated names in `scripts/`, imported modules under `scripts/lib/`, and pytest tests under `scripts/tests/` that load the executables through importlib.
Every candidate tool below imports only the Python standard library; the test loaders are pytest test code.
The table lists the tools with a counterpart in the other consumer; a tool that exists in only one consumer stays there.

| Tool | Common behavior | Repository-specific bindings | Decision |
| --- | --- | --- | --- |
| `central-portal.py` | Identical code: capture one deployment ID from the staging output, check both deployments before publishing either, wait up to three hours, resume with the same IDs, and drop only safe states | Release workflow steps, ID file locations, the staging command, and the mapping of repository secrets to `CENTRAL_TOKEN_USERNAME` and `CENTRAL_TOKEN_PASSWORD` | Shared |
| `docs-site.py` | Plan from published GitHub releases and `docs/versions.toml`, build each line in a separate clean checkout, inject the version selector, write redirects, `robots.txt` and the sitemap index, and assemble the site | Version policy (protobuf 0.x development milestones until its first stable release; connector stable releases only), source preparation (connector v1.0.0 homepage adapter and Maven `versions:set`), validation recipes, Hugo parameters, and the protobuf-only `check`, `check-sources` and `prepare-api` commands | Stays with each consumer |
| Connector `rehearse-release.py`, protobuf `release-artifacts.py` | Stage both artifact lines with `-DskipUpload=true` and inspect the bundles without credentials | Different artifact sets and inspection rules: connector bundle structure and signatures; protobuf class references, notices, sources, Javadoc, POM and release-line guard | Stays with each consumer |
| `tests/conftest.py` loader | Import a hyphenated script as a module | The connector's file also defines its repository-specific fixtures | Stays with each consumer |

The shared `central-portal.py` keeps the connector's code and the protobuf copy's docstring wording for resumption after an expired wait.
Its comments name the consumer of each historical release, run and issue reference instead of an ADR number local to one consumer.
Its tests merge both consumers' versions: the protobuf port is a superset of the connector's cases, with negative controls for the ID check before authentication, either missing credential, a failed publication, and drop's DELETE.
Each consumer's release workflow tests stay in that consumer.
