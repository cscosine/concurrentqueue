# concurrentqueue: the cscosine fork

concurrentqueue, as built and released by [third_party_base_libs](https://github.com/cscosine/third_party_base_libs) for the
cscosine projects: the upstream release plus a few commits of ours on top. This folder is ours; the rest of the
repository is upstream.

| | |
|---|---|
| Upstream | <https://github.com/cameron314/concurrentqueue> |
| Base | upstream tag `v1.0.5` (also in this repository) |
| Our changes | `git log v1.0.5..main` |
| Our releases | tags `v1.0.5-cs.<n>`, see [CHANGELOG.md](CHANGELOG.md) |
| License | upstream's (Simplified BSD or Boost (BSL-1.0), at the user's choice) |

## Our changes

| Commit | Files | Why |
|---|---|---|
| csCMake presets: the fork built with the csCMake presets on every platform | `CMakePresets.json`, `csCMakeProjectSetup.json` | Built with the csCMake presets |
| Package version 1.0.5, the release | `CMakeLists.txt` | The package version is the release's (upstream left 1.0.0) |
| cscosine/: where the fork comes from | `cscosine/README.md`, `CHANGELOG.md` | Where the fork comes from, what we change, why |

Upstream's `.github/` stays as it is: GitHub Actions is disabled on this repository.

## Syncing with a new upstream release

Fetch the new upstream tag (`git fetch https://github.com/cameron314/concurrentqueue.git refs/tags/<new>:refs/tags/<new>`), rebase our
commits on it (`git rebase --onto <new> v1.0.5 main`), drop those upstream has absorbed, build through
third_party_base_libs, then tag `v<new without v>-cs.1`.
