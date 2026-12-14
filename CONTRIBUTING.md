# Contributing

Install the versions in `mise.toml`, then use the repository justfile:

```sh
mise install
mise x -- just lint
mise x -- just test
mise x -- just docs
```

Every test is a pytest suite run through uv, and `just lint` checks Markdown with rumdl and the installation and workflow scripts with shellcheck; the repository does not use Node.js.
The installation tests execute the recipe in temporary Git repositories with a controlled GitHub CLI response, including failed and interrupted replacements.
The script tests run the shared tools' suite with Python 3.14 and 3.11, including a check that each tool imports without site-packages.
The example site builds the local Hugo module with the pinned upstream theme and checks the rendered highlighting, stylesheet import, theme control, and the files the search module references.
The Hugo Book tests check the theme files and notices the example site publishes, and build temporary copies of the module and the site to check the excluded features and the notice guard.
No test executes the search module, so after changing `hugo/assets/search.js` also check in a browser that a query typed before the index loads shows results for the latest input once it arrives.
When changing theme behavior, also inspect the rendered site in both color schemes and at a narrow viewport.

Create each branch in a dedicated Git worktree and open a Draft PR using `.github/PULL_REQUEST_TEMPLATE.md`.
Use the four workflow skills in sequence: `push-pr-branch`, `self-review`, `self-review-round-two`, and `independent-review`.
Record each review inline on relevant changed lines.
Wait for the current `CI passed` check and the required review flow before marking the PR Ready; the maintainer merges it.
The shared independent-review skill retains the original exception for a reviewer that cannot run, with the reason recorded; an uncollected result does not qualify.

Keep shared instructions independent of consumer package names and build commands.
Test installation changes through `just test-install`; use synthetic temporary projects rather than modifying a developer's global agent configuration.
Add a shared tool to the `scripts` list in `install-dev-tools` together with its tests; the installation tests require the list to match the tracked top-level files in `scripts/`.
Run `just docs-chroma` to regenerate the two syntax palettes when deliberately changing their Hugo-generated output.
Use `just pin-actions` when adding or changing a GitHub Actions reference.

## AI-assisted contributions

Using an AI model is optional, and a commit written without one needs no marker.
A commit that a model wrote or helped write names that model and its version in a trailer, and any of three common forms is accepted:

```text
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Generated-by: Claude Opus 5.5
Assisted-by: GPT-5.4
```

`Co-Authored-By` lists the model as a co-author on GitHub; a contributor who does not want that writes `Generated-by` or `Assisted-by` instead.
A bare `AI` or a tool name alone does not say which model produced the change, so it does not count as disclosure.
Squashing a branch rewrites its commit message, so copy these trailers into the squashed commit's message.

Maintainers may close without review a pull request that, in their judgement, appears to be AI-generated and carries no such trailer.
No check enforces the trailer; review is where an undisclosed contribution shows.
Disclosure does not oblige a maintainer's review either: a pull request whose author cannot explain the change or answer review comments in their own words may be closed too.

## Cut a release

Tag a commit on `main` when its changes should reach the consumers; commits that are not worth an update PR wait for the next tag.
Choose the version as the [ADR amendment](docs/adr/0001-share-development-assets.md#versions-and-tags) describes.
Push the tag at the current `main`, which starts the `Update consumers` workflow, and then create its release notes, describing any required consumer migration in them:

```sh
git fetch origin
git tag vX.Y.Z origin/main
git push origin vX.Y.Z
gh release create vX.Y.Z --verify-tag --generate-notes
```

Check that each consumer's prepare and propose jobs succeeded.
Every run proposes the latest release on `main`, whichever tag started it.
To propose it again, for example after finishing a branch that blocked it, run the workflow manually:

```sh
gh workflow run update-consumers.yaml
```

The workflow needs the `BOT_APP_ID` variable and the `BOT_APP_PRIVATE_KEY` secret of `flink-gcp-bot` in this repository.
A pull request that changes what reaches the consumers also runs the prepare job against its head as a dry run.
Its job summary shows the PR description and the start of the patch each consumer would receive, and the job's artifact holds the whole patch.
`just test-workflow` tests the workflow's steps against disposable repositories.

## Conventions

Write documentation, code comments, commits, and GitHub text in English.
Use Apache-2.0 headers with `The flink-gcp authors`, preserving third-party provenance.
Task-specific automation and review artifacts belong outside the repository.
