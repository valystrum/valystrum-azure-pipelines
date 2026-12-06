# Valystrum for Azure Pipelines

Azure Pipelines templates: scan each pull request with Valystrum for leaked secrets, code weaknesses (SAST) and IaC misconfiguration, and upload a CycloneDX SBOM.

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
`valystrum/valystrum-pipeline` and `valystrum/valystrum-sbom`; in their releases written for Valystrum v0.22.0, the
request, the signature and the retries are the same, and so is the scan's failure rule (the SBOM upload has no opt-out).
On an Azure Repos pull request the scan also posts its findings as one comment, updated on every push. Releases are
listed in [CHANGELOG.md](CHANGELOG.md).

> **Status, 2026-11-20.** Written for Valystrum v0.22.0 and later (app.valystrum.io has run it since 2026-10-30). The templates have not yet run in a real Azure DevOps organisation: they
> were run in emulation and checked against Azure Pipelines' published YAML schema, so your first pipeline is their
> first real run. Tell us what it shows at [support@valystrum.com](mailto:support@valystrum.com), or with **Contact support** in Valystrum's Help menu.


## Quick start

```yaml
resources:
  repositories:
    - repository: valystrum
      type: github
      name: valystrum/valystrum-azure-pipelines
      ref: refs/tags/v2.0.0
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
the key again for the same repository (over the API, the same `repo` with `"regenerateSecret": true`); rotating a
live key takes no slot, but issuing a revoked key again takes one. The new secret is shown once and the old one stops
working at once, so update `CS_WEBHOOK_SECRET` straight away. A rotation also starts the repository's scan and SBOM
order again (see [What it compares, and the
branch](#what-it-compares-and-the-branch)). **Revoke** on the key's row, or `DELETE /api/v1/<org>/pipeline/config/<keyId>`, ends a key and frees its slot;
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
default branch. A fork's pull request is sent as `<fork>:<branch>` (the fork's repository path, then its branch), a
name no branch of your repository can have (git refuses a colon in a branch name), so a fork's `main` never counts
as your default branch.

**3. Reference this repository** under `resources: repositories` as in the quick start. A GitHub repository needs a
GitHub service connection (**Project settings, Service connections**); name it in `endpoint`. To keep a copy inside
Azure DevOps instead, import this repository into Azure Repos and reference it with `type: git` and
`name: <project>/valystrum-azure-pipelines`. Pin a release tag (`refs/tags/v2.0.0`), so a new release reaches your
pipelines only when you move it.

**4. Add the steps** as in the example, with `<org>` (`acme` in the example) replaced by your organisation's slug and
`github-valystrum` by your service connection's name. **Settings, CI pipeline keys** shows the scan's URL; the SBOM's
is the same with `sbom/ingest` in place of `pipeline/scan`. The example names your default branch three times: under
`trigger`, in the scan's `defaultBranch` and in the SBOM job's `condition` (`refs/heads/main`); change all three if
yours is not `main`. Its `NodeTool` and `npm ci` steps are for an npm project (a Yarn or pnpm project runs its own install there). Only the npm generator needs the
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

**Optional: the pull request comment (Azure Repos).** The scan posts its findings as one comment on the pull request,
updated on every push, with the job's own access token. Grant the build service **Contribute to pull requests** on
the repository (**Project settings, Repositories**, the repository, **Security**): the identity is `<project> Build
Service (<organisation>)` when the pipeline's job authorization scope is the current project, else `Project Collection
Build Service (<organisation>)`. Valystrum posts the comment from its own servers to your collection URL, so on Azure
DevOps Server that address must be reachable from the internet over HTTPS. `prComment: false` turns the comment off.

**6. Open a pull request.** A green first run reads `Scan complete: 0 finding(s), passed=true.`, and the SBOM job
on the default branch `Ingested N components into Valystrum as source 'acme/web-api'`. The scan then shows in
Valystrum's **Dev Pipeline** module, its findings in **Findings**, and the components under **SBOM & Licences**.

## The security scan

### What it checks

| Check | Reads | Finds |
|---|---|---|
| Leaked secrets | the lines the change adds | AWS access keys, GitHub tokens, Stripe live secret keys, private keys, Azure storage account keys, Azure Service Bus and Event Hubs shared access keys and Azure DevOps personal access tokens (critical); Google API keys, Slack tokens and Azure SAS tokens (high); JWTs and generic API keys (medium: reported, never blocking) |
| Code analysis (SAST) | each changed file, whole | weaknesses in JavaScript and TypeScript, Python, Java, Go, C#, Scala, Kotlin, Swift and Objective-C, with Opengrep and a licence-clean rule pack: an error-level rule is high, a warning medium, an info low, and command, SQL, code or eval injection, unsafe deserialisation, hard-coded credentials and SSRF are critical |
| IaC | each changed file, whole | Terraform, CloudFormation, Azure Resource Manager templates (JSON), Kubernetes, Helm and Dockerfiles, with Trivy's checks: critical, high and medium as Trivy grades them; low is not reported |

Secrets are not reported in the common lock files (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `poetry.lock`,
`Gemfile.lock`, `go.sum`, `Cargo.lock`), in `node_modules`, `vendor`, `dist`, `build`, `out`, `coverage` or `.next`
directories, in minified, snapshot or source-map files, or in `.example`, `.sample`, `.template` or `.dist` files, and
neither is a value that reads as a placeholder (one containing `example`, `xxxx`, `changeme`, `dummy` or `redacted`,
for example). An Azure storage account key is found where Azure writes one (a connection string's `AccountKey`, or a
setting named for a storage or account key), a shared access key in a Service Bus, Event Hubs, Relay or IoT Hub
connection string, a SAS token from its `sv=` version to its signature, and an Azure DevOps personal access token in
its 84-character form, or in the older 52-character form when a name beside it says Azure or DevOps. Bicep files, Ruby and PHP code and any language not listed get the secret check only.
Code analysis and the IaC checks see only the files the step sends, not the rest of the repository, so a Helm value
set in a file the change did not touch is unknown to them. Trivy checks a Terraform module as a whole, so a change to
one `.tf` or `.tf.json` file also sends every other Terraform file in its directory (`*.tf`, `*.tf.json`, `*.tfvars`
and `*.tfvars.json`, not its subdirectories), after the changed files and within the same caps, with the list of them.
Valystrum counts a Terraform file as read only when every file on its directory's list arrived: a module read in part
can miss a finding that is still there.

### Scan parameters

| Parameter | Default | What it does |
|---|---|---|
| `url` | required | `https://app.valystrum.io/api/v1/<org>/pipeline/scan` |
| `secret` | `$(CS_WEBHOOK_SECRET)` | The repository's CI secret, as the macro of a secret variable |
| `repo` | `$(Build.Repository.Name)` | The repository as its CI key names it. It picks the key, so it must match exactly |
| `defaultBranch` | empty: what the clone's `origin` names, when it names one | The repository's default branch, which Azure Pipelines does not name: a scan of it decides a finding once it has read the file. Set it (the example does); left unknown, the step warns |
| `paths` | empty | Space-separated pathspecs that narrow the diff, and so the secret scan (`infra/ app/`). A file renamed or moved into or out of them is kept with both its paths. The files sent for code analysis are every changed file all the same |
| `sendFileContents` | `true` | Send the changed files, which code analysis and the IaC checks need. Off, only secrets are scanned |
| `failOnFindings` | `true` | Fail the step on a critical or high finding. Off, the step only reports |
| `failOnError` | `true` | Fail the step when the scan could not run (no answer, a refusal such as a wrong secret or HTTP 413 over 2 MB), the platform could not complete it, its code and IaC scanner did not finish the files sent, or Valystrum could not read every line of the change for secrets (a file of the diff it could not read, a binary file read only in part or not at all): nothing, or not everything, was checked. `false` lets such a step pass with a warning, which accepts that a change nobody checked goes through |
| `prComment` | `true` | On an Azure Repos pull request, post the findings as one comment, updated on every push, with the job's own access token (`System.AccessToken`), which goes with each scan and is never stored. The build service needs **Contribute to pull requests** on the repository; without it nothing is posted and the scan is not affected |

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
Valystrum orders a branch's scans), the commit's time and the `defaultBranch` parameter. Azure Pipelines does not
name the commit before a push, so on a push the step asks Valystrum for the last commit of the branch it scanned and
diffs against it when the pushed commit descends from it: a push of several commits is read whole, a secret added
and overwritten inside it included. The first push of a branch, a push after a force-push that dropped that commit,
and a rerun of the commit Valystrum last scanned diff against the commit before instead. **Check out with
`fetchDepth: 0`** (`- checkout: self` with `fetchDepth: 0`, as the example does; the step template does not check
out). A shallow clone is deepened first when the agent may. When it cannot be (a private repository, since the checkout
keeps no credentials) and the clone does not hold the base or the commit before (Azure Pipelines' shallow default,
`fetchDepth: 1`), no diff shows the change, and the step **fails** with `the history needed to find the changed files
is missing: use a full checkout`, unless `failOnError: false`. A repository's first commit passes with nothing to scan.

Deepening a shallow clone, fetching the commit Valystrum last scanned when the clone does not hold it, and asking
`origin` for its default branch when `defaultBranch` is empty, are git calls to your repository after the checkout.
Azure Pipelines' checkout keeps no credentials for later steps unless it sets `persistCredentials: true`, so on a
private repository they fail and the step goes on without them: check out with `fetchDepth: 0` and set
`defaultBranch`, as the example does.

Each scan that reads a file in full is its branch's read of it. Once the default branch has read a file, its scans
decide that file's findings: a fix closes a finding when it reaches the default branch (a leaked secret stays open and
asks you to confirm you rotated it: a secret taken out of the code is still known to whoever copied it), and a pull
request or an old branch that still carries the finding neither reopens nor holds it. Until the default branch has
read the file, every branch that read it holds the finding while its latest scan still finds it, so a fix on a pull
request closes a finding only when the default branch has not read that file and no other branch still finds it.
Scanning the default branch as well (the example does) is how it reads the code. A build that finishes after a newer
one of the same branch cannot reopen what the newer scan closed, and a rerun of failed jobs keeps its build's id.
Rotating the repository's key, or rebinding it to a new name, starts the order of its scans and of its complete SBOM
uploads again: the build ids already recorded are set aside, the next scans are ordered against them by the commit's
time, and the next complete SBOM upload is taken whatever its id, so a move from another CI system whose numbers ran
higher is read in order once you rotate the key for it.
Without a default branch (`defaultBranch` empty and the clone's `origin` naming none), no branch has the last word: a
finding closes only when the latest scan of every branch that read its file no longer finds it, and a scan of any
branch that still finds it reopens it, an old pull request's included.

A pull request completed with a merge commit or a squash lands as one commit whose change is the whole pull request,
so the default branch's scan reads every file it touched. Completed by rebase (Azure Repos' rebase and fast-forward,
GitHub's rebase and merge), the push is diffed from the default branch's last scanned commit, so its scan reads every
file the pull request touched too, unless the default branch has no scan yet.

A scan closes a finding only when it reads the finding's file and no longer finds it there. A code or IaC finding
needs a file the code and IaC scanner read to the end: with `sendFileContents: false`, for a file over the caps, a
file the scanner could not parse or a binary file, or when that scanner did not finish, the file is not read and
nothing in it closes. A secret needs the whole file sent, which Valystrum reads again in full (the scan itself reads
only the added lines). A file the change deletes closes its code and IaC findings. A closed finding is resolved with a
dated note (`Fixed: not found by the code scan of 28 Oct 2026`). A secret no scan sees any more is not closed: its
note reads `No longer visible to the code scan of 28 Oct 2026: confirm you rotated it, then close it`, and you close
it. Either way, its open remediation items move to ready for verification (a person verifies and closes them), and
their Jira or ServiceNow ticket, if there is one, gets the note as a comment. When Valystrum could not finish closing
what a scan no longer finds, the repository's next completed scan finishes it.

Three more cases prove no fix. A Terraform file needs its whole directory sent (see [What it checks](#what-it-checks)).
A file where the scan reports a leaked secret is not read for code and IaC findings, since a finding on the secret's
own line is reported once, as the secret. And a finding whose rule the scan no longer runs (Valystrum moved its rule
pack, a scanner's version or the IaC severity floor, and that rule did not run) is not taken for fixed: a critical or
high one stays open with the note `No longer checked by the code scan of 28 Oct 2026: the check that raised it was
retired. Confirm it is fixed, then close it`, and a lower one is resolved with `Resolved by the code scan of 28 Oct
2026: no longer checked, as the scan's rules changed and no longer run the rule that raised it`.

A file the change renames or moves takes its findings to the new path on a scan that decides them (above), unless the
new path already has a finding of that rule; the old path's then closes. Should the move fail, the findings stay open
on the old path and the repository's next scan moves them. A pull request that renames a file the default branch has
read does not decide its findings, so its scan raises what it finds at the new path as new findings; when the change
reaches the default branch, those stay, the old path's open code and IaC findings close, and a verdict a person gave
the old ones (accepted risk, false positive) stays behind on the old path. The step asks git for renames over the
whole change, before `paths` narrows it, and counts a file as renamed when at least 30% of it is kept, so a file moved
into or out of your `paths`, or moved and largely rewritten, keeps its findings and their verdicts. A file kept at
less than 30% reads as a deleted file and a new one, so its open code and IaC findings close at the old path and new
ones open at the new path, without a verdict a person gave the old ones. With `paths` set, a deletion outside those
paths is not in the diff Valystrum reads, so its findings do not close. A path with any character in it, a non-ASCII
one or a double quote included, is read as it is.

A person's verdict wins: a finding marked accepted risk or false positive stays as it is, and one a person reopened
stays open until a scan finds it again and a later scan no longer does. A resolved finding, closed by a scan or by a
person, opens again when a scan that decides it finds it again, with a new SLA deadline. Its remediation items
waiting for verification go back to in progress, and their Jira or ServiceNow ticket is told (`Found again: the
finding's source reports it again after it was resolved`). An item a person closed stays closed.

A finding that only a pull request's branch ever carried stays open after that pull request is abandoned or closed
without merging, or its branch deleted: Azure Pipelines runs no pipeline for either, so Valystrum is not told. It
closes when a scan of the default branch reads the file without it (a push there that changes the file), or when you
close it in **Findings**. Or tell Valystrum yourself, with a pipeline of your own run by hand with the branch's name:
the template reads `VALYSTRUM_DELETED_BRANCH` from the job's variables, tells Valystrum the branch is gone and scans
nothing. Keep the pipeline in the same repository as your scan pipeline, so the template names the repository as
your scan does (the same `repo` too, if your scan sets one), with the same `CS_WEBHOOK_SECRET` (step 2).

```yaml
# Run by hand (Run pipeline) with the name of the branch that is gone.
trigger: none
pr: none
parameters:
  - name: branch
    displayName: The branch that was deleted
    type: string
resources:
  repositories:
    - repository: valystrum   # the same block as your scan pipeline's, at the same release
      type: github
      name: valystrum/valystrum-azure-pipelines
      ref: refs/tags/<the release your scan pipeline pins>
      endpoint: github-valystrum
pool:
  vmImage: ubuntu-latest
variables:
  VALYSTRUM_DELETED_BRANCH: ${{ parameters.branch }}
steps:
  - checkout: none
  - template: templates/security-scan.yml@valystrum
    parameters:
      url: https://app.valystrum.io/api/v1/acme/pipeline/scan
      defaultBranch: main
```

The step logs `Valystrum was told <branch> is gone: it no longer holds the N finding(s) it had read.` The branch then
holds none of its findings, and a scan of it still running, of a commit made before, changes nothing. A finding no
other branch holds is resolved by the default branch's first scan after that, noted `Resolved by the code scan of
<day>: no branch holds it any more, since the branch that carried it was deleted` (a leaked secret instead asks you to
confirm its rotation). The default branch is never told gone: the step answers `<branch> is the default branch:
nothing to tell.` when `defaultBranch` names it; otherwise Valystrum ignores a notice for the branch your scans name
as the default. For a fork's branch, give the name its scans sent, `<fork>:<branch>`. When Valystrum cannot be told,
the step fails with `Valystrum could not be told that <branch> is gone: its findings stay as they are.` (with
`failOnError: false` it warns and passes). The Secrets inventory's rows stay as they are: a secret pushed to a branch was pushed.

### What blocks a merge, and what does not

The step fails when the scan reports any **critical or high** finding (with `failOnFindings: true`). Code analysis
and the IaC checks read each changed file whole, so a critical or high finding anywhere in a file the change touches
fails the step, including one that was there before the change. The secret check reads only the lines the change
adds.

A finding someone decided on in Valystrum does not block. One marked accepted risk or false positive there is
still reported, and no longer fails the step; resolving one does not count (a scan that finds it again reopens it,
and it blocks). A `nosemgrep` comment in code, or `trivy:ignore:<check>` in an infrastructure file, silences a
finding too, on the record: the scan still reports it, it does not fail the step, and Valystrum records it as an
accepted risk naming the file, line and commit, so its register shows who silenced what. Take the comment out and the
next scan fails on it again. A pipeline that should only report sets `failOnFindings: false`.

On the run, neither kind is marked: a critical or high finding someone accepted, called a false positive or silenced
inline is still an error with its file and line in the log and on the run's summary, and the pull request comment
counts it, while the step passes. The scan's page in Valystrum's **Dev Pipeline** module names them: `Passed: 1
critical or high finding was taken off the gate, suppressed inline or accepted in the register`.

A scan that did not run, or did not finish, fails the step: a change nobody checked must not pass as one that was
checked. That is when the scan endpoint cannot be reached, times out, answers a 5xx after three attempts or refuses
the request (`Valystrum scan failed (HTTP <code>)`, HTTP 413 over 2 MB included), when the platform answers that it
could not complete the scan, when its answer is not one JSON object carrying a verdict (a proxy's page, a body without
a boolean `passed` and a list of `findings`, one that lists `errors`), when its code and IaC scanner answered anything
but `ok` for the files sent, when the changed files took the request over 2 MB and went without their contents, when
Valystrum could not read every line of the change for secrets (a file of the diff it could not read, or a binary file
read only in part or not at all), and when the agent has no jq and cannot fetch one. The error on the run says what happened, that nothing (or not
everything) was checked, and how to opt out. `failOnError: false` is that opt-out: each of these then passes with a
warning that says what did not run, and you accept that a change nobody checked, an outage of Valystrum's or a request
over 2 MB, goes through.

A file left out on its own (over 512,000 bytes, past the 300th, past about 1.5 MB of contents) is not sent, so its code
and IaC are not analysed (its diff is still read for secrets). That does not fail the step: the log warns and the
summary names each such file (20 at most, then a count). A file is measured as it is sent, in UTF-8: each byte of
another encoding counts three.

A scan whose code scanner was busy or timed out (it serves every organisation from two slots) goes again, whole, at
most three tries 15 to 25 seconds apart, each a scan of its own in Valystrum; a timeout on the third fails the step as
above, as does a clone whose history is cut off (see above: `fetchDepth: 0`). A branch's first push is compared with
the commit before. A change of documents only passes only when the code scanner answers `ok`, as any other change.

### Where the findings show

- Each finding as an error (critical, high) or warning (medium, low) on the run's summary, with its file and line,
  through `##vso[task.logissue]`.
- The scan's summary on the run's **Extensions** tab (`##vso[task.uploadsummary]`), and in the step's log.
- The summary (the 20 most severe findings, and how many more) and `valystrum-scan.env`, written to
  `$(Agent.TempDirectory)/valystrum-reports`, which Azure Pipelines empties after every job. To keep them, add
  `- publish: $(Agent.TempDirectory)/valystrum-reports` with an `artifact` name and `condition: succeededOrFailed()`
  after the step, in the same job.
- The variables `VALYSTRUM_PASSED`, `VALYSTRUM_FINDINGS`, `VALYSTRUM_SCAN_ID` and `VALYSTRUM_CHECKED` for the job's
  later steps. They are plain job variables, not output variables: other jobs and stages do not see them. A step after
  a scan that failed on findings runs only with a `condition` such as `succeededOrFailed()`. When the scan did not run
  or did not finish, `VALYSTRUM_CHECKED` and `VALYSTRUM_PASSED` read `false`, whatever `failOnError` says, and
  `VALYSTRUM_FINDINGS` `0` (`VALYSTRUM_SCAN_ID` is then empty, or names the scan that could not complete), so a later
  step never reads such a scan as a pass. With no changes to scan, the step passes and both read `false`: nothing was checked. When jq could not be fetched,
  none is set.
- Valystrum: the **Dev Pipeline** module and **Findings**, one finding per repository, rule and file. Dev Pipeline
  says why each open finding is still open: still there, keeps coming back, rotation to confirm (a secret), reopened
  by a person, on another branch (naming the branches that still have it), no branch on record, or not rechecked (no
  later scan of its branch read its file in full).
- A leaked secret also lands in **Data Security**'s secrets inventory (**Secrets**), beside one a manual scan found.
- An Azure Repos pull request, with `prComment` on (the default): one comment, updated on every push, with the counts
  by severity and by kind, the three most severe findings with their remediation hints, the blast radius when there is
  one, and what was checked. It needs the build service's **Contribute to pull requests** permission on the
  repository. A GitHub repository built on Azure Pipelines gets no comment: the job's token cannot write to GitHub.

A detected secret is only ever shown as a masked preview (`AKIA••••3456`), in the log, the comment and Valystrum.

The blast radius: Valystrum matches the resource named by the change's most severe IaC finding, by name, against your
cloud resources (one a cloud scan found gone excepted) and your assets. When one matches, the comment and the scan's
page in **Dev Pipeline** say how many records are directly related to it and how many of the controls linked to it
have a failing check, naming up to five. A secret or code finding names no resource, so a change without an IaC
finding has no blast radius. The scan's answer to the step says whether a resource matched, not which one.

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
| `ecosystem` | `auto` | Every generator whose manifest is present, or a space-separated subset of `npm python go maven` (`npm` also reads Yarn and pnpm projects) |
| `asset` | empty | The name or hostname of the Valystrum asset these components belong to. Empty, the components link to an asset whose name or hostname equals `source` (case aside), if there is one. A linked asset ties the components to it and to the service it belongs to on the security graph, and the licence findings name it. When nothing matches, the components stay unlinked and the upload still succeeds |
| `complete` | `false` | `true` when this step's SBOM is the whole of the source: the source's components it no longer lists are removed in Valystrum. A CVE finding resolves unless the SBOM still lists that package at a version the CVE still affects (the finding then moves to that version), and a licence finding resolves once none of the SBOM's components carries that licence. It applies only when every component in the SBOM has a version; otherwise the upload only adds. Leave it `false` when several steps upload parts of one source. Valystrum honours it only for a run of the default branch: the upload names its branch and the default branch, and an upload from any other branch only adds |
| `defaultBranch` | empty: what the clone's `origin` names, when it names one | The repository's default branch, which Azure Pipelines does not name: only a run of it removes components |

Run it from the default branch only (the example's `condition`), after installing your dependencies: the npm
generator reads the installed `node_modules`, not the lockfile alone, and an SBOM with no components fails the step.
The agent needs your project's toolchain (node and npm, python3 with venv, go, or mvn).

The SBOM step has no `failOnError` and cannot be told to pass on an error. It fails the step when there is no
manifest, when a generator fails, when the SBOM has no components, or when Valystrum does not accept the upload after
its retries (any answer but 200 or 201). The example runs it in a job of its own, so it never fails the scan's job.
The example's two jobs do not depend on each other: they run side by side when the pool has room, and the SBOM job
uploads whatever the scan's verdict. To upload only after the scan passed, add `dependsOn: valystrum_security_scan` to
the SBOM job; its `succeeded()` then reads the scan's job.

The example sets `complete: true`. A component without a version (an unpinned line in `requirements.txt`, for
example) is left out of the inventory and makes the whole upload add-only, with no warning: it is accepted as usual
and `VALYSTRUM_REMOVED` reads 0. Pin every line, as `pip freeze` or `pip-compile` writes the file, or scan from
`poetry.lock` or `Pipfile.lock`. With `complete`, the step also sends the build's branch (`Build.SourceBranch`) and the
`defaultBranch` parameter, and Valystrum takes the upload as the whole source only when the two are the same: a pull
request or another branch uploading under the same `source` adds its components, removes none, and the step's log
says why. Set `defaultBranch` (the example does): with it empty and the clone's `origin` naming none, no complete
upload removes anything. A complete upload replaces only the ecosystems it lists, so when a generator did not run
(its manifest moved, or `ecosystem` left it out) that ecosystem's components and their findings stay. A licence the
SBOM does not report leaves the one Valystrum holds for the component, so its licence finding stays open, and a package
listed at a version Valystrum cannot compare with an advisory (`4.17.x`, `latest`) keeps its CVE findings open. The
example still runs the step from the default branch only. The step sends the run's build id and the commit's time with a complete upload, so of two
default-branch runs that finish out of order, Valystrum ignores the older one's upload rather than putting the older
set back, and the step's log says so: `Valystrum: A complete upload from a later run of this source has already
replaced its set: this one, from an older run, was ignored.`, with 0 components ingested and 0 removed, and the step
passes. Two complete uploads that reach Valystrum at the same moment can still interleave: to rule it out, let one
default-branch run finish before the next starts (`batch: true` under `trigger`).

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
and licence. The default policy flags strong and network copyleft, proprietary, and unrecognised
licences. A component whose SBOM entry carries no licence, whatever its ecosystem (Python's, read from a lock file, or
an npm, Maven or Go package that declares none, such as your own in-house package), is shown as licence not reported
and raises none.

The step sets `VALYSTRUM_COMPONENTS` and `VALYSTRUM_REMOVED` (plain job variables, as the scan's are) and puts its
summary (components ingested and removed) on the run's **Extensions** tab. The SBOM, its summary and
`valystrum-sbom.env` are written to `$(Build.ArtifactStagingDirectory)/valystrum`, which Azure Pipelines empties
before each new run; to keep the SBOM, add `- publish: $(Build.ArtifactStagingDirectory)/valystrum` with an
`artifact` name after the step.

### The generators

| Manifest | Generator | How it and everything it installs are locked |
|---|---|---|
| `package-lock.json`, `yarn.lock` or `pnpm-lock.yaml` (read from the installed `node_modules`) | `@cyclonedx/cyclonedx-npm` 7.0.1 | its whole tree from a lock file carried in the script (`npm ci`), each package by its SHA-512, fetched through your npm registry; nothing is resolved |
| `poetry.lock`, `Pipfile.lock` or `requirements.txt` (the first found) | `cyclonedx-bom` 9.0.2 | its whole tree from a hashed requirements file carried in the script (`pip --require-hashes --no-deps`), each wheel by its SHA-256, in a virtual environment; nothing is resolved |
| `go.mod` | `cyclonedx-gomod` 1.12.0 | `go run` at that version builds from the module's own `go.sum`, every module checked against Go's checksum database (sum.golang.org) |
| `pom.xml` | `cyclonedx-maven-plugin` 2.9.3 | the plugin's version fixes every dependency's version, each checked against the repository's checksums (`--strict-checksums`) |

Each generator is pinned to its newest release of 2026-12-06. Only those manifests are read: a .NET (NuGet) or
Gradle project gets no components from the step, which then fails with `No supported manifest found` when nothing
else is in `path`. A Yarn or pnpm project is read from the `node_modules` its install left (`yarn install
--frozen-lockfile` or `--immutable`, `pnpm install --frozen-lockfile` before the step): with none (Yarn Plug'n'Play
installs none, so set `nodeLinker: node-modules`) the step fails and says so, and a pnpm workspace
(`pnpm-workspace.yaml`) gives its root package's dependencies only, with a warning. Several ecosystems in one directory are merged into one component list.

The npm generator runs with `--flatten-components`, so a package npm installed inside another package's own
`node_modules` (a second version of a dependency) is listed at the top level, and Valystrum also reads a component
another generator nests under its parent: each is in the inventory and matched against CVEs. The Go generator runs
with `-licenses`, so each module carries the licence read from its source.

The SBOM step runs on Linux agents. On a macOS agent the npm, Go and Maven generators run, but the Python one cannot
install: its lock covers CPython 3.9 and later on Linux only (x86_64 and aarch64), so leave `python` out of
`ecosystem` there. Windows agents are not supported. The npm generator asks for Node.js 20.18 or later (22.9 or later
on the 22 line) and npm 9 or later, and runs without its optional schema validators, which Valystrum does not need
because it reads the components itself. `cyclonedx-gomod` 1.12.0 declares `go 1.26.0`, so the Go generator needs Go
1.26 or later on the agent (the `GoTool@0` task installs one): with Go 1.21 to 1.25, `go run` first downloads a Go
1.26 toolchain through your module proxy, and fails instead when `GOTOOLCHAIN` is `local` (`requires go >= 1.26.0`);
an older Go cannot build it.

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
with each run (`sequence`), the diff (base64) and, with `sendFileContents`, the changed files' contents, with every
other Terraform file of each directory a changed one is in and that directory's list (`modules`): at most 300
files, each at most 512,000 bytes, about 1.5 MB in all, binary files never (a file left out is named in the log and
the summary, and its code and IaC are not analysed); the whole request stays under 2 MB (over it, the files go
without their contents, only secrets are scanned, and the step fails unless `failOnError: false`).

On an Azure Repos repository, when `repo` (the scan) or `source` (the SBOM upload) ends in the repository's name, as
by default, the step also names the repository's host and id: `repositoryProvider` (`azure-devops`) and
`repositoryId` (`Build.Repository.ID`, which a rename keeps), with nothing to set. A GitHub or other repository built
on Azure Pipelines sends neither, since Azure Pipelines gives no id of that host's. With Valystrum v0.50.0 and later
the scan and the upload are filed under the repository's Azure DevOps record, never another host's record of the
same name; Valystrum keeps such records only for a name of two parts or more (`<project>/<repository>`), not for the
repository's name alone. The id only confirms a record that already holds it under that name and never renames one.
An earlier Valystrum ignores both fields.

The diff carries every changed file's text, whatever a `.gitattributes` or the runner's diff settings say, and a
deleted file as its header alone. A binary file (a NUL byte in the first 8000 bytes of its committed content, git's
own test) goes after the text files as its printable text (split at NUL bytes and line ends, pieces of three or more
characters kept with their tabs, UTF-16 read without its NUL bytes), up to 64 KB a file and 512 KB and 200 files in all (a file over 8 MB is counted, not read, and a scan that cannot read one fails), headers counted, within the 2 MB the request carries, so a key in it is still found (reported at line 0); a file
cut or left out there is counted in the summary, and the step fails like any scan that did not finish, unless
`failOnError: false`. To scan such a change without that opt-out, leave the large binary files out with an exclude pathspec in
`paths` (`:(exclude)*.pdf`, or `. :(exclude)models/`): what it leaves out is not read for secrets either. The lockfiles (`package-lock.json`, `yarn.lock`,
`pnpm-lock.yaml`, `poetry.lock`, `Gemfile.lock`, `go.sum`, `Cargo.lock`), which Valystrum never reads for secrets, are
left out by their exact name at the end of a path. A key moved into a lockfile, or past a binary file's cut, is not
read in its new place, and its old finding closes as a secret whose rotation Valystrum asks for. A request refused
with HTTP 413 is not scanned at all, the summary says so, and the step fails: a large text file added beside a key
brings that about, so only `failOnError: false` lets it pass, and with it such a change.

On an Azure Repos pull request with `prComment` on (the default), the scan also sends the job's access token
(`System.AccessToken`), your organisation's collection URL (`System.CollectionUri`), the project's name and the
repository's id. Valystrum uses them only to post or update that pull request's comment, calling your organisation's
Azure DevOps REST API from its own servers, and never stores the token. The token carries what the build service may
do, so set `prComment: false` if it must not leave the agent; the template maps it into the step
either way, but sends it only for that comment. On a push, before the scan, the step sends a small signed request
naming the repository and the branch, and Valystrum answers with the commit of that branch's last scan; with
`VALYSTRUM_DELETED_BRANCH` set, it sends one naming that branch instead of a scan.

The SBOM upload sends the CycloneDX document the generator wrote (with several generators, one merged list of their
components), of which Valystrum reads each component's (nested ones included) name, version, purl and licence; with it
go the source label, the asset name and `complete`, and with a complete SBOM the run's build id (`sequence`), the
commit's time (`committedAt`), the branch (`branch`) and the default branch (`defaultBranch`). Each request is signed with HMAC-SHA256 over `"<unix seconds>.<body>"` under your CI
secret, in the header `X-CS-Signature: t=<seconds>,v1=<hex>`; Valystrum accepts a signature once and within five
minutes, so every retry is signed afresh. The step retries on no answer, 408, 429 and 5xx (three attempts for the scan
and for each request beside it, four for the SBOM).

Never sent: the CI secret itself, any other pipeline variable (apart from the job's access token and the three values
the pull request comment needs, with `prComment` on an Azure Repos pull request), files the change did not touch, the
repository's history, or anything else on the agent. Valystrum does not keep the diff or the files, with one
exception: when it could not finish closing what a scan no longer finds, it keeps the files that scan sent and the
paths of its diff, encrypted for your organisation, on the scan's record, and the repository's next completed scan
runs the close again and, once it succeeds, empties it. A repository that is never scanned again keeps them.
Otherwise it scans them and keeps the scan record, the findings (a secret only as its masked preview, with a one-way
hash of it in the secrets inventory to recognise it again) and the SBOM's components, for as long as your
organisation exists in Valystrum (a component until a complete upload no longer lists it, or you retire its source).

## Troubleshooting

| Symptom | Cause |
|---|---|
| `VALYSTRUM_SECRET is empty` (the step fails whatever `failOnError` says) | The variable `CS_WEBHOOK_SECRET` is not defined for this run, its name differs (a Key Vault secret has dashes in its name: pass its macro in `secret`), its variable group is not linked to the pipeline, or the run is a pull request from a fork, which gets no secrets unless the pipeline's settings allow it (read step 2 of the setup before you allow it) |
| `This is not a git checkout: run the scan in the repository's working copy.` (the step fails whatever `failOnError` says) | The job has no `checkout: self`, or it checks out more than one repository, which puts each in a folder of its own under `$(Build.SourcesDirectory)`: scan in a job that checks out only your repository |
| `No changes to scan.` | The diff is empty: nothing changed under `paths`, or the commit is the repository's first |
| `the history needed to find the changed files is missing: use a full checkout` | The checkout is shallow (`fetchDepth: 1` is Azure Pipelines' default) and the step could not deepen it to reach the base or the commit before, so nothing was checked and the step fails, unless `failOnError: false`. Set `fetchDepth: 0` on `- checkout: self` |
| `Base '...' is not in this clone; falling back to the previous commit` | Check out with `fetchDepth: 0` |
| HTTP 401 `Invalid signature: sign with this repository's CI key` (the scan and the SBOM upload alike) | One answer for each of these, so it tells nobody which organisations exist or which repositories have a key. A wrong or rotated secret in `CS_WEBHOOK_SECRET`. The organisation slug in `url` is wrong. Or there is no active key for this repository (there is no organisation-wide key to fall back on): step 1 was not run for it, or the key names it differently from `Build.Repository.Name` (the Valystrum step does not print it; the checkout step's log names the repository. Set `repo`, and `source` for the SBOM). A renamed repository: `PATCH /api/v1/<org>/pipeline/config/<keyId>` with `{"repo": "<new name>"}` (the key's id is in `GET /api/v1/<org>/pipeline/config`), and see below the table |
| `Valystrum scan failed (HTTP 000)` or `Valystrum ingest failed (HTTP 000)` | No answer: the agent cannot reach `app.valystrum.io` over HTTPS (a firewall, a proxy, DNS), or a scan took longer than 120 seconds on each of its three attempts. The scan fails on it, unless `failOnError: false`; the SBOM step fails after its four attempts. On a push, the step first asks Valystrum for the branch's last scanned commit (three attempts of up to 30 seconds); without an answer it compares with the commit before, so only the push's last commit is read, and goes on to the scan |
| HTTP 401 `Signature timestamp outside the five-minute window` | The agent's clock is off by more than five minutes |
| HTTP 401 `Signature already used` | The same signed request reached Valystrum twice. The step signs each attempt afresh, so look for a proxy between the agent and Valystrum that replays requests |
| HTTP 403 `FeatureLocked` | The organisation is below the Gold plan |
| HTTP 403 `Organization is suspended` | The organisation is suspended in Valystrum, so scans and SBOM uploads are refused: ask its administrator |
| SBOM: HTTP 400 `No valid components found in SBOM payload` | No component in the SBOM, nested ones included, carries both a name and a version |
| SBOM: `Ingested 0 components` after `A complete upload from a later run of this source has already replaced its set` | A newer run's complete upload came first, so this older run's was ignored: nothing to do. If every upload is ignored after a move to another Azure DevOps organisation or CI system whose build ids run lower, rotate the key (step 1) |
| HTTP 409 `QuotaExceeded` when issuing a key | The plan's repositories are all taken: revoke a key you no longer use, or add repositories |
| HTTP 409 `<name> already has a CI key` when moving a key | The new name has a key of its own, live or revoked (each name has one): use that key, re-issuing it in step 1 if it was revoked, and put its secret in `CS_WEBHOOK_SECRET`. Nothing then moves: resolve the old name's findings in **Findings** |
| HTTP 413 | The scan's request is over 2 MB even without file contents (narrow it with `paths`), or the SBOM is over 8 MB. A scan refused so checked nothing, and the step fails, unless `failOnError: false` |
| HTTP 429 | More than 60 scan requests a minute for the organisation, counted only once a request's signature checks out (a push build sends two: its lookup of the branch's last scanned commit, then the scan; a branch deletion notice counts too), or 30 SBOM uploads; or more than 300 scan requests, or 150 SBOM requests, a minute from one address, signed or not (agents behind one NAT share an address) |
| Every run fails with ``could not complete the scan (`scan_error`)`` | The platform's scanner failed after it accepted the request: nothing was checked, and the step fails, unless `failOnError: false`. ``(`unreadable answer`)`` or ``(`errors in the answer`)`` is an answer that was not Valystrum's verdict, a proxy's page for one |
| Code analysis reported as `not_configured`, `timeout`, `error` or any status but `ok`, files sent | Only the checks named ran, and the step fails, unless `failOnError: false` |
| `jq is not installed, and jq 1.8.2 could not be fetched` | A self-hosted agent without jq that cannot reach github.com, or whose processor is neither x64 nor arm64: install jq. Both steps fail on it (the scan passes only with `failOnError: false`) |
| jq: `cannot execute binary file` on a self-hosted macOS agent | The step fetched the Linux build of jq: install jq on the agent |
| `No supported manifest found` or `0 components` | No manifest in `path` (a NuGet or Gradle project has none the step reads), or the dependencies were not installed before the step |
| The first run waits: `This pipeline needs permission to access a resource` | The pipeline's first use of the GitHub service connection or the imported repository: an administrator opens the run and chooses **Permit** |
| The template is not found | The `resources` block names another repository, tag or service connection than the one you published or imported |
| No comment on an Azure Repos pull request | `prComment` is `false`; the build is not a pull request build (a push build never comments, and a GitHub repository gets none); the build service lacks **Contribute to pull requests** on the repository (Setup, after step 5); or Valystrum cannot reach your collection URL over public HTTPS (an Azure DevOps Server inside your network). Valystrum posts the comment beside its answer to the scan, without waiting for it, so a comment it could not post is not reported on the run: the findings are on the run and in Valystrum all the same |

After a rename, either keep the old name: leave the key as it is and set the scan's `repo` and the SBOM's `source` to
the name the key names. Or move the key to the new name (the `PATCH` above): the old name's findings move to the new
one, a finding marked accepted risk or false positive included, with its verdict (noted `Moved: the repository <old>
is now <new>`), and its scans and its **Secrets** rows with them, so the new name's scans refresh and close them; a
finding the new name already has stays where it is. If the new name has ever had a key of its own, revoked or not,
the move is refused with HTTP 409. With a key issued for the new name instead, nothing moves:
resolve the old name's findings in **Findings**. The components uploaded under the old `source` stay until you retire that source (see
[The SBOM upload](#the-sbom-upload)).

## Updating

Releases follow semantic versioning. Move your `ref` to a new tag when you choose to; the rules the scan applies live
in Valystrum and change with the platform, not with this repository. The script inside each template is written from
one canonical copy in the Valystrum repository, which also serves the GitLab, AWS CodeBuild and Google Cloud Build
integrations, so the four run the same script and a fix is made once for all of them.

### Upgrading from v1.0.0

This README describes v2.0.0, for Valystrum v0.22.0 and later
([CHANGELOG.md](CHANGELOG.md)). A pipeline still pinned to v1.0.0 keeps working, with these differences:

- Its `failOnError` is off by default: a scan that could not run or finish passes with a warning. Set it to `true`.
- It has no `prComment` parameter: a pipeline that passes one does not start, and no comment is posted.
- A push is compared with the commit before it only, so a push of several commits is read for its last commit's
  change.
- A fork's pull request is sent under its branch's own name, so a fork's `main` counts as your default branch.
- A file counts as renamed only when at least half of it is kept, and with `paths` set only when both its paths are
  inside them, so a file moved and largely rewritten, or moved into or out of `paths`, reads as a deletion and a new
  file. A path with a non-ASCII character or a double quote is not read as it is.
- It does not read `VALYSTRUM_DELETED_BRANCH`, so it cannot tell Valystrum a branch is gone.
- The SBOM's Go modules carry no licence, and a complete upload carries no build id or commit time, so an older run
  that finishes last puts its older set back.
- With Valystrum v0.27.0 and later, its scans close no Terraform finding (it sends no list of a changed Terraform
  file's directory, so no Terraform file counts as read), and its complete SBOM upload names no branch, so it adds its
  components and removes none. The same holds for any template from before this release: update to close them.

## Support

Questions, and what your runs show: [support@valystrum.com](mailto:support@valystrum.com), or **Contact support** in
Valystrum's Help menu. Report a security problem in these templates to
[security@valystrum.com](mailto:security@valystrum.com).
