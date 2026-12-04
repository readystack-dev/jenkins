# Jenkins 2.580.3 — ReadyStack release `2.580.3-CE-ubuntu24.04-r4`

Generated 2026-12-04 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/jenkins:2.580.3-CE-ubuntu24.04-r4` (linux/amd64). Index digest `sha256:96fe6efe726951db4cb365a44f08d2f91e5e4ad36c28450403feacc80e7d3cf0` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:f36ae7538be2fd9290a3aba9391c354106dc17d78fd829501cc4320b47e71a4b` [`TARGET_DIGEST.txt`].
- **Upstream:** Jenkins 2.580.3 built from source at `jenkins-2.580.3` of https://github.com/jenkinsci/jenkins (the 63 bundled plugins are upstream's prebuilt releases, unmodified) — upstream notes: https://github.com/jenkinsci/jenkins/releases/tag/jenkins-2.580.3 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `jenkins`.
- **Build:** `source-rebuild-java`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `2.580.3-CE-ubuntu24.04-r3`.

## What changed in this release

- Upstream version unchanged (2.580.3); ReadyStack rebuild.
- Jenkins 2.580.3 is unchanged from the release this supersedes (2.580.3-CE-ubuntu24.04-r3); this release rebuilds it. Settings, ports and data volumes are those of 2.580.3-CE-ubuntu24.04-r3: replace the container with this image on the same volumes. Known open finding: CVE-2025-66021 (high) in owasp-java-html-sanitizer 20220608.1, bundled by the antisamy-markup-formatter plugin 173.v680e3a_b_69ff3, the plugin's newest release; no release of the plugin carries the fixed library (20260101.1) yet. This release is graded below A for that finding.

## Security status at release (measured 2026-12-04)

- **Docker Scout:** 1 fixable critical/high vulnerabilities; runs as `jenkins` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/jenkins:2.580.3-CE-ubuntu24.04-r4` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** not passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Set JENKINS_ADMIN_PASSWORD for the first start of a new JENKINS_HOME: without it the container refuses to start (exit code 1) rather than run Jenkins without a security realm. If you ran the superseded release 2.580.1-CE-noble-r1 without that variable, its Jenkins had no security realm and anyone who could reach port 8080 had full administrative rights, including the script console, which runs commands in the container as uid 999: start that JENKINS_HOME on this image with JENKINS_ADMIN_PASSWORD set, then review its users, jobs, credentials and plugins and treat its secrets as exposed.
- **Documented residual (release check not passed):** CVE-2025-66021 — owasp-java-html-sanitizer 20220608.1 (CVE-2025-66021, high, XSS; fixed in 20260101.1) is bundled by the antisamy-markup-formatter plugin 173.v680e3a_b_69ff3, the plugin's newest release (2025-02-24, update centre checked 2026-12-04). The plugin's own pom pins 20220608.1; upstream's bump (jenkinsci/antisamy-markup-formatter-plugin PR #186, opened 2026-12-01) is not merged or released. 2.580.3-r4 fixes every other finding r3 carries (USN-9466-1 OpenSSL and the Ubuntu updates), so it ships with this one high disclosed rather than leave r3 on sale.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:f36ae7538be2fd9290a3aba9391c354106dc17d78fd829501cc4320b47e71a4b`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 4 of 4 use cases passed (4 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- None recorded.

## Defects fixed

- 24 problems found before release and fixed before it shipped (24 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/jenkins:2.580.3-CE-ubuntu24.04-r4
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

