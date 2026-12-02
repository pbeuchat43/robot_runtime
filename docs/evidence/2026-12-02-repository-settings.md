# Lucid Conduct repository settings audit

The [repository setup and release guide](../repository-setup-and-releases.md) was checked on 2 December 2026, Melbourne time. The first pass covered seven workspace repositories. The two RC car repositories were checked when they joined the workspace later that day. All eight hosted repositories needed branch and tag protections. Three of the original seven also needed a `main` branch.

| Repository | Development branch | Main branch | Release tags | GitHub branch and tag protections |
| --- | --- | --- | --- | --- |
| [robot_runtime](https://github.com/pbeuchat43/robot_runtime/branches) | Default `dev` | Existing baseline | 0 | Active |
| [rgbd_camera](https://github.com/pbeuchat43/rgbd_camera/branches) | Default `dev` | Existing baseline | 0 | Active |
| [rgbd_object_detector](https://github.com/pbeuchat43/rgbd_object_detector/branches) | Default `dev` | Existing baseline | 0 | Active |
| [visual_odometry](https://github.com/pbeuchat43/visual_odometry/branches) | Default `dev` | Existing baseline | 0 | Active |
| [robot_deployment](https://github.com/pbeuchat43/robot_deployment/branches) | Default `dev` | Seeded at [236fda3](https://github.com/pbeuchat43/robot_deployment/commit/236fda389af8e54bf35d88ad050c2bb21c8f5c09) | 0 | Active |
| [robot_sim](https://github.com/pbeuchat43/robot_sim/branches) | Default `dev` | Seeded at [6d4b467](https://github.com/pbeuchat43/robot_sim/commit/6d4b467324334f65f8e0978b0c0d31f841f8ec1a) | 0 | Active |
| [rc_car_interface](https://github.com/pbeuchat43/rc_car_interface/branches) | Default `dev` | Existing baseline | 0 | Active |
| [rc_car_firmware](https://github.com/pbeuchat43/rc_car_firmware/branches) | Default `dev` | Existing baseline | 0 | Active |
| `cone_policy` | Local `dev` | Seeded at `c596f07` | 0 | Local repository |

**Branch baselines.** Each new `main` points to the first commit in that repository’s development history. Both RC car repositories already had `main` at their initial commits. Each of the nine `main` tips is an ancestor of its corresponding `dev`. The three branch creations were setup operations. No release was declared.

**Effective GitHub rules.** Each hosted repository has two active rulesets with empty bypass lists. The branch ruleset blocks deletion and force pushes to `dev` and `main`. The tag ruleset blocks updates and deletion of tags matching `v*`. Maintainers can push normally and create new release tags. All eight hosted repositories default to `dev`, allow squash merges and merge commits, and leave pull requests optional.

**Verification.** Read back the rule targets, enforcement modes, bypass lists and rule types through the authenticated GitHub API. GitHub reported both branches protected in every repository and returned the expected effective rules for each branch. Compared the branch tips and inspected tag lists on GitHub and local refs for `cone_policy`. No repository had a release tag against which to check annotation or post-release synchronization. [GitHub rulesets API](https://docs.github.com/en/rest/repos/rules) · [GitHub branches API](https://docs.github.com/en/rest/branches/branches)

<!-- Copyright (c) 2026 Paul N. Beuchat. SPDX-License-Identifier: MIT -->
