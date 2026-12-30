## v2.1.0 (2026-12-30)

### Feat

- **javadoc-warmup**:
  - show module progress counter in log
- add `javadoc-warmup` workflow
- add optional `github_release` input (`release` workflow)

### Fix

- **deps**:
  - require pdfclown-common 0.10.0
- **javadoc-warmup**:
  - avoid failure on missing module version

### Refactor

- apply same-repo action references (`$/` syntax)
- explicitly declare workflow permissions
- refine `javadoc-warmup` workflow
- revise third-party actions

## v2.0.0 (2026-12-07)

### BREAKING CHANGE

- `pull-request` workflow added required `scopes` input

### Feat

- activate `reuse` profile (`build-nightly` workflow)
- add `force` input to `build-nightly` workflow
- add `reuse` python package
- revamp workflows (Java setup and linting)

### Fix

- **deps**:
  - bump actions/checkout from 6 to 7
  - bump actions/setup-java from 5 to 6
  - bump actions/setup-python from 6 to 7
  - bump advanced-security/maven-dependency-submission-action from 5 to 6
  - bump advanced-security/maven-dependency-submission-action
- add required `scopes` input (`pull-request` workflow)
- fix `actions/setup-java` parameters in `setup-java-publish` composite action
- fix `setup-java-publish` composite action path references
- fix `setup-java-publish` composite action path references/2

### Refactor

- remove redundant `pip` upgrade command (`setup-java-publish` action)

## v1.2.0 (2026-06-01)

### Feat

- add `java_version` input parameter to publishing workflows
- split code and compiler versions in `build` workflow

### Fix

- improve `get-jdk-version` step logging in `build` workflow

## v1.1.0 (2026-01-18)

### Feat

- support local installation of all pdfclown-common dependencies (`release` workflow)

## v1.0.0 (2026-01-18)
