# CI signal comes from GitHub's Checks/Status API, not a named CI vendor

A scan of AvenirHealth-org repos found inconsistent CI setups: some use GitHub Actions (`TaskAPIServer`, `SpectrumEngine`), others have no `.github/workflows` at all (`naomi-web`, `spectrum-frontend`, `AvenirCommonPy`, `FPET-Controller`). We decided CI-failure and CI-fixed Rules key off GitHub's Checks/Commit-Status API — whatever reports there, regardless of which CI system produced it — rather than assuming GitHub Actions specifically. A repo with no CI reporting to GitHub simply never triggers these Rules; that's consistent with how the Ignore List already excludes repos, just implicit rather than configured.

## Consequences

Any future CI system that reports to GitHub's Checks/Status API works without bot changes. A CI system that *doesn't* report there (e.g. a purely external dashboard with no GitHub integration) is invisible to the bot — out of scope, not a bug.
