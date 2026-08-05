# my-repo
Test repo to try out various template techniques


I did. And the code is **much smaller and much dumber** than the name "agent-reviewer" implies.

The entire thing revolves around **`docker/agent-reviewer/entrypoint.sh`**.

Here's what it actually does.

---

## It is NOT an autonomous multi-agent system

There are no worker agents.

No planner.

No orchestrator.

No long-running memory.

No MCP servers.

No tools.

No git operations.

No filesystem exploration.

No shell execution.

No GitHub API.

The script literally says:

```text
This script never calls the GitHub API.
No gh CLI in the image.
```

and later enforces that boundary.

---

## Inputs

The workflow before this container creates exactly two files:

```
/work/diff.patch
/work/pr-meta.json
```

The reviewer consumes only those.

No checkout.

No repository crawl.

No git log.

No search.

No code indexing.

Just:

```
PR diff
+
metadata
```

---

## Then it builds ONE prompt

It loads

```
rubric
+
overlay(s)
+
metadata
+
diff
```

into one prompt file.

Then...

it invokes Claude exactly once.

```
claude --print \
    --output-format json
```

There is only one Claude invocation.

Not five.

Not ten.

One.

---

## And then look at this

It intentionally strips Claude of almost every capability.

It blocks:

```
Bash
Edit
Write
Read
Glob
Grep
Task
WebSearch
WebFetch
Notebook
Skills
Todo
SlashCommand
```

It also creates an empty MCP config:

```json
{
  "mcpServers": {}
}
```

and launches Claude with

```
--strict-mcp-config
```

meaning

> there are literally zero MCP servers available.

---

## This means

Claude cannot

* inspect the repository
* open another file
* grep
* search
* run git
* execute bash
* call GitHub
* browse
* use skills

It only sees whatever the prompt already contains.

---

## Output

Claude returns JSON.

The script validates it with jq.

If Claude produces malformed JSON...

it DOES NOT fail.

Instead:

```
emit_malformed(...)
exit 0
```

Then it emits

```
findings.json
```

with

```
parser_status=malformed
```

---

## Then?

Nothing.

This container ends.

It never posts comments.

It never writes reviews.

It never uploads anything.

It writes

```
findings.json
```

and exits.

---

## So where is the review posted?

Not here.

There must be a second stage.

Probably something like

```
prepare
        ↓
agent-reviewer
        ↓
publisher
```

This image is only the middle box.

---

## So why is it called "agent-reviewer"?

Honestly...

because it's just a Claude wrapper.

It isn't an agent framework.

It is

```
diff
    ↓
prompt template
    ↓
Claude
    ↓
JSON
```

wrapped in Docker.

---

## The interesting part

The interesting code isn't this container.

The interesting code is the workflow around it.

Specifically

```
agent-architecture-review.yml
```

because THAT workflow

* prepares the diff
* decides what to review
* launches this image
* consumes findings.json
* publishes the review
* decides failure policy

That workflow is where the actual orchestration lives.

From the entrypoint code alone, the "agent-reviewer" image is essentially a stateless JSON transformer around a single Claude invocation with an aggressively restricted tool surface. That's a very different picture from the name alone.



Response I received ^^^

{"code":"from pathlib import Path\n\nout = Path('/mnt/data/sonarmd-workflows-audit-notebook.md')\ncontent = r'''# SonarMD Workflows — Architecture, Operations, and Security Audit Notebook\n\n**Repository:** `sonarmd/workflows`  \n**Reviewed snapshot:** `41534cc29543ce8455d1ad10b70f88fc6c357d20`  \n**Review date:** 2026-08-04  \n**Method:** Repository tree inventory, workflow/action manifests, implementation snippets, repository documentation, Terraform, shell helpers, and supplied workflow-run logs.\n\n## Evidence labels\n\n- **FACT** — directly supported by repository content or supplied runtime logs.\n- **INFERENCE** — follows from multiple observed facts.\n- **UNRESOLVED** — implementation detail could not be completely established from the connector response available in this run.\n\n# 1. Executive assessment\n\n`sonarmd/workflows` is not merely a collection of reusable CI templates. It is a centralized software-delivery control plane spanning:\n\n- CI execution and evidence generation\n- version calculation and Git tag creation\n- GitHub Release creation and publication\n- GHCR artifact/image publication and retrieval\n- agent-based pull-request analysis and repository-wide enforcement\n- deployment signaling through Slack\n- GitHub Deployment objects and Jira integration\n- AWS OIDC, IAM, S3, SSM and ECS provisioning\n- Cloudflare Workers/KV signing-key infrastructure\n- 1Password secret loading and configuration rendering\n- per-repository workflow and infrastructure overlays\n\nThe repository intentionally centralizes authority. Operationally, a change to this repository can alter CI, release, tagging, deployment, package publication, security scanning, and agent-review behavior across consuming repositories that reference `@main` or are covered by organization-level required workflows.\n\n## Highest-impact findings\n\n### FINDING WF-001 — Central workflows inherit caller permissions\n\n**FACT:** `cicd-orchestrator.yml`, `ci-core.yml`, and `cd-core.yml` document the caller as the source of `GITHUB_TOKEN` permissions.  \n**Operational reality:** the same reusable workflow can run with materially different authority depending on each caller. Security review of this repository alone cannot establish effective runtime permissions; every caller must also be inventoried.  \n**Impact:** permission drift and unexpected write authority across repositories.\n\n### FINDING WF-002 — Scheduled privileged image-build path\n\n**FACT:** `build-agent-reviewer-image.yml` runs weekly, manually, and on relevant pushes. It configures QEMU, Buildx, GHCR authentication, provenance, SBOM and attestations. The supplied runtime log shows `tonistiigi/binfmt:latest` executed with `docker run --privileged ... --install all`, although the build target was only `linux/amd64`.  \n**Operational reality:** a scheduled workflow executes mutable external code with the highest privilege available inside the GitHub-hosted runner VM before publishing an organization container image.  \n**Impact:** supply-chain compromise could tamper with workspace, build output, tokens available to the job, SBOM, provenance, or published image.\n\n### FINDING WF-003 — Agent review uses `pull_request_target`\n\n**FACT:** `agent-architecture-review-default.yml` triggers on `pull_request_target` and has `pull-requests: write`, `issues: write`, `checks: write`, `packages: read`, and access to organization/repository secrets passed into the reusable workflow.  \n**Operational reality:** the design attempts to isolate the LLM in a container without GitHub write access and place publication in a separate stage. Nevertheless, the trigger and secret-bearing execution context are security-critical because untrusted PR metadata/diffs are processed in a privileged base-repository context.  \n**Impact:** any checkout, path handling, command construction, container mount, or publisher validation defect can cross the intended boundary.\n\n### FINDING WF-004 — Raw caller-supplied shell is a first-class platform capability\n\n**FACT:** `actions/run-shell-block/action.yml` explicitly executes raw shell supplied by the consuming repository.  \n**Operational reality:** the platform deliberately delegates arbitrary command execution to callers. The central workflow is therefore not a restrictive execution policy; it is an orchestration and observation layer around caller-controlled code.  \n**Impact:** inherited secrets, tokens, cloud credentials and write permissions are reachable by caller code unless isolated per job.\n\n### FINDING WF-005 — Automated Git-tag and Release mutation exists\n\n**FACT:** `actions/create-tag`, `actions/create-release`, `actions/upload-release-asset`, `actions/next-version`, `actions/resolve-build-tag`, `actions/tagging-and-classification`, `auto-safety-tag.yml`, and per-repository `auto-tag.yml` workflows implement automated version and release state mutation.  \n**Operational reality:** this repository contains multiple independent mechanisms that derive versions, scan tags, create tags, create draft releases, upload assets and publish releases.  \n**Impact:** unexpected tag/release states can originate from normal platform paths; audit events must be correlated to workflow run IDs, tokens and exact action implementations.\n\n### FINDING WF-006 — GHCR is both package registry and durable artifact store\n\n**FACT:** artifact-store probe/pull/push actions use ORAS and GHCR tags keyed by source SHA. The agent-reviewer build publishes standard OCI images, SBOMs and provenance.  \n**Operational reality:** GHCR package-version events include executable images, attestations, SBOMs and opaque release artifacts. A package event alone does not identify which class of object changed.  \n**Impact:** audit investigations need manifest media types, annotations, source repository, workflow run and digest relationships.\n\n### FINDING WF-007 — Security controls can fail open\n\n**FACT:** `sbom-generator` documents SBOM generation failure as warning/non-blocking. `product-documentation` is non-blocking by default. `toggle-artifact-verify.yml` is a kill switch that changes Cloudflare KV and disables artifact verification on subsequent deployments.  \n**Operational reality:** several security/compliance functions are availability-biased and can be bypassed or disabled without code changes to consuming repositories.  \n**Impact:** documented security posture may differ from effective posture at a given time.\n\n### FINDING WF-008 — Mutable dependency use is widespread\n\n**FACT:** observed references include action major tags (`@v3`, `@v4`, `@v6`), `tonistiigi/binfmt:latest`, `CLAUDE_CODE_VERSION=latest`, `docker/buildkit-syft-scanner:stable-1`, and workflows/actions consumed from `sonarmd/workflows@main`.  \n**Operational reality:** rebuilds can produce different outputs without changes to the repository commit.  \n**Impact:** reduced reproducibility and a broad upstream compromise surface.\n\n# 2. Repository architecture\n\n## 2.1 Control planes\n\n### CI and evidence plane\n\n`check.yml`, `ci-core.yml`, `tests.yml`, `actions/open-ci`, `actions/run-shell-block`, `actions/close-ci`, `actions/ci-sign`, `actions/security-scan`, `actions/quality-scan`, `actions/sbom-generator`, `actions/checksum-generator`.\n\nOperationally this plane runs repository-defined code, generates test/build/security evidence and emits status/diagnostic data. It does not sandbox caller commands from credentials granted to the job.\n\n### Release and artifact plane\n\n`pack.yml`, `bundle-release`, `sign-release`, `create-tag`, `create-release`, `upload-release-asset`, artifact-store probe/pull/push, `next-version`, `resolve-build-tag`, `validate-release-contract`, `release-note-maintainer`.\n\nOperationally this plane can create Git refs, GitHub Releases, Actions artifacts and GHCR OCI artifacts. Release identity is derived from both Git tags and caller inputs.\n\n### Deployment plane\n\n`cd-core.yml`, `cicd-orchestrator.yml`, `open-deployment`, `signal-deployment`, `slack-deploy-message`, `health-check`, `start-monitoring`, helper scripts, SSM document, Terraform and per-repo deploy workflows.\n\nOperationally Slack is both a human notification surface and, in at least one action, a machine deployment-trigger transport. GitHub Deployments feed Jira through the GitHub-for-Jira integration.\n\n### Agent-review plane\n\n`agent-architecture-review-default.yml`, `agent-architecture-review.yml`, four agent composite actions, analyzer scripts, Docker image, schema, rubrics/references and per-repo configuration.\n\nOperationally a required organization workflow can run across repositories without a checked-in caller. It reads PR changes, invokes Claude Code inside a prebuilt container, schema-validates findings and writes comments/checks/labels.\n\n### Cloud and signing plane\n\nTerraform, Cloudflare signing worker deployment, signing-key rotation, artifact-verification toggle, S3 artifact storage and SSM deployment.\n\nOperationally this plane can alter long-lived cloud state and trust roots using workflow secrets or OIDC.\n\n# 3. Workflow catalog — documented intent vs operational reality\n\n| File | Documented intent | Operational reality |\n|---|---|---|\n| `.github/workflows/agent-architecture-review-default.yml` | Org-level required architecture review with zero per-repo setup | `pull_request_target` workflow with write access to PRs/issues/checks, package read, and secret forwarding into reusable review logic. Runs centrally across selected repositories. |\n| `.github/workflows/agent-architecture-review.yml` | Two-stage architecture reviewer with a hard boundary between LLM and publisher | Prepares PR diff/metadata, runs structural analyzers and a Claude-powered container, then separately validates and publishes findings. Boundary quality depends on mounts, generated files, shell safety and publisher validation. |\n| `.github/workflows/auto-safety-tag.yml` | Create immutable safety checkpoint tags | Mutates `refs/tags/*` automatically. “Immutable” is a convention unless enforced by tag rulesets; the workflow itself requires tag-write authority. |\n| `.github/workflows/build-agent-reviewer-image.yml` | Build/push public reviewer image on source changes, weekly refresh and manual dispatch | Scheduled mutable rebuild; privileged QEMU helper; GHCR package writes; BuildKit SBOM/provenance plus separate GitHub attestation; publishes `latest`, SHA and weekly tags. |\n| `.github/workflows/cd-core.yml` | Reusable CD implementation invoked by orchestrator | Resolves/builds/downloads artifacts, creates deployment records, signals external deployment machinery, monitors outcomes and publishes release/deployment state. Effective authority inherited from caller. |\n| `.github/workflows/check.yml` | Dynamic reusable check runner with low UI noise | Executes caller-provided verification commands and build commands. Arbitrary shell behavior is part of the contract. |\n| `.github/workflows/ci-core.yml` | Reusable CI workflow | Orchestrates setup, repository commands, tests/build, scans, bundle/evidence generation and artifact publication. Effective permissions and secrets come from caller. |\n| `.github/workflows/cicd-orchestrator.yml` | Single CI/CD entry point | Chooses CI/CD stages based on event/ref and passes caller authority through nested reusable workflows. Central change fan-out is organization-wide. |\n| `.github/workflows/deploy-signing-worker.yml` | Deploy Cloudflare Worker serving signing keys | Mutates Cloudflare Worker/KV infrastructure using privileged API credentials. Changes a release trust dependency. |\n| `.github/workflows/pack.yml` | Build a release bundle when no pre-existing artifact exists | Runs packaging/signing and uploads an Actions artifact; can duplicate CI build activity during deployment fallback. |\n| `.github/workflows/rotate-signing-key.yml` | Rotate ED25519 GPG signing key and chain it in Cloudflare KV | Generates a new trust root, updates remote KV and GitHub secret material. This is a high-impact key-management operation controlled by workflow dispatch and credentials. |\n| `.github/workflows/tests.yml` | Self-test the workflow platform | Tests/lints meta-tooling, but cannot validate every consuming repository’s inherited permissions, secrets or runtime environment. |\n| `.github/workflows/toggle-artifact-verify.yml` | Emergency kill switch for artifact verification | Mutates Cloudflare KV so subsequent deployments can skip verification without a source change in the deployed application. |\n\n# 4. Composite-action catalog\n\n## 4.1 Agent review\n\n| Component | Intent | Operational reality |\n|---|---|---|\n| `agent-arch-review-config` | Merge per-repo config over workflow inputs/defaults | Repository-controlled config can alter centrally invoked review behavior. Input precedence intentionally delegates policy tuning to the reviewed repo. |\n| `agent-arch-review-analyze` | Precompute structural analysis | Executes heuristic shell analyzers against the PR diff and base checkout; output is advisory grounding, not a formal semantic proof. |\n| `agent-arch-review-agent` | Run Stage 1 reviewer container and produce schema-shaped findings | Executes Claude Code inside `ghcr.io/sonarmd/agent-reviewer`; image contains floating CLI unless pinned build is selected. Reads mounted PR artifacts. |\n| `agent-arch-review-publish` | Validate findings and publish comments/checks/labels | Re-fetches diff and validates right-side line mappings before GitHub writes. This is the write-capable security boundary. |\n\n## 4.2 CI, execution and monitoring\n\n| Component | Intent | Operational reality |\n|---|---|---|\n| `open-ci` | Initialize CI, run circuit breaker, record start | Can suppress CI after repeated failures. This saves compute but can also hide continued failure until manually reset/new conditions arise. |\n| `ci-breaker` | Skip after last three branch workflow failures | Uses GitHub run history as control input; requires API access and makes availability depend on historical state. |\n| `run-shell-block` | Execute raw shell from consuming repo | Direct arbitrary-code execution under current job credentials and network access. Diagnostic wrapping does not constrain capability. |\n| `close-ci` | Always emit terminal summary and diagnostics | Post-processes failure state; cannot guarantee prior steps produced complete evidence. |\n| `timeout-handler` | Record timeout policy | Does not itself enforce timeout; enforcement remains workflow `timeout-minutes`. Documentation can be present while enforcement is absent/mismatched. |\n| `start-monitoring` | Correlation ID, lifecycle metadata, optional Slack | Creates observability state and external notifications; reliability depends on webhook/API availability. |\n| `health-check` | HTTP health polling with backoff | Treats HTTP endpoint response as deployment health; correctness depends on endpoint quality and authentication. |\n| `fallback-build` | Rebuild when CI artifact unavailable | Deployment path may compile/package code independently of CI, increasing divergence risk unless inputs/toolchains are pinned. |\n| `setup-node` | Resolve/install Node and cache dependencies | Dependency install executes package lifecycle scripts unless caller/package manager disables them. |\n| `detect-changed-apps` | Git-diff monorepo app detection | Correctness depends on fetch depth/base ref; shallow checkout or rewritten refs can misclassify changes. |\n\n## 4.3 Security, quality and evidence\n\n| Component | Intent | Operational reality |\n|---|---|---|\n| `security-scan` | Semgrep, Gitleaks and Trivy | Attempts configs from `@sonarmd/star-config`, falls back to defaults. Effective controls vary with installed package contents and scanner availability. |\n| `quality-scan` | jscpd and knip | Same configuration fallback model; quality thresholds can differ across runs/repos. |\n| `ci-sign` | Verify test evidence, generate SBOM/checksums and sign CI evidence | Central integrity gate; depends on report discovery/parsing and signing/attestation services. Claims of “no empty tests” are only as strong as parser coverage. |\n| `sbom-generator` | Generate CycloneDX SBOM | Explicitly non-blocking on failure, so successful pipeline does not prove SBOM existence unless a later gate verifies it. |\n| `checksum-generator` | SHA-512 file checksums and aggregate digest | Detects content changes after generation but does not establish trusted origin by itself. |\n| `sign-release` | Inject checksums/signature into release tarball | Rewrites the archive during signing; consumers must verify the final outer artifact and trusted key chain. |\n| `validate-release-contract` | Validate `deploy.json` and build layout | Schema/structure control, not semantic safety of deployment commands or artifacts. |\n\n## 4.4 Version, tag and release mutation\n\n| Component | Intent | Operational reality |\n|---|---|---|\n| `next-version` | Compute semantic version from input or tag scan | Repository tag history is a direct control input. Deleted/moved/malformed tags change future version calculation. |\n| `resolve-build-tag` | Derive environment/version/build tag | Converts branch/ref state and existing tags into deploy identity. Unexpected ref state propagates into deployment tags. |\n| `tagging-and-classification` | Determine bump and classify changes | Conventional-commit/path heuristics can misclassify complex changes and automate downstream release decisions. |\n| `create-tag` | Idempotently tag current commit | Git-ref mutation. “No-op if exists” prevents overwrite but does not protect against prior deletion or an existing wrong target. |\n| `create-release` | Create draft GitHub Release | GitHub Release mutation; automatic notes can reflect current ancestry rather than historical intent. |\n| `upload-release-asset` | Upload asset and publish release | Converts draft to published state and mutates release assets. |\n| `release-note-maintainer` | Structured notes with stable hashes | Reads Git history/tag ranges; rewritten or displaced history changes generated notes. |\n\n## 4.5 Artifact store\n\n| Component | Intent | Operational reality |\n|---|---|---|\n| `artifact-store-probe` | Check GHCR/ORAS object by source SHA | Treats registry tag presence as cache existence; mutable tags or authorization failures can alter decision. |\n| `artifact-store-pull` | Pull release artifact from GHCR | Imports externally stored OCI content into deployment workspace; digest/signature verification is essential. |\n| `artifact-store-push` | Push release artifacts to GHCR keyed by SHA | Package-registry mutation. Documentation acknowledges same-tag manifest overwrite behavior; annotations may differ. |\n| `download-ci-artifact` | Find release output in current/previous run | Cross-run artifact lookup creates dependence on Actions retention, permissions and run selection logic. |\n| `bundle-release` | Package, SBOM, checksum, sign and upload | Large integrity pipeline that transforms many files and invokes multiple tools; one central defect affects all consumers. |\n\n## 4.6 Deployment, notifications and external systems\n\n| Component | Intent | Operational reality |\n|---|---|---|\n| `open-deployment` | Create GitHub Deployment and `in_progress` status | GitHub Deployment mutation with Jira side effect through installed app. Requires deployments write. |\n| `signal-deployment` | Trigger deployment through Slack and notify humans | Slack message is a command transport, not only notification. Webhook/channel compromise can affect deployment control flow. |\n| `slack-deploy-message` | Combined machine trigger and human status | Deliberately couples parser-compatible plaintext command with Block Kit UI. Human-visible message edits must preserve machine command semantics. |\n| `slack-post` | Low-level webhook POST | Sends caller-built arbitrary JSON to supplied webhook and fails loudly on transport errors. |\n| `notify-slack`, `ping-slack`, `slack-notify` | Higher-level notifications | Multiple overlapping wrappers increase inconsistent formatting/failure semantics and secret distribution. |\n| `slack-status-tick.sh` | Update deployment status message | Uses Slack API token to mutate an existing message; polling/status automation can continue outside original workflow context. |\n| `gh-deployment-status.sh` | Finalize GitHub Deployment | External runner can mutate GitHub deployment state using a token. Audit identity may be token owner/app, not the human operator. |\n| `confluence-deploy-log-finalize.sh` | Update one deployment log row | Mutates Confluence state; “append-only” is an implementation claim that must be enforced by row lookup/update logic and credentials. |\n| `product-documentation` | Release-adjacent documentation | Non-blocking by default; production release can complete while documentation update fails. |\n| `load-secrets` | Load 1Password secrets | Converts a service-account token into multiple environment secrets available to subsequent steps. Any later arbitrary shell can read them. |\n| `generate-config-json` | Render config from environment | Materializes secrets/config into a file; cleanup, artifact inclusion and log redaction determine exposure. |\n| `checkout-agora` | Import governance state from `sonarmd/agora` | A second repository becomes a runtime trust dependency; mutable ref selection affects law/keys/scripts used in release logic. |\n\n# 5. Shell and runtime implementation inventory\n\n| File | Intent | Operational reality |\n|---|---|---|\n| `scripts/aws-infra-snapshot.sh` | Read-only infrastructure metadata snapshot | Uses AWS APIs broadly enough to map infrastructure. Even without data-plane reads, topology/account metadata is sensitive and role scope must match the documented restriction. |\n| `scripts/bootstrap-agent-review.sh` | Open draft PRs adding review workflow to named repos | Organization-wide code mutation/PR creation utility; can rapidly deploy central workflow adoption across repositories. |\n| `docker/agent-reviewer/entrypoint.sh` | Read prepared diff/metadata and invoke agent review | Runs inside published reviewer image, processes untrusted PR-derived content and emits findings. CLI/version and prompt/reference files are part of execution trust base. |\n| `actions/helpers/slack-status-tick.sh` | Update Slack deployment status | External message mutation using Slack API credentials. |\n| `actions/helpers/gh-deployment-status.sh` | Post deployment status | External GitHub API mutation from deployment runner. |\n| `actions/helpers/confluence-deploy-log-finalize.sh` | Finalize Confluence log row | External Confluence mutation using row identity and credentials. |\n| `agent-arch-review-analyze/scripts/run-all.sh` | Run all analyzers | Aggregates heuristic outputs into LLM grounding; analyzer failure handling determines blind spots. |\n| `byte-scan.sh` | Detect suspicious bytes/formatting | Heuristic scanner; false positives/negatives expected. |\n| `pattern-fit.sh` | Find structurally similar files | Similarity heuristic, not proof of architectural fit. |\n| `file-metrics.sh` | Count structural metrics | Language-agnostic approximations can misread syntax. |\n| `layer-classify.sh` | Infer Clean Architecture layer | Path/name heuristic; repository conventions outside its model will be misclassified. |\n| `dependency-delta.sh` | Detect dependency additions | Diff-based, manifest-format-specific advisory. |\n| `dependency-direction.sh` | Flag inward-dependency violations | Relies on inferred layers/import parsing; advisory rather than compiler-enforced architecture. |\n| `test-coverage.sh` | Flag source changes without test changes | Measures co-change, not executed coverage or behavioral adequacy. |\n| `per-repo/triggr_api/docker-entrypoint.sh` | Generate runtime config then launch application | Materializes config from environment at container start. Failure or malicious generator affects all application startup. |\n\n# 6. Docker subsystem\n\n## `docker/agent-reviewer/Dockerfile`\n\n**Documented intent:** pre-baked architecture-review runtime.  \n**Operational reality:** based on `node:22-bookworm-slim`; installs OS packages and `@anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}`, copies rubrics/schemas/references and installs an entrypoint. The observed build used `latest`, making image output time-dependent.\n\n## Image build chain\n\n1. GitHub-hosted Ubuntu runner.\n2. QEMU setup executes `tonistiigi/binfmt:latest` privileged and installs all handlers.\n3. Buildx launches a BuildKit container with insecure/network-host entitlements allowed.\n4. Dockerfile frontend, Node base image and Syft scanner are pulled.\n5. Claude Code is installed from npm using a mutable version by default.\n6. Image, config, SBOM/provenance attestations and manifest list are pushed to GHCR.\n7. GitHub build provenance is attested and pushed separately.\n\n**Operational conclusion:** the audit-log cluster of multiple `packages.package_version_published` events per run is expected for this chain. The unexplained part is authorization/provenance of the scheduled workflow itself, not the multiplicity of OCI object events.\n\n# 7. Per-repository overlays\n\n## `_template`\n\n- `agent-review.yml`: per-repo overrides can supersede workflow inputs/defaults.\n- fallback `agent-architecture-review.yml`: opt-in caller for repos outside the org required-workflow scope.\n\n## `frontend`\n\n- `ci.yml`: runs on all branch pushes and PRs; performs repository-specific Node/React checks.\n- `auto-tag.yml`: merges to release/master automatically create staging/production deployment tags.\n- `deploy.yml`: one tag-driven deployment builds/deploys all frontend apps.\n- `break-glass.yml`: manual deployment bypass path.\n\n## `frontend-patient-app`\n\n- CI, auto-tag and tag-driven deployment mirror frontend patterns.\n- Deployment invokes EAS build/profile behavior for mobile releases.\n- Break-glass workflow is a manual EAS build path.\n\n## `triggr_api`\n\n- CI, auto-tag, deploy and break-glass workflows.\n- Docker entrypoint and configuration generator.\n- Ansible ECS provisioning creates ECR, ECS, IAM, networking/load-balancing resources.\n- Environment group vars for dev/stg/prd.\n- Secret migration utility moves Ansible Vault content to 1Password.\n\n## `triggr_misc`\n\n- CI overlay; directory naming and existing automation indicate legacy/miscellaneous operational ownership.\n\n**Cross-cutting reality:** this repository stores deployment-ready workflow and infrastructure material for application repositories. It is therefore both a platform codebase and a staging area for copying operational code into other repos.\n\n# 8. Terraform and AWS\n\n| File | Intent | Operational reality |\n|---|---|---|\n| `terraform/main.tf` | Provider/version baseline | Establishes AWS Terraform execution; state/backend details are not evident from the available snippet and must be verified separately. |\n| `terraform/oidc.tf` | GitHub Actions OIDC provider | Creates account-level trust for GitHub tokens; thumbprint/provider configuration is a foundational identity control. |\n| `terraform/iam.tf` | `github-actions-deploy` role restricted to allowed repos | Effective security depends on exact `sub`/audience conditions and permissions. A repository allowlist alone may still grant every workflow/ref/environment in those repos unless further constrained. |\n| `terraform/s3.tf` | `sonarmd-deploy-artifacts` bucket | Long-lived deployment artifact/config storage. Versioning, encryption, public access block, retention and write principals determine integrity. |\n| `terraform/ssm.tf` | Register `SonarMD-DeployAPI` document | Makes the checked-in command document executable through SSM against authorized instances/targets. |\n| `ssm-documents/deploy-api.json` | API deployment command | Remote command execution specification; artifact verification, path validation, service restart and rollback semantics are security-critical. |\n\n# 9. Schemas and templates\n\n| File | Intent | Operational reality |\n|---|---|---|\n| `schemas/agent-review-findings.v2.schema.json` | Constrain agent output | Prevents structurally invalid findings but cannot prove factual correctness or eliminate prompt injection. |\n| `schemas/deploy.schema.json` | Validate deployment contract | Governs declared bundles/deploy metadata; consumers must enforce the schema version actually reviewed. |\n| `templates/configuration.json.tpl` | Standard application configuration template | Becomes secret-bearing runtime configuration after environment substitution; template fields define the secret/config surface. |\n\n# 10. Documentation corpus — intent vs implementation status\n\n| Document | Purpose | Operational note |\n|---|---|---|\n| `README.md` | Describes CI-sign/gate model and onboarding | Current tree contains many additional subsystems not represented by the opening “two pieces” framing. README is materially narrower than repository reality. It also references `gate.yml`, while the inventoried top-level workflow list does not contain that file. |\n| `DECISIONS.md` | Architectural decision history | Must be treated as intent/history, not proof current implementations still comply. |\n| `docs/architecture.md` | Platform architecture | Cross-check against current workflow call graph and permissions. |\n| `docs/pipeline.md` | CI/CD lifecycle | Validate fallback builds, artifact-store behavior, Slack trigger and release mutation against implementation. |\n| `docs/platform-spec.md` | Platform contract/specification | Normative only where workflows/actions enforce it. |\n| `docs/contract-gates.md` | Contract validation/gating | Actual failure-open behavior must be checked action by action. |\n| `docs/migration-runbook.md` | Adoption/migration instructions | Represents intended rollout, not current per-repo state. |\n| `docs/agent-architecture-review.md` | Agent subsystem documentation | Security claims depend on `pull_request_target` handling, container isolation and publisher validation. |\n| `docs/system-diagrams.md` | Architecture diagrams | Diagrams can omit mutation and credential edges; machine-derived call graph should supersede prose diagrams. |\n| `docs/session-output.md` | Historical/generated session output | Evidence of design activity, not authoritative runtime configuration. |\n\n# 11. Mutation capability matrix\n\n| Capability | Components |\n|---|---|\n| Create Git tags | `create-tag`, `auto-safety-tag.yml`, per-repo `auto-tag.yml` |\n| Derive future versions from tags | `next-version`, `resolve-build-tag`, `tagging-and-classification`, `release-note-maintainer` |\n| Create/publish GitHub Releases | `create-release`, `upload-release-asset` |\n| Write PR comments/checks/labels | `agent-arch-review-publish`, required agent workflow |\n| Create/update GitHub Deployments | `open-deployment`, `gh-deployment-status.sh`, CD workflows |\n| Publish GHCR packages | `build-agent-reviewer-image.yml`, `artifact-store-push` |\n| Pull executable/opaque GHCR content | agent-review workflow, artifact-store pull |\n| Upload/download Actions artifacts | bundle/pack/download actions |\n| Assume AWS role | OIDC/Terraform/CD paths |\n| Write S3 | deployment role and artifact paths |\n| Execute SSM commands | CD/SSM deployment paths |\n| Mutate Cloudflare Worker/KV | deploy worker, rotate key, toggle verification |\n| Load organization secrets | reusable workflows, 1Password action |\n| Execute arbitrary caller shell | `run-shell-block`, caller commands in CI/CD workflows |\n| Execute privileged container | QEMU setup in reviewer image build (runtime-log confirmed) |\n| Trigger deployment through Slack | `signal-deployment`, `slack-deploy-message` |\n| Mutate Confluence deployment log | Confluence helper |\n\n# 12. Trust boundaries\n\n1. **Consuming repository → central workflow:** caller provides event context, shell commands, configuration and effective token permissions.\n2. **Untrusted PR → `pull_request_target`:** PR content is data processed in base-repo privileged context.\n3. **Central workflow → external actions:** major-version tags resolve to upstream-maintained code.\n4. **Build workflow → mutable containers/packages:** `latest`/`stable` dependencies execute during build.\n5. **GitHub Actions → GHCR:** package write and attestation write publish organization artifacts.\n6. **GitHub Actions → AWS via OIDC:** token claims select a long-lived IAM role.\n7. **GitHub Actions → Slack:** webhook/API messages may be both notifications and commands.\n8. **Slack → external Ansible runner:** text command parsing crosses from collaboration platform to deployment control.\n9. **External runner → GitHub/Confluence:** deployment completion mutates external systems with service credentials.\n10. **Cloudflare KV → artifact verification/signing:** remote mutable state controls deployment trust behavior.\n\n# 13. Priority remediation and investigation order\n\n1. Preserve and export audit logs before changing workflows, packages, tags, rulesets or credentials.\n2. Disable unexplained schedules through workflow disablement while preserving source and run logs.\n3. Pin central reusable workflows/actions by immutable commit SHA in consumers or enforce protected release tags.\n4. Remove QEMU from amd64-only builds; prohibit privileged/mutable helper images unless explicitly approved and digest-pinned.\n5. Replace all `latest`, `stable-*`, action major tags and `@main` production references with immutable digests/SHAs.\n6. Enumerate every caller of reusable workflows and compute effective permissions/secrets per job.\n7. Review all `pull_request_target` paths for head checkout, path traversal, shell construction, artifact poisoning and secret exposure.\n8. Separate arbitrary caller shell from jobs containing deployment/package/release/cloud credentials.\n9. Require digest and signature verification for every GHCR artifact pull before extraction/execution.\n10. Protect tags with organization tag rulesets, restrict creation/update/deletion and eliminate broad bypass actors.\n11. Treat artifact-verification kill-switch changes as production security events requiring dual control and alerting.\n12. Correlate package deletion events with `programmatic_access_type`, token/app ID, request ID, user agent and workflow run.\n\n# 14. Evidence relevant to the current incident\n\n- The supplied image-build log identifies source repository `sonarmd/workflows`, source commit `41534cc29543ce8455d1ad10b70f88fc6c357d20`, and workflow run `29677022417`.\n- The run had `contents: read`, `packages: write`, `attestations: write` and used GHCR login under `github.actor` with `GITHUB_TOKEN`.\n- It executed a privileged QEMU/binfmt setup before package publication and enabled BuildKit insecure/network-host entitlements.\n- It published three human tags and multiple content-addressed OCI objects, explaining clustered package-published audit events for a single run.\n- This workflow does not explain package-version deletion events. Deletion requires a separate credential/action path with package admin/delete authority.\n- The repository contains numerous tag/release/package mutation mechanisms, so forensic attribution must use audit token/application fields rather than displayed username alone.\n\n# 15. Review limitations\n\nThis notebook is pinned to one commit. Runtime behavior can differ because callers supply permissions/secrets/inputs and because multiple dependencies are mutable. Binary archive content (`archive/pre-collapse-workflows-2026-04-21.zip`) was inventoried but not expanded in this snapshot. Effective organization rulesets, environment protections, package permissions, Cloudflare/AWS live policy and GitHub audit metadata are external state and must be attached as separate evidence.\n'''\nout.write_text(content, encoding='utf-8')\nprint(f'Wrote {out} ({out.stat().st_size} bytes)')"}




