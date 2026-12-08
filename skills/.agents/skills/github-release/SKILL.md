---
name: github-release
description: Use when asked to create, cut, publish, or prepare a GitHub release, tag a new version, or decide the next version number (major, minor, patch) from the changes since the last tag.
---

# Creating a GitHub release

Decide the version from the changes, prepare everything locally, get one approval, then publish and verify. Use `gh` for every GitHub step.

## 1. Sync and find the last release

- `git fetch --tags`, then fast-forward the default branch (`git pull --ff-only`). A stale local branch hides commits that belong in the release.
- Last tag: `git tag --sort=-v:refname | head -1`. Compare it with `gh release list`; a tag can exist without a release.
- Read the previous release (`gh release view <tag> --json name,body,isPrerelease,assets`) and reuse its title pattern, pre-release flag, attached assets, and sections such as install or checksum.
- Look for a release procedure in the repository (`docs/release*`, `RELEASING.md`, `CONTRIBUTING.md`, the README) and follow it. List any steps you cannot run, such as checks on a server, and report them as not done.

## 2. Decide the version

List the changes with `git log --no-merges --format='%h %s' <last-tag>..HEAD`. Read the diffs of commits whose subject does not make the impact clear.

| Changes since the last tag | Bump |
| --- | --- |
| Breaking change (`!` after the type, `BREAKING CHANGE:` footer, removed or changed public behavior) | major |
| New feature (`feat`) | minor |
| Only fixes, performance, runtime dependency updates | patch |
| Only docs, tests, CI, refactoring, dev dependencies | No release needed; ask the user |

Before 1.0, a breaking change bumps the minor version, not the major. Moving to 1.0 is the user's decision; ask, don't infer it.

- Check whether a version bump is already committed but unreleased (the version files are ahead of the last tag). If that version doesn't match your decision, renumber it everywhere it occurs; never skip or reuse a version that was already tagged.
- Find every place the version occurs: grep the tree for the current version string and check the manifests (`package.json`, `composer.json`, `pyproject.toml`, `Cargo.toml`, plugin metadata, constants, `CHANGELOG`). Leave historical entries alone.

## 3. Prepare locally

1. Create a `release/<version>` branch, bump the version, update the changelog, and commit (`chore(release): bump version to <version>`).
2. Run the project's quality checks on every runtime version the project supports.
3. If the release ships a built artifact, build it from that commit, inspect its contents, and compute its checksum (`shasum -a 256 <file>`).
4. Write the release notes to a file in the scratchpad (format below).

## 4. Get one approval

Pushing, merging, tagging, and publishing are visible to others. Before the first push, show the user:

- the version and the reason for it in one or two sentences,
- the release notes,
- the steps you will take: push the branch, open a PR, merge it, tag the merge commit, publish the release with its assets.

End with the approval question in its own paragraph. One approval covers all of these steps.

## 5. Publish

1. `git push -u origin release/<version>`, then `gh pr create`. Wait for CI with `gh pr checks <n> --watch`; if a check fails, stop and report it.
2. `gh pr merge <n> --merge`, using the merge method of earlier release PRs. If the merge is refused (branch protection, required review, or a permission prompt you cannot pass), give the user the command to run (`! gh pr merge <n> --merge`) and wait. Do not look for another way to merge.
3. Fast-forward the local default branch. If you built an artifact, check `git diff --stat <built-commit> <merge-commit>`. If it shows any difference, rebuild and recompute the checksum.
4. Tag the merge commit and publish:

   ```sh
   git tag -a v<version> -m "<Title> <version>" <merge-commit>
   git push origin v<version>
   gh release create v<version> <assets...> --verify-tag --title "<Title> <version>" --notes-file <notes> [--prerelease]
   ```

## 6. Verify and report

- `gh release view v<version> --json tagName,isPrerelease,assets` must show the tag, the pre-release flag, and every asset. Each asset's `digest` must equal the checksum in the release notes.
- Report the release URL, the version decision, the checks you ran, and any procedure steps you skipped. Say that the release branch still exists; don't delete it unless asked.

## Release notes

Write a brief, itemized list of user-visible changes, one line per item:

- Begin with new features, marked **New:**. Then list behavior changes and fixes, and finally runtime dependency updates.
- Describe the effect for the user, not the commit. Merge commits that belong to one change into a single item.
- Leave out tests, refactoring, CI, and dev-dependency bumps.
- After the list, add the sections the previous release had (install or upgrade commands, checksums). Update the version numbers in them.
- End with the attribution line your instructions give for pull requests, if they give one.
