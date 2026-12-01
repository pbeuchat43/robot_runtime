# Lucid Conduct repository setup and releases

This guide applies to the repositories in `robot_workspace`, including those kept locally. Each repository has its own development history and release versions. Each repository’s verification guide defines the checks appropriate to its changes.

## Set up a repository

1. Create the initial commit on `dev` and create `main` at that same commit. Use `dev` as the default checkout. Before the first release, `main` can point at the initial scaffold.
2. Put a link to this guide in the root `AGENTS.md`. Identify the repository’s responsibilities and where contributors can find its verification instructions.
3. When publishing is agreed, configure the canonical GitHub repository as `origin`, publish both branches and set the GitHub default to `dev`. Set publication visibility with the owner. Local-only repositories follow the same branch and tag conventions.

For an existing repository missing a long-lived branch, identify the intended initial or verified baseline with the owner before creating it. Creating a missing `main` at today’s development tip could designate unreleased work as the baseline.

## Integrate a change into dev

Start a feature, fix, maintenance or documentation branch from the current `dev`. Make intermediate commits as useful. Check the actual change through the relevant entry points, including affected consumers when a shared interface changes.

Once the owner confirms the work is finished, squash the completed change into one commit on `dev`. Give the commit a subject that describes the outcome. When publication is authorized, push the verified squash directly or use a pull request. Before publishing, fetch and inspect the outgoing commits and paths, especially if local `dev` also contains unrelated unpublished work.

Verify the integrated tree and, for a push, read back the remote `dev` tip. After verifying that the intended changes landed, remove completed topic branches and temporary worktrees when they are no longer in use. Preserve unrelated branches, edits and pinned checkouts.

## Release a repository

1. **Agree on the milestone.** Release approval is separate from approval to integrate a feature. Select the exact `dev` commit, the repository’s version and the verification evidence for that revision. If the candidate changes, repeat the checks affected by the change.
2. **Promote the verified revision.** Merge it into `main` with its development history intact. An explicit merge commit (`git merge --no-ff`) records the promotion. Confirm the release tree matches the verified candidate. If a conflict changes the content, reconcile it on `dev` and verify the new candidate before tagging.
3. **Tag the release on main.** Create an annotated tag named `vMAJOR.MINOR.PATCH` on the promotion commit, for example `v0.3.0`. For a hosted release, publish `main` and that tag and verify that the remote tag resolves to the intended commit. A final release tag is immutable, including in a local-only repository. A subsequent correction gets a new version.
4. **Synchronize dev before resuming development.** Bring the tagged `main` commit back into `dev` with its ancestry intact. Fast-forward when possible. If `dev` has advanced, merge the release commit and verify the integrated result. On a hosted repository, verify that the published tag’s commit is an ancestor of both published branches.

Release each repository on its own cadence. For a system release, the `robot_deployment` tag identifies the deployment manifest, which selects exact component commits. The component versions may differ. An installation release ID identifies a particular staged build and serves a separate purpose. [Component pins](https://github.com/pbeuchat43/robot_deployment/blob/dev/sources.json) · [Installation operations](https://github.com/pbeuchat43/robot_deployment/blob/dev/docs/operations.md)

## Configure GitHub

| Target | Required setting or behavior |
| --- | --- |
| Default branch | `dev`. Publish both `dev` and `main`. |
| `dev` and `main` | Enforce rules blocking force pushes and branch deletion on both names. Permit normal pushes by authorized maintainers, including approved squash commits and release merges. |
| Release tags | Enforce a tag ruleset covering `v*` that restricts updates and deletions. Allow maintainers to create new release tags. Check bypass permissions so ordinary maintainer access cannot replace a published tag. |
| Pull requests | Enable squash merging for ordinary work and merge commits for release promotion. Leave PRs optional. A linear-history requirement on `main` would block release merge commits. |

Check the effective branch and tag rules, including inherited rules and bypasses. GitHub can protect refs. The person publishing still verifies the selected revision, release approval and tag target. [GitHub rules for branches and tags](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)

<!-- Copyright (c) 2026 Paul N. Beuchat. SPDX-License-Identifier: MIT -->
