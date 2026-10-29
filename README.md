# Valystrum for Azure Pipelines

Two Azure Pipelines step templates:

- **`templates/security-scan.yml`** scans each pull request for **leaked secrets**, **code weaknesses (SAST)** and
  **IaC misconfiguration** (Terraform, CloudFormation, Azure Resource Manager templates, Kubernetes, Helm,
  Dockerfile), reports each finding as an error or warning on the run with its file and line, and fails the step on a
  critical or high finding.
- **`templates/sbom.yml`** makes a **CycloneDX** bill of materials with the official CycloneDX generators and uploads
  it to your Valystrum software inventory, where its components are matched against CVE feeds and your licence
  policy.

Both are part of the Gold plan and above. This repository is licensed under the Apache License 2.0
([LICENSE](LICENSE)); the Valystrum platform it calls is not. The GitHub equivalents are
`valystrum/valystrum-pipeline` and `valystrum/valystrum-sbom`; in their releases written for Valystrum v0.21.0, the
request, the signature and the retries are the same, and so is the scan's fail-open rule (the SBOM upload has none).
Unlike the GitHub action, the scan posts no comment on the pull request. Releases are listed in
[CHANGELOG.md](CHANGELOG.md).


> **Status, 2026-10-29.** Written for Valystrum v0.21.0, live on app.valystrum.io since 2026-10-29. The templates have not yet run in a real Azure DevOps organisation: they
> were run in emulation and checked against Azure Pipelines' published YAML schema, so your first pipeline is their
> first real run. Tell us what it shows at [support@valystrum.com](mailto:support@valystrum.com), or with **Contact support** in Valystrum's Help menu.

## Quick start

```yaml
resources:
  repositories:
    - repository: valystrum
      type: github
      name: valystrum/valystrum-azure-pipelines
      ref: refs/tags/v1.0.0
      endpoint: github-valystrum   # your GitHub service connection

steps:
  - checkout: self
    fetchDepth: 0
  - template: templates/security-scan.yml@valystrum
    parameters:
      url: https://app.valystrum.io/api/v1/<org>/pipeline/scan
      defaultBranch: main   # your repository's default branch
```

Without `defaultBranch`, the step warns that the default branch is unknown on every run where the clone's `origin`
does not name one. [`examples/azure-pipelines.yml`](examples/azure-pipelines.yml) is a complete pipeline to copy: the
scan on every pull request and on the default branch, and the SBOM from the default branch.

## Setup, from the key to the first green run

**1. Issue the repository's CI key in Valystrum.** An organisation owner or admin opens **Settings, CI pipeline keys**
and issues a key for the repository exactly as Azure Pipelines names it in `Build.Repository.Name`: `owner/repo` for a
GitHub repository, the repository's name alone (`web-api`) for Azure Repos. The secret (`cs_wh_...`) is shown once.
The same key signs the scan and the SBOM upload. Every key names one repository: there is no organisation-wide key,
so a repository without a key of its own is refused with HTTP 401 `Invalid signature: sign with this repository's CI
key`, on the scan and on the SBOM upload alike. Over the API, from a signed-in admin session:

```bash
curl -X POST https://app.valystrum.io/api/v1/<org>/pipeline/config \
  -H "content-type: application/json" -H "cookie: <your signed-in session cookie>" \
  -d '{"repo": "acme/web-api"}'
```

Each repository takes one of the plan's repository slots: Gold includes 100 and Enterprise a custom number, and 25
more come as an add-on. A key past the allowance is refused with HTTP 409 `QuotaExceeded`. To rotate a secret, issue
the key again for the same repository (over the API, the same `repo` with `"regenerateSecret": true`); rotating takes
no slot. The new secret is shown once and the old one stops working at once, so update `CS_WEBHOOK_SECRET` straight
away. **Revoke** on the key's row, or `DELETE /api/v1/<org>/pipeline/config/<keyId>`, ends a key and frees its slot;
`GET /api/v1/<org>/pipeline/config` lists the active keys with their ids.

Two Azure Repos repositories of the same name in two projects would share one name: give each its own `repo`
parameter (for example `contoso/web-api`), the same value as the SBOM template's `source`, and issue the key for that.

**2. Store the secret** as a pipeline variable named `CS_WEBHOOK_SECRET`, marked **Keep this value secret** (the
pipeline's **Variables**), or in a variable group linked to the pipeline (`variables: - group: <name>`), backed by
Azure Key Vault if you keep secrets there. A Key Vault secret's name cannot hold an underscore: name it, for example,
`CS-WEBHOOK-SECRET` and pass `secret: $(CS-WEBHOOK-SECRET)` to both templates. Azure Pipelines gives a secret to a
step only when the step maps it, which the templates do (`secret` parameter).

A pull request from a fork runs the pipeline file as the fork changed it. On a repository that people outside your
organisation can fork, leave the pipeline's setting that makes secrets available to builds of forks off, or turn it
on only together with requiring a team member's comment before a fork's pull request builds: with the secret, a
fork's change can print or send `CS_WEBHOOK_SECRET`. Without it, a fork's build fails the scan step with
`VALYSTRUM_SECRET is empty`, whatever `failOnError` says. To skip the scan on those builds instead, give the scan's
job `condition: ne(variables['System.PullRequest.IsFork'], 'True')`; the change is then scanned when it reaches the
default branch. A fork's pull request also names the fork's branch, often `main`, and Valystrum reads a scan of a
branch by that name as your default branch's: with secrets on for forks, a fix in a fork's unmerged pull request
would close the finding.

**3. Reference this repository** under `resources: repositories` as in the quick start. A GitHub repository needs a
GitHub service connection (**Project settings, Service connections**); name it in `endpoint`. To keep a copy inside
Azure DevOps instead, import this repository into Azure Repos and reference it with `type: git` and
`name: <project>/valystrum-azure-pipelines`. Pin a release tag (`refs/tags/v1.0.0`), so a new release reaches your
pipelines only when you move it.

**4. Add the steps** as in the example, with `<org>` (`acme` in the example) replaced by your organisation's slug and
`github-valystrum` by your service connection's name. **Settings, CI pipeline keys** shows the scan's URL; the SBOM's
is the same with `sbom/ingest` in place of `pipeline/scan`. The example names your default branch three times: under
`trigger`, in the scan's `defaultBranch` and in the SBOM job's `condition` (`refs/heads/main`); change all three if
yours is not `main`. Its `NodeTool` and `npm ci` steps are for an npm project. Only the npm generator needs the
dependencies installed first: the Python generator reads `poetry.lock`, `Pipfile.lock` or `requirements.txt` itself,
and the Go and Maven generators resolve the modules themselves. For another ecosystem, put that toolchain on the agent
instead.

Run the scan in a job that checks out only your repository. The step runs in `$(Build.SourcesDirectory)`. A job with
more than one `checkout` step puts each repository in a folder of its own under it, and the scan then stops with
`This is not a git checkout`, whatever `failOnError` says. The SBOM step reads the directory its `path` names, relative
to `$(Build.SourcesDirectory)`, so in such a job set `path` to your repository's folder.

**5. Make the scan a merge gate.** For a GitHub repository, require the pipeline's check in the branch's protection
rules. For Azure Repos, add the pipeline as a required **Build validation** in the target branch's policies (the
`pr:` block of the example does not apply to Azure Repos). The step fails on a critical or high finding; only a
required check stops the merge.

**6. Open a pull request.** A green first run reads `Scan complete: 0 finding(s), passed=true.`, and the SBOM job
on the default branch `Ingested N components into Valystrum as source 'acme/web-api'`. The scan then shows in
Valystrum's **Dev Pipeline** module, its findings in **Findings**, and the components under **SBOM & Licences**.

## The security scan

### What it checks

| Check | Reads | Finds |
|---|---|---|
| Leaked secrets | the lines the change adds | AWS access keys, GitHub tokens, Stripe live secret keys and private keys (critical); Google API keys and Slack tokens (high); JWTs and generic API keys (medium: reported, never blocking) |
| Code analysis (SAST) | each changed file, whole | weaknesses in JavaScript and TypeScript, Python, Java, Go, C#, Scala, Kotlin, Swift and Objective-C, with Opengrep and a licence-clean rule pack: an error-level rule is high, a warning medium, an info low, and command, SQL, code or eval injection, unsafe deserialisation, hard-coded credentials and SSRF are critical |
| IaC | each changed file, whole | Terraform, CloudFormation, Azure Resource Manager templates (JSON), Kubernetes, Helm and Dockerfiles, with Trivy's checks: critical, high and medium as Trivy grades them; low is not reported |

Secrets are not reported in the common lock files (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `poetry.lock`,
`Gemfile.lock`, `go.sum`, `Cargo.lock`), in `node_modules`, `vendor`, `dist`, `build`, `out`, `coverage` or `.next`
directories, in minified, snapshot or source-map files, or in `.example`, `.sample`, `.template` or `.dist` files, and
neither is a value that reads as a placeholder (one containing `example`, `xxxx`, `changeme`, `dummy` or `redacted`,
for example). Azure storage account keys, connection strings, SAS tokens and Azure DevOps personal access tokens are
not among the secret families. Bicep files, Ruby and PHP code and any language not listed get the secret check only.
Code analysis and the IaC checks see only the files the change sends, not the rest of the repository, so a Terraform
variable or a Helm value set in a file the change did not touch is unknown to them.

### Scan parameters

| Parameter | Default | What it does |
|---|---|---|
| `url` | required | `https://app.valystrum.io/api/v1/<org>/pipeline/scan` |
| `secret` | `$(CS_WEBHOOK_SECRET)` | The repository's CI secret, as the macro of a secret variable |
| `repo` | `$(Build.Repository.Name)` | The repository as its CI key names it. It picks the key, so it must match exactly |
| `defaultBranch` | empty: what the clone's `origin` names, when it names one | The repository's default branch, which Azure Pipelines does not name: a scan of it decides a finding once it has read the file. Set it (the example does); left unknown, the step warns |
| `paths` | empty | Space-separated pathspecs that narrow the diff, and so the secret scan (`infra/ app/`). The files sent for code analysis are every changed file all the same |
| `sendFileContents` | `true` | Send the changed files, which code analysis and the IaC checks need. Off, only secrets are scanned |
| `failOnFindings` | `true` | Fail the step on a critical or high finding. Off, the step only reports |
| `failOnError` | `false` | Also fail the step when the scan could not run (no answer, a refusal such as a wrong secret), the platform could not complete it, or its code and IaC scanner did not finish the files sent |

The step runs in bash on the agent and needs git, curl and openssl, which Microsoft-hosted Linux and macOS agents
have; jq is fetched when the agent has none (jq 1.8.2, checked against its SHA-256; Linux x64 and arm64). A
self-hosted macOS agent needs jq installed: the jq the step fetches is a Linux build. Windows agents are not
supported. Besides Valystrum (`app.valystrum.io`, HTTPS) and your repository (the git calls below), a self-hosted agent
reaches `github.com` (and the host its release downloads redirect to) only when it has no jq; the SBOM step needs more
(see [The generators](#the-generators)).

### What it compares, and the branch

A pull request build checks out the merge of the pull request into its target branch, so the step diffs that merge
against its first parent, the target branch, and sends the pull request's source branch
(`System.PullRequest.SourceBranch`), its head commit and its number, the build's id (`Build.BuildId`, by which
Valystrum orders a branch's scans), the commit's time and the `defaultBranch` parameter. On a push it diffs against
the commit before (Azure Pipelines does not name the commit before a push, so a push of several commits is scanned as
its last one). Check out with `fetchDepth: 0`. A shallow clone is deepened first when the agent may. When it cannot be
and the clone does not hold the commit before (Azure Pipelines' shallow default, `fetchDepth: 1`), the diff is empty and
the step reports `No changes to scan.` without checking anything: on a pull request after a warning that the base is
not in the clone, on a push without one.

Deepening a shallow clone, and asking `origin` for its default branch when `defaultBranch` is empty, are git calls to
your repository after the checkout. Azure Pipelines' checkout keeps no credentials for later steps unless it sets
`persistCredentials: true`, so on a private repository both fail and the step goes on without them: check out with
`fetchDepth: 0` and set `defaultBranch`, as the example does.

Each scan that reads a file in full is its branch's read of it. Once the default branch has read a file, its scans
decide that file's findings: a fix closes a finding when it reaches the default branch (a leaked secret stays open and
asks you to confirm you rotated it: a secret taken out of the code is still known to whoever copied it), and a pull
request or an old branch that still carries the finding neither reopens nor holds it. Until the default branch has
read the file, every branch that read it holds the finding while its latest scan still finds it, so a fix on a pull
request closes a finding only when the default branch has not read that file and no other branch still finds it.
Scanning the default branch as well (the example does) is how it reads the code. A build that finishes after a newer
one of the same branch cannot reopen what the newer scan closed, and a rerun of failed jobs keeps its build's id.
Without a default branch (`defaultBranch` empty and the clone's `origin` naming none), no branch has the last word: a
finding closes only when the latest scan of every branch that read its file no longer finds it, and a scan of any
branch that still finds it reopens it, an old pull request's included.

A pull request completed with a merge commit or a squash lands as one commit whose change is the whole pull request,
so the default branch's scan reads every file it touched. Completed by rebase (Azure Repos' rebase and fast-forward,
GitHub's rebase and merge), the push is scanned as its last commit only, and a fix in a file that commit did not touch
waits for a later scan of the default branch that reads that file. A file deleted or renamed by an earlier commit of
that push is never read again under its old path: close its findings in **Findings**.

A scan closes a finding only when it reads the finding's file and no longer finds it there. A code or IaC finding
needs a file the code and IaC scanner read to the end: with `sendFileContents: false`, for a file over the caps, a
file the scanner could not parse or a binary file, or when that scanner did not finish, the file is not read and
nothing in it closes. A secret needs the whole file sent, which Valystrum reads again in full (the scan itself reads
only the added lines). A file the change deletes closes its code and IaC findings. A closed finding is resolved with a
dated note (`Fixed: not found by the code scan of 28 Oct 2026`). A secret no scan sees any more is not closed: its
note reads `No longer visible to the code scan of 28 Oct 2026: confirm you rotated it, then close it`, and you close
it. Either way, its open remediation items move to ready for verification (a person verifies and closes them), and
their Jira or ServiceNow ticket, if there is one, gets the note as a comment.

A file the change renames or moves takes its findings to the new path on a scan that decides them (above), unless the
new path already has a finding of that rule; the old path's then closes. Should the move fail, the findings stay open
on the old path and the repository's next scan moves them. A pull request that renames a file the default branch has
read does not decide its findings, so its scan raises what it finds at the new path as new findings; when the change
reaches the default branch, those stay, the old path's open code and IaC findings close, and a verdict a person gave
the old ones (accepted risk, false positive) stays behind on the old path. Git reports a rename only for a file that
is at least half unchanged (its default): a file renamed and largely rewritten reads as a deleted file and a new one,
so its open code and IaC findings close at the old path and new ones open at the new path, without a verdict a person
gave the old ones. With `paths` set, a deletion or rename outside those paths is not in the diff Valystrum reads, so
its findings neither close nor move, while the renamed file is still sent and scanned at its new path.

A person's verdict wins: a finding marked accepted risk or false positive stays as it is, and one a person reopened
stays open until a scan finds it again and a later scan no longer does. A resolved finding, closed by a scan or by a
person, opens again when a scan that decides it finds it again, with a new SLA deadline. Its remediation items
waiting for verification go back to in progress, and their Jira or ServiceNow ticket is told (`Found again: the
finding's source reports it again, so the fix did not hold`). An item a person closed stays closed.

A finding that only a pull request's branch ever carried stays open after that pull request is abandoned or closed
without merging. It closes when a scan of the default branch reads the file without it (a push there that changes the
file), or when you close it in **Findings**.

### What blocks a merge, and what does not

The step fails when the scan reports any **critical or high** finding (with `failOnFindings: true`). Code analysis
and the IaC checks read each changed file whole, so a critical or high finding anywhere in a file the change touches
fails the step, including one that was there before the change. The secret check reads only the lines the change
adds.

The step's verdict comes from the scan alone. Marking a finding accepted risk or false positive in Valystrum keeps it
that way in the register, but the next scan that reads its file reports it again and fails the step. A pipeline that
should only report sets `failOnFindings: false`.

A scanner outage never blocks you unless you ask it to. When the scan endpoint cannot be reached or refuses the
request, the step passes with an error on the run (`Valystrum scan failed (HTTP <code>)`); when the platform answers
that it could not complete the scan, or its code and IaC scanner did not finish the files sent, it passes with a
warning. Each says what did not run. `failOnError: true` fails the step in all three cases. Turn it on once the setup
works, or a rotated secret or a plan change turns the gate off without failing a run.

### Where the findings show

- Each finding as an error (critical, high) or warning (medium, low) on the run's summary, with its file and line,
  through `##vso[task.logissue]`.
- The scan's summary on the run's **Extensions** tab (`##vso[task.uploadsummary]`), and in the step's log.
- The summary (the 20 most severe findings, and how many more) and `valystrum-scan.env`, written to
  `$(Agent.TempDirectory)/valystrum-reports`, which Azure Pipelines empties after every job. To keep them, add
  `- publish: $(Agent.TempDirectory)/valystrum-reports` with an `artifact` name and `condition: succeededOrFailed()`
  after the step, in the same job.
- The variables `VALYSTRUM_PASSED`, `VALYSTRUM_FINDINGS` and `VALYSTRUM_SCAN_ID` for the job's later steps. They are
  plain job variables, not output variables: other jobs and stages do not see them. A step after a scan that failed
  on findings runs only with a `condition` such as `succeededOrFailed()`.
- Valystrum: the **Dev Pipeline** module and **Findings**, one finding per repository, rule and file.
- A leaked secret also lands in **Data Security**'s secrets inventory (**Secrets**), beside one a manual scan found.

A detected secret is only ever shown as a masked preview (`AKIA••••3456`), in the log and in Valystrum. No comment is
posted on the pull request: the GitHub action's comment needs a GitHub token, which these templates do not send.

In a public Azure DevOps project, anyone can read the pipeline's runs and logs. The log and the run's summary name
each finding's rule, file and line, with a secret shown only as its masked preview.

## The SBOM upload

### SBOM parameters

| Parameter | Default | What it does |
|---|---|---|
| `url` | required | `https://app.valystrum.io/api/v1/<org>/sbom/ingest` |
| `secret` | `$(CS_WEBHOOK_SECRET)` | The repository's CI secret |
| `source` | `$(Build.Repository.Name)` | The label the components are grouped under. It also picks the CI key, so it must equal the repository the key was issued for |
| `path` | `.` | The directory holding the manifests. Its subdirectories are not searched |
| `ecosystem` | `auto` | Every generator whose manifest is present, or a space-separated subset of `npm python go maven` |
| `asset` | empty | The name or hostname of the Valystrum asset these components belong to. Empty, the components link to an asset whose name or hostname equals `source` (case aside), if there is one. A linked asset ties the components to it and to the service it belongs to on the security graph, and the licence findings name it. When nothing matches, the components stay unlinked and the upload still succeeds |
| `complete` | `false` | `true` when this step's SBOM is the whole of the source: the source's components it no longer lists are removed in Valystrum. A CVE finding resolves unless the SBOM still lists that package at a version the CVE still affects (the finding then moves to that version), and a licence finding resolves once none of the SBOM's components carries that licence. It applies only when every component in the SBOM has a version; otherwise the upload only adds. Leave it `false` when several steps upload parts of one source |

Run it from the default branch only (the example's `condition`), after installing your dependencies: the npm
generator reads the installed `node_modules`, not the lockfile alone, and an SBOM with no components fails the step.
The agent needs your project's toolchain (node and npm, python3 with venv, go, or mvn).

Unlike the scan, the SBOM step has no fail-open rule and no `failOnError`. It fails the step when there is no
manifest, when a generator fails, when the SBOM has no components, or when Valystrum does not accept the upload after
its retries (any answer but 200 or 201). The example runs it in a job of its own, so it never fails the scan's job.
The example's two jobs do not depend on each other: they run side by side when the pool has room, and the SBOM job
uploads whatever the scan's verdict. To upload only after the scan passed, add `dependsOn: valystrum_security_scan` to
the SBOM job; its `succeeded()` then reads the scan's job.

The example sets `complete: true`. A component without a version (an unpinned line in `requirements.txt`, for
example) is left out of the inventory and makes the whole upload add-only, with no warning: it is accepted as usual
and `VALYSTRUM_REMOVED` reads 0. Pin every line, as `pip freeze` or `pip-compile` writes the file, or scan from
`poetry.lock` or `Pipfile.lock`. With `complete`, the last upload wins, because Valystrum does not know which commit a
bill comes from. A pull request or another branch uploading under the same `source` would replace the inventory with
its own dependencies, which is why the example runs the step from the default branch only. Two default-branch runs
that finish out of order can also put an older set back. To keep them in order, set `batch: true` under the
pipeline's `trigger` (the example does not): a new run then waits for the running one and builds every change since,
which the scan reads as its last commit only.

The step reads `path` itself, not its subdirectories. Several steps under one `source` must leave `complete` off, and
then nothing they stop listing is ever removed. A repository with several manifest directories can keep `complete` in
two ways. One: a step per directory, each with its own `path` and `source` (for example `acme/mono/billing`), a CI key
issued for exactly that label in step 1 (each takes a repository slot and has its own secret, stored in a variable of
its own and passed in that step's `secret`), and `complete: true`. Two: one step from a manifest that covers every
module (a Maven aggregator `pom.xml`).

The first way, as a job per module beside the example's `valystrum_sbom`:

```yaml
  - job: valystrum_sbom_billing
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'), ne(variables['Build.Reason'], 'PullRequest'))
    steps:
      - checkout: self
      - script: npm ci --ignore-scripts --no-audit --no-fund
        workingDirectory: services/billing
      - template: templates/sbom.yml@valystrum
        parameters:
          url: https://app.valystrum.io/api/v1/acme/sbom/ingest
          secret: $(CS_WEBHOOK_SECRET_BILLING)
          source: acme/mono/billing
          path: services/billing
          complete: true
```

Give each SBOM step a job of its own: every step writes the same files under
`$(Build.ArtifactStagingDirectory)/valystrum` and sets the same `VALYSTRUM_COMPONENTS` and `VALYSTRUM_REMOVED`, so a
second step in the same job replaces the first's.

A source no longer uploaded (a renamed or archived repository, a module that left) keeps its components and their
open findings. **SBOM & Licences** marks it stale under **Sources by age** after 30 days, and the **Retire this
source** panel on its page removes its components and resolves their open CVE and licence findings (accepted risks
and false positives stay); its **Retire source** button asks you to confirm first. Over the API:
`POST /api/v1/<org>/sbom/retire` with `{"source": "<the label>"}` from a signed-in session. A member who can upload an
SBOM can retire a source, the retire is recorded on the audit trail, and a later upload under the same label starts
the source again.

A source that still exists but rarely changes shows as stale too, since the example uploads only when the default
branch is pushed. A scheduled run keeps it fresh. Add a `schedules:` block for the default branch; `always: true`
matters, since Azure Pipelines otherwise skips a scheduled run when nothing changed since the last one:

```yaml
schedules:
  - cron: "0 3 * * 1"   # Mondays at 03:00 UTC
    displayName: Weekly SBOM
    branches:
      include:
        - main
    always: true
```

The example's SBOM job runs on it as on a push, and the scan reads the last commit's change again.

Valystrum matches the components at upload against the CVE records it already holds, so a vulnerable one shows when
the step finishes; the nightly CVE update adds advisories it did not hold yet. When CISA newly lists one of their CVEs
as known exploited, Valystrum's exploited-vulnerability alert names the finding, and one you accepted is flagged for
review. When OSV withdraws an advisory or takes the package out of it, the nightly update resolves the component's
CVE finding, whether or not the source is uploaded again, noted `Resolved by the SBOM scan of 28 Oct 2026: OSV no
longer lists this package as affected by this CVE: the advisory was withdrawn or corrected`.

Each component's licence is classified, and a licence your organisation's policy flags raises one finding per source
and licence. The default policy flags strong and network copyleft, proprietary, and unrecognised or undeclared
licences.

The step sets `VALYSTRUM_COMPONENTS` and `VALYSTRUM_REMOVED` (plain job variables, as the scan's are) and puts its
summary (components ingested and removed) on the run's **Extensions** tab. The SBOM, its summary and
`valystrum-sbom.env` are written to `$(Build.ArtifactStagingDirectory)/valystrum`, which Azure Pipelines empties
before each new run; to keep the SBOM, add `- publish: $(Build.ArtifactStagingDirectory)/valystrum` with an
`artifact` name after the step.

### The generators

| Manifest | Generator | How it and everything it installs are locked |
|---|---|---|
| `package-lock.json` | `@cyclonedx/cyclonedx-npm` 6.0.1 | its whole tree from a lock file carried in the script (`npm ci`), each package by its SHA-512, fetched through your npm registry; nothing is resolved |
| `poetry.lock`, `Pipfile.lock` or `requirements.txt` (the first found) | `cyclonedx-bom` 7.6.0 | its whole tree from a hashed requirements file carried in the script (`pip --require-hashes --no-deps`), each wheel by its SHA-256, in a virtual environment; nothing is resolved |
| `go.mod` | `cyclonedx-gomod` 1.12.0 | `go run` at that version builds from the module's own `go.sum`, every module checked against Go's checksum database (sum.golang.org) |
| `pom.xml` | `cyclonedx-maven-plugin` 2.9.3 | the plugin's version fixes every dependency's version, each checked against the repository's checksums (`--strict-checksums`) |

Each generator is pinned to its newest release of 2026-10-28. Only those four manifests are read: a .NET (NuGet),
Gradle, Yarn or pnpm project gets no components from the step, which then fails with `No supported manifest found`
when nothing else is in `path`. Several ecosystems in one directory are merged into one component list.

Valystrum reads the SBOM's top-level component list. The npm generator lists a package that npm installed inside
another package's own `node_modules` (a second version of a dependency) under that package rather than at the top, so
such a package is not in the inventory and is not matched against CVEs.

The SBOM step runs on Linux agents. On a macOS agent the npm, Go and Maven generators run, but the Python one cannot
install: its lock covers CPython 3.9 and later on Linux only (x86_64 and aarch64), so leave `python` out of
`ecosystem` there. Windows agents are not supported. The npm generator asks for Node.js 20.18 or later (22.9 or later
on the 22 line) and npm 9 or later, and runs without its optional schema validators, which Valystrum does not need
because it reads the components itself.

The npm generator is installed from the registry your project's npm configuration names, but from a directory of its
own, so credentials in the project's `.npmrc` do not reach it: a registry that needs a token, such as an Azure
Artifacts feed, needs that token in the agent's user-level `~/.npmrc` too. The generators are fetched when the step
runs, so a self-hosted agent reaches, besides Valystrum, your npm registry, PyPI (or the index your pip configuration
names), the Go module proxy and checksum database (`proxy.golang.org`, `sum.golang.org`, unless `GOPROXY` and
`GOSUMDB` say otherwise) and your Maven repositories.

With `ecosystem: auto`, every manifest in `path` runs its generator, and one whose toolchain the agent lacks fails the
step: name the ecosystems the agent has. An ecosystem you name whose manifest is not in `path` is skipped without a
message. The Maven and Go generators resolve your project's own dependencies, so a private feed needs its credentials
on the agent before the step: the `MavenAuthenticate@0` task for an Azure Artifacts Maven feed, and `GOPRIVATE` with
git credentials for private Go modules.

## What is sent, and what never is

The scan sends the repository name, the source branch, the commit, the pull request's number, the commit's committer
time (`committedAt`, never later than now), the repository's default branch (`defaultBranch`) and a number that grows
with each run (`sequence`), the diff (base64) and, with `sendFileContents`, the changed files' contents: at most 300
files, each at most 512 KB, about 1.5 MB in all, binary files never; the whole request stays under 2 MB (over it, the
files are dropped and only secrets are scanned). The SBOM upload sends the CycloneDX document the generator wrote
(with several generators, one merged list of their components), of which Valystrum reads each top-level component's
name, version, purl and licence; with it go the source label, the asset name and `complete`. Each request is signed with
HMAC-SHA256 over `"<unix seconds>.<body>"` under your CI secret, in the header `X-CS-Signature: t=<seconds>,v1=<hex>`;
Valystrum accepts a signature once and within five minutes, so every retry is signed afresh. The step retries on no
answer, 408, 429 and 5xx (three attempts for the scan, four for the SBOM).

Never sent: the CI secret itself, other pipeline variables, files the change did not touch, the repository's
history, or anything else on the agent. Valystrum does not keep the diff or the files: it scans them and keeps the
scan record, the findings (a secret only as its masked preview, with a one-way hash of it in the secrets inventory to
recognise it again) and the SBOM's components.

## Troubleshooting

| Symptom | Cause |
|---|---|
| `VALYSTRUM_SECRET is empty` (the step fails whatever `failOnError` says) | The variable `CS_WEBHOOK_SECRET` is not defined for this run, its name differs (a Key Vault secret has dashes in its name: pass its macro in `secret`), its variable group is not linked to the pipeline, or the run is a pull request from a fork, which gets no secrets unless the pipeline's settings allow it (read step 2 of the setup before you allow it) |
| `This is not a git checkout: run the scan in the repository's working copy.` (the step fails whatever `failOnError` says) | The job has no `checkout: self`, or it checks out more than one repository, which puts each in a folder of its own under `$(Build.SourcesDirectory)`: scan in a job that checks out only your repository |
| `No changes to scan.` | The diff is empty: nothing changed under `paths`, or a shallow clone holds no earlier commit to compare with (check out with `fetchDepth: 0`) |
| `Base '...' is not in this clone; falling back to the previous commit` | Check out with `fetchDepth: 0` |
| HTTP 401 `Invalid signature: sign with this repository's CI key` (the scan and the SBOM upload alike) | One answer for each of these, so it tells nobody which organisations exist or which repositories have a key. A wrong or rotated secret in `CS_WEBHOOK_SECRET`. The organisation slug in `url` is wrong. Or there is no active key for this repository (there is no organisation-wide key to fall back on): step 1 was not run for it, or the key names it differently from `Build.Repository.Name` (the Valystrum step does not print it; the checkout step's log names the repository. Set `repo`, and `source` for the SBOM). A renamed repository: `PATCH /api/v1/<org>/pipeline/config/<keyId>` with `{"repo": "<new name>"}` (the key's id is in `GET /api/v1/<org>/pipeline/config`), and see below the table |
| `Valystrum scan failed (HTTP 000)` or `Valystrum ingest failed (HTTP 000)` | No answer: the agent cannot reach `app.valystrum.io` over HTTPS (a firewall, a proxy, DNS), or a scan took longer than 120 seconds on each of its three attempts. The scan passes with that error unless `failOnError` is true; the SBOM step fails after its four attempts |
| HTTP 401 `Signature timestamp outside the five-minute window` | The agent's clock is off by more than five minutes |
| HTTP 401 `Signature already used` | The same signed request reached Valystrum twice. The step signs each attempt afresh, so look for a proxy between the agent and Valystrum that replays requests |
| HTTP 403 `FeatureLocked` | The organisation is below the Gold plan |
| SBOM: HTTP 403 `Organization is suspended` | The organisation is suspended in Valystrum: ask its administrator |
| SBOM: HTTP 400 `No valid components found in SBOM payload` | No top-level component in the SBOM carries both a name and a version |
| HTTP 409 `QuotaExceeded` when issuing a key | The plan's repositories are all taken: revoke a key you no longer use, or add repositories |
| HTTP 413 | The scan's request is over 2 MB even without file contents (narrow it with `paths`), or the SBOM is over 8 MB |
| HTTP 429 | More than 60 scans, or 30 SBOM uploads, a minute for the organisation, counted only once a request's signature checks out; or more than 300 scan requests, or 150 SBOM requests, a minute from one address, signed or not (agents behind one NAT share an address) |
| Every run warns `could not complete the scan (scan_error)` | The platform's scanner failed after it accepted the request |
| Code analysis reported as `not_configured`, `timeout` or `error` | Only the checks named ran; with `failOnError: true` the step fails |
| `jq is not installed, and jq 1.8.2 could not be fetched` | A self-hosted agent without jq that cannot reach github.com, or whose processor is neither x64 nor arm64: install jq. The scan then passes with that error unless `failOnError` is true; the SBOM step fails |
| jq: `cannot execute binary file` on a self-hosted macOS agent | The step fetched the Linux build of jq: install jq on the agent |
| `No supported manifest found` or `0 components` | No manifest in `path` (a NuGet, Gradle, Yarn or pnpm project has none the step reads), or the dependencies were not installed before the step |
| The first run waits: `This pipeline needs permission to access a resource` | The pipeline's first use of the GitHub service connection or the imported repository: an administrator opens the run and chooses **Permit** |
| The template is not found | The `resources` block names another repository, tag or service connection than the one you published or imported |

After a rename, either keep the old name: leave the key as it is and set the scan's `repo` and the SBOM's `source` to
the name the key names. Or move the key to the new name (the `PATCH` above): scans then file findings under the new
name, and the findings raised under the old name are neither updated nor closed by them, so resolve those in
**Findings**. The components uploaded under the old `source` stay until you retire that source (see
[The SBOM upload](#the-sbom-upload)).

## Updating

Releases follow semantic versioning. Move your `ref` to a new tag when you choose to; the rules the scan applies live
in Valystrum and change with the platform, not with this repository. The script inside each template is written from
one canonical copy in the Valystrum repository, which also serves the GitLab, AWS CodeBuild and Google Cloud Build
integrations, so the four run the same script and a fix is made once for all of them.

## Support

Questions, and what your runs show: [support@valystrum.com](mailto:support@valystrum.com), or **Contact support** in
Valystrum's Help menu. Report a security problem in these templates to
[security@valystrum.com](mailto:security@valystrum.com).
