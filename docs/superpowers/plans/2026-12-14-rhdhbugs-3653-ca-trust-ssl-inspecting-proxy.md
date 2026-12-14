# RHDHBUGS-3653: CA trust and proxy config behind an SSL-inspecting proxy — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task (native execution — subagent dispatch is unavailable this session). Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace four fragmented/incorrect CA-trust docs with one correct,
ticket-verified assembly covering both RHDH trust points (`SSL_CERT_FILE`
for plugin installs, `NODE_EXTRA_CA_CERTS` for the backend) behind an
SSL-inspecting corporate proxy, on OpenShift and non-OpenShift Kubernetes,
for Operator and Helm.

**Architecture:** AsciiDoc modular docs (ASSEMBLY includes PROCEDURE/REFERENCE
modules). This is content work, not code — "tests" are `build-ccutil.sh`
validation (no "Unknown ID" / "fails to validate" errors) plus explicit
grep checks that each content-accuracy requirement from the ticket appears
verbatim in the right file. No unit test framework applies.

**Tech Stack:** AsciiDoc, ccutil/DITA-OT-less AsciiDoc build
(`./build/scripts/build-ccutil.sh`), repo's existing attribute set
(`{product-very-short}`, `{ocp-short}`, `{product-custom-resource-type}`, etc.)

**Spec:** `/home/ffloreth/.claude/plans/https-redhat-atlassian-net-browse-rhdhbu-vivid-catmull.md`
(approved brainstorming design doc) and
https://redhat.atlassian.net/browse/RHDHBUGS-3653 (source of all verified
technical content — YAML snippets, mount paths, domain lists, troubleshooting
notes are copied from there, not re-derived).

## Global Constraints

- Branch: `rhdhbugs-3653-ca-trust-ssl-inspecting-proxy`, based on
  `upstream/release-1.10` (confirmed current HEAD). PR targets
  `release-1.10` on `redhat-developer/red-hat-developers-documentation-rhdh`,
  **not** `main`.
- Mount path for the corporate CA bundle is `/etc/pki/ca-trust/custom`
  (exact value verified in the ticket) — never
  `/etc/pki/ca-trust/extracted/pem` (that path is the bug being fixed) and
  never `/etc/pki/tls/certs/` (same class of bug, being retired).
- Every new module/assembly ID follows the existing kebab-case + `_{context}`
  convention (see sibling files already in the repo).
- `:_mod-docs-content-type:` header is mandatory on every module/assembly —
  never remove it when editing.
- No AEM/DITA conversion in this PR — AsciiDoc/GitHub only, 2.1/AEM is
  explicit future work.
- Confirmed via `git grep` (release-1.10, 2026-12-14): the three retired
  modules each have exactly one include site — no other file references
  them. Re-verify this inside each task before deleting, since the branch
  moves between tasks.

## Review Focus

- **Helm array-replace footgun:** a reader pastes the Helm snippet without
  copying the chart's existing `initContainers`/`extraEnvVars`/
  `extraVolumeMounts`/`extraVolumes` defaults first, silently breaking
  plugin installation. The existing repo convention is an `IMPORTANT`
  admonition on every Helm step (see
  `proc-install-plugins-from-oci-plugins-by-mounting-the-ca-bundle.adoc`) —
  Task 2 must carry it verbatim in the new Helm step.
- **Old broken mount path copy-pasted forward:** a reader familiar with the
  current (wrong) `proc-install-plugins-from-oci-plugins-in-openshift.adoc`
  reuses `/etc/pki/ca-trust/extracted/pem` from memory or an old bookmark.
  Task 2's OpenShift module must explicitly warn against that exact path
  and state why (it hides the image's own CA bundles).
- **ROSA/hosted-control-plane cluster-wide CA check silently "passes" as empty:**
  a reader on ROSA runs `oc get proxy cluster -o jsonpath='{.spec.trustedCA.name}'`,
  gets nothing, and doesn't realize they need
  `rosa edit cluster --additional-trust-bundle-file` instead of giving up or
  filing a false bug. Task 2's prerequisite step must call out the ROSA path
  explicitly, not just the generic OpenShift one.
- **CA trust fixes certs but not an egress allowlist:** a reader whose proxy
  only allows approved domains applies the CA fix, still sees failures, and
  assumes the fix didn't work. Task 3's reference module must state plainly
  that CA trust and the allowlist are separate problems, with the domain
  list.
- **`.pem` silently ignored under `/etc/containers/certs.d/<host>/`:** a
  reader using the per-registry-TLS module (kept, not retired) names their
  file `ca.pem` instead of `ca.crt` and gets no error, just continued
  failures. Task 4 must add this caveat to the per-registry module, since
  it's the one place in the docs where that mount convention lives.

---

## Task 1: New CA-trust assembly (OpenShift + non-OpenShift modules, wired in, old NODE_EXTRA_CA_CERTS module retired)

**Files:**
- Create: `modules/configure_configuring-rhdh/proc-configure-ca-trust-on-openshift.adoc`
- Create: `modules/configure_configuring-rhdh/proc-configure-ca-trust-on-non-openshift-kubernetes.adoc`
- Create: `assemblies/configure_configuring-rhdh/assembly-configure-ca-trust-for-an-ssl-inspecting-corporate-proxy.adoc`
- Modify: `titles/configure_configuring-rhdh/master.adoc` — replace the
  `proc-configure-trust-for-corporate-certificate-authority-with-node-extra-ca-certs.adoc`
  include with the new assembly include, same position (right after
  `assembly-run-rhdh-behind-a-corporate-proxy.adoc`).
- Delete: `modules/configure_configuring-rhdh/proc-configure-trust-for-corporate-certificate-authority-with-node-extra-ca-certs.adoc`

**Interfaces:**
- Produces: assembly id `configure-ca-trust-for-an-ssl-inspecting-corporate-proxy`
  (anchor `[id="configure-ca-trust-for-an-ssl-inspecting-corporate-proxy_{context}"]`),
  referenced by Task 3 (cross-reference from the corporate-proxy assembly)
  and by Task 2 (cross-reference from the OCI-custom-certificates assembly).
- Produces: module id `configure-ca-trust-on-openshift_{context}` and
  `configure-ca-trust-on-non-openshift-kubernetes_{context}`.

- [ ] **Step 1: Confirm no other xref/include references the module being deleted**

Run: `git grep -n "configure-trust-for-corporate-certificate-authority-with-node-extra-ca-certs" -- '*.adoc'`
Expected: exactly one match (the include in `titles/configure_configuring-rhdh/master.adoc`) plus the module's own `[id=...]` line — i.e. two matches total, both in files this task already touches. If a third match appears, stop and reconcile with the plan before deleting.

- [ ] **Step 2: Write `proc-configure-ca-trust-on-openshift.adoc`**

`:_mod-docs-content-type: PROCEDURE`, id
`configure-ca-trust-on-openshift_{context}`, title along the lines of
"Configure CA trust on OpenShift". Content, from the ticket verbatim:
- Prerequisite bullet: `oc get proxy cluster -o jsonpath='{.spec.trustedCA.name}'`
  should return a name; on ROSA/hosted-control-plane clusters it's set via
  the cluster's additional trust bundle instead (e.g.
  `rosa edit cluster --additional-trust-bundle-file`), not from inside the
  cluster; if neither is set, direct the reader to the non-OpenShift module
  (Step 3) instead.
- ConfigMap YAML with `config.openshift.io/inject-trusted-cabundle: "true"`
  label (from the ticket).
- Operator CR snippet: `extraFiles.configMaps` mounting at
  `/etc/pki/ca-trust/custom`, targeting `install-dynamic-plugins` and
  `backstage-backend`; `extraEnvs.envs` setting `SSL_CERT_FILE` (container:
  `install-dynamic-plugins`) and `NODE_EXTRA_CA_CERTS` (container:
  `backstage-backend`), both pointed at
  `/etc/pki/ca-trust/custom/ca-bundle.crt`. Note the ConfigMap must exist
  before the CR is applied.
- Helm snippet: same mounts/env vars under `upstream.backstage`, with the
  existing repo's `IMPORTANT` admonition about copying the chart's default
  array entries first (match the wording style in
  `modules/shared/proc-install-plugins-from-oci-plugins-by-mounting-the-ca-bundle.adoc`).
- `IMPORTANT` or `WARNING` admonition: do not mount at
  `/etc/pki/ca-trust/extracted/pem` — it hides the image's default CA
  bundles and causes the same `x509` error unless `SSL_CERT_FILE` is also
  set (this is the ticket's exact failure mode).
- Note: the catalog index image is pulled the same way as plugins, so this
  fix covers it too.

- [ ] **Step 3: Write `proc-configure-ca-trust-on-non-openshift-kubernetes.adoc`**

`:_mod-docs-content-type: PROCEDURE`, id
`configure-ca-trust-on-non-openshift-kubernetes_{context}`, title along the
lines of "Configure CA trust on AKS, EKS, and GKE". Content, from the
ticket verbatim:
- There is no cluster-wide CA injection like OpenShift's, so create the
  ConfigMap yourself with the corporate CA (`ca-bundle.crt` key, PEM
  format) in the RHDH namespace.
- Same Operator CR / Helm mounts and env vars as Step 2 (reuse the same
  YAML pattern, same mount path `/etc/pki/ca-trust/custom`).
- Note: both `SSL_CERT_FILE` and `NODE_EXTRA_CA_CERTS` add to the image's
  default CAs instead of replacing them — this ConfigMap only needs the
  corporate CA.
- Optional: trust-manager (cert-manager project) can keep this ConfigMap in
  sync.
- Note: node-level custom CA features (for example on AKS) don't help —
  they don't reach inside the pod.

- [ ] **Step 4: Write `assembly-configure-ca-trust-for-an-ssl-inspecting-corporate-proxy.adoc`**

`:_mod-docs-content-type: ASSEMBLY`, id
`configure-ca-trust-for-an-ssl-inspecting-corporate-proxy_{context}`,
follow the `ifdef::context[:parent-context: {context}]` /
`:context:` / restore pattern used in
`assembly-run-rhdh-behind-a-corporate-proxy.adoc`. Title: "Configure CA
trust for {product} behind an SSL-inspecting corporate proxy". Abstract:
explain the two independent trust points (skopeo in
`install-dynamic-plugins`, fixed with `SSL_CERT_FILE`; Node in
`backstage-backend`, fixed with `NODE_EXTRA_CA_CERTS`; both must point at
the same CA bundle) — inline prose, no separate concept module, matching
the proxy assembly's style. Include the two Step 2/3 modules at
`leveloffset=+1`.

- [ ] **Step 5: Wire into `titles/configure_configuring-rhdh/master.adoc` and delete the old module**

Replace the line
`include::modules/configure_configuring-rhdh/proc-configure-trust-for-corporate-certificate-authority-with-node-extra-ca-certs.adoc[leveloffset=+1]`
with
`include::assemblies/configure_configuring-rhdh/assembly-configure-ca-trust-for-an-ssl-inspecting-corporate-proxy.adoc[leveloffset=+1]`.
Delete `modules/configure_configuring-rhdh/proc-configure-trust-for-corporate-certificate-authority-with-node-extra-ca-certs.adoc`.

- [ ] **Step 6: Build and verify**

Run: `./build/scripts/build-ccutil.sh` (full build, or scoped to
`configure_configuring-rhdh` if the script supports a title filter — check
`--help`).
Expected: no "Unknown ID" or "fails to validate" errors for
`configure_configuring-rhdh`; the new assembly section appears in the
built output.
Then: `grep -q "etc/pki/ca-trust/custom" modules/configure_configuring-rhdh/proc-configure-ca-trust-on-openshift.adoc` and the same for the non-OpenShift module — both must succeed (Review Focus: old broken path).
Then: `grep -q "rosa edit cluster" modules/configure_configuring-rhdh/proc-configure-ca-trust-on-openshift.adoc` — must succeed (Review Focus: ROSA).
Then: `grep -q "extracted/pem" modules/configure_configuring-rhdh/proc-configure-ca-trust-on-openshift.adoc` — must succeed (the warning references the old path by name).

- [ ] **Step 7: Commit**

```bash
git add modules/configure_configuring-rhdh/proc-configure-ca-trust-on-openshift.adoc \
  modules/configure_configuring-rhdh/proc-configure-ca-trust-on-non-openshift-kubernetes.adoc \
  assemblies/configure_configuring-rhdh/assembly-configure-ca-trust-for-an-ssl-inspecting-corporate-proxy.adoc \
  titles/configure_configuring-rhdh/master.adoc
git rm modules/configure_configuring-rhdh/proc-configure-trust-for-corporate-certificate-authority-with-node-extra-ca-certs.adoc
git commit -m "docs: add CA trust assembly for RHDH behind an SSL-inspecting proxy (RHDHBUGS-3653)"
```

---

## Task 2: Retire the two broken plugin-install CA modules, add cross-reference

**Files:**
- Modify: `assemblies/extend_installing-and-viewing-plugins-in-rhdh/assembly-install-plugins-from-oci-registries-by-using-custom-certificates.adoc`
- Delete: `modules/shared/proc-install-plugins-from-oci-plugins-in-openshift.adoc`
- Delete: `modules/shared/proc-install-plugins-from-oci-plugins-by-mounting-the-ca-bundle.adoc`
- Incidental fix (unplanned, see ledger): `modules/shared/proc-load-a-plugin-packaged-as-an-oci-image.adoc` — pre-existing `[default-source,yaml]` typo (line 78) that this task's structural change exposed as a fatal build failure; corrected to `[source,yaml]`.

**Interfaces:**
- Consumes: Task 1's assembly id
  `configure-ca-trust-for-an-ssl-inspecting-corporate-proxy_{context}` (for
  the cross-reference xref target — same `{context}` namespace issue
  applies across titles, so link with a full xref including the module's
  resolved anchor, matching how other cross-title xrefs are written
  elsewhere in the repo — check one existing cross-title xref for the exact
  syntax before writing this one).

- [ ] **Step 1: Confirm no other xref/include references the two modules being deleted**

Run: `git grep -n "install-plugins-from-oci-plugins-in-openshift\|install-plugins-from-oci-plugins-by-mounting-the-ca-bundle" -- '*.adoc'`
Expected: each filename appears exactly twice (its own `[id=...]` line plus
one include site in the custom-certificates assembly). Any third match
means stop and reconcile.

- [ ] **Step 2: Edit the assembly**

In `assembly-install-plugins-from-oci-registries-by-using-custom-certificates.adoc`,
remove the two
`include::../modules/shared/proc-install-plugins-from-oci-plugins-in-openshift.adoc[leveloffset=+1]`
and
`include::../modules/shared/proc-install-plugins-from-oci-plugins-by-mounting-the-ca-bundle.adoc[leveloffset=+1]`
lines, leaving the `per-registry-tls-configuration` include as the sole
remaining module. Add one sentence after the assembly's intro paragraph (before
the remaining include) pointing to Task 1's new assembly for trusting a
corporate CA across the whole deployment (for example, behind an
SSL-inspecting proxy).

**Correction (ruled during execution):** this is a cross-title reference —
`xref:` cannot resolve across titles (each title is an independent ccutil
build). Use `{configuring-book-link}#configure-ca-trust-for-rhdh-behind-an-ssl-inspecting-corporate-proxy_configuring-rhdh[Configure CA trust for {product} behind an SSL-inspecting corporate proxy]`
instead, matching the `{<title>-book-link}#<anchor>[text]` convention used
elsewhere in the repo (see `artifacts/attributes.adoc` for the per-title
`*-book-link` attributes). Note the assembly and module ids/filenames from
Task 1 were also renamed per CQA-10 — the actual target id is
`configure-ca-trust-for-rhdh-behind-an-ssl-inspecting-corporate-proxy_configuring-rhdh`,
not the originally-planned `configure-ca-trust-for-an-ssl-inspecting-corporate-proxy_configuring-rhdh`.

- [ ] **Step 3: Delete the two retired module files**

```bash
git rm modules/shared/proc-install-plugins-from-oci-plugins-in-openshift.adoc
git rm modules/shared/proc-install-plugins-from-oci-plugins-by-mounting-the-ca-bundle.adoc
```

- [ ] **Step 4: Build and verify**

Run: `./build/scripts/build-ccutil.sh` scoped to
`extend_installing-and-viewing-plugins-in-rhdh` (or full build).
Expected: no "Unknown ID"/"fails to validate" errors; the
custom-certificates assembly now shows only the per-registry-TLS procedure
plus the new cross-reference sentence; the xref resolves (not a broken
link).

- [ ] **Step 5: Commit**

```bash
git add assemblies/extend_installing-and-viewing-plugins-in-rhdh/assembly-install-plugins-from-oci-registries-by-using-custom-certificates.adoc
git commit -m "docs: retire broken CA-mount modules, link to new CA-trust doc (RHDHBUGS-3653)"
```

---

## Task 3: Cross-reference from the corporate-proxy assembly; `.crt`/`.pem` caveat on the per-registry module

**Files:**
- Modify: `assemblies/configure_configuring-rhdh/assembly-run-rhdh-behind-a-corporate-proxy.adoc`
- Modify: `modules/shared/proc-install-plugins-from-oci-plugins-by-using-per-registry-tls-configuration.adoc`

**Interfaces:**
- Consumes: Task 1's assembly anchor (same `{context}` as this assembly,
  so a same-title xref — simpler syntax, no cross-title context suffix
  needed; confirm by checking how other same-title xrefs are written in
  this assembly's sibling files).

- [ ] **Step 1: Add cross-reference to the corporate-proxy assembly**

At the end of `assembly-run-rhdh-behind-a-corporate-proxy.adoc` (after the
last `include::`, before the `:context: {previouscontext}` restore lines),
add one sentence: if your proxy also performs SSL inspection, see
xref:configure-ca-trust-for-an-ssl-inspecting-corporate-proxy_configuring-rhdh[].
Per `feedback_deref_context_xref.md`, `{context}` must always be
dereferenced to its literal resolved value — at this point in the file
`{context}` is `run-rhdh-behind-a-corporate-proxy` (the proxy assembly's own
local context), not the target's, so the target context (`configuring-rhdh`,
the title-level value the new assembly resolves to once the proxy
assembly's local context is restored) must be spelled out explicitly, same
as Task 2's cross-title xref.

- [ ] **Step 2: Add the `.crt`/`.pem` caveat**

In `proc-install-plugins-from-oci-plugins-by-using-per-registry-tls-configuration.adoc`,
add an admonition (`NOTE` or `IMPORTANT`, matching this module's existing
admonition style) stating: files under
`/etc/containers/certs.d/<host>:<port>/` must have a `.crt` extension —
`.pem` files are silently ignored.

- [ ] **Step 3: Build and verify**

Run: `./build/scripts/build-ccutil.sh` scoped to `configure_configuring-rhdh`
and `extend_installing-and-viewing-plugins-in-rhdh` (or full build).
Expected: no errors; the new cross-reference in the proxy assembly resolves;
`grep -q '\.crt' modules/shared/proc-install-plugins-from-oci-plugins-by-using-per-registry-tls-configuration.adoc` and `grep -qi 'silently ignored\|ignored' ` on the same file both succeed.

- [ ] **Step 4: Commit**

```bash
git add assemblies/configure_configuring-rhdh/assembly-run-rhdh-behind-a-corporate-proxy.adoc \
  modules/shared/proc-install-plugins-from-oci-plugins-by-using-per-registry-tls-configuration.adoc
git commit -m "docs: cross-link CA trust doc from proxy assembly, add .crt/.pem caveat (RHDHBUGS-3653)"
```

---

## Task 4: Allowlist/troubleshooting reference module, final full-build verification, PR

**Files:**
- Create: `modules/configure_configuring-rhdh/ref-ca-trust-proxy-allowlist-and-troubleshooting.adoc`
- Modify: `assemblies/configure_configuring-rhdh/assembly-configure-ca-trust-for-an-ssl-inspecting-corporate-proxy.adoc`
  (add the include)

**Interfaces:**
- Consumes: Task 2's kept per-registry module id (for the cross-reference
  on `.crt`/`.pem`) and the air-gapped title's mirroring assemblies (for
  the "mirror instead of opening the allowlist" cross-reference — resolve
  the exact assembly id by reading
  `titles/install_installing-rhdh-in-an-air-gapped-environment/master.adoc`
  before writing the xref).

- [ ] **Step 1: Write `ref-ca-trust-proxy-allowlist-and-troubleshooting.adoc`**

`:_mod-docs-content-type: REFERENCE`, id
`ca-trust-proxy-allowlist-and-troubleshooting_{context}`. Content, from the
ticket verbatim:
- Proxy allowlist domains (only relevant if the proxy restricts to approved
  domains): `registry.access.redhat.com`, `registry.redhat.io`,
  `access.redhat.com` (signature checks — blocked means `Source image
  rejected`), `quay.io` + its CDN (`cdn01.quay.io` and other `cdn*.quay.io`
  hosts) + S3 storage (`s3.us-east-1.amazonaws.com`), `ghcr.io`,
  `pkg-containers.githubusercontent.com`, plus whatever the customer's own
  integrations call. State plainly that trusting the CA fixes certificate
  errors but does not change what the proxy allows through — these are
  separate problems.
- Alternative to opening these domains: mirror plugins and the catalog
  index to an internal registry — cross-reference the air-gapped install
  assemblies.
- Troubleshooting: per-registry certs under `/etc/containers/certs.d/<host>/`
  must end in `.crt` (cross-reference Task 3's module); test proxy
  connectivity to a cert with `openssl s_client -proxy <host>:<port>`.
- Changing the CA later: restart the RHDH pod after updating the ConfigMap
  — the backend only reads the CA at startup.

- [ ] **Step 2: Wire into the assembly**

Add
`include::../../modules/configure_configuring-rhdh/ref-ca-trust-proxy-allowlist-and-troubleshooting.adoc[leveloffset=+1]`
(path relative form matching the assembly's existing includes) as the
final include in
`assembly-configure-ca-trust-for-an-ssl-inspecting-corporate-proxy.adoc`.

- [ ] **Step 3: Full build and verify across both titles**

Run: `./build/scripts/build-ccutil.sh` (full build).
Expected: zero "Unknown ID" / "fails to validate" errors anywhere; both
`configure_configuring-rhdh` and `extend_installing-and-viewing-plugins-in-rhdh`
build clean.
Then open the built `configure_configuring-rhdh` and
`extend_installing-and-viewing-plugins-in-rhdh` HTML output in Firefox:
confirm the new assembly renders with all three modules, the old
NODE_EXTRA_CA_CERTS section is gone, the custom-certificates assembly shows
only the per-registry procedure plus the new cross-reference sentence, and
all new cross-references are clickable and land on the right anchor.
Per repo convention (`feedback_ccutil_before_commit.md`): **get explicit
user approval of the rendered output before committing/pushing this task.**

- [ ] **Step 4: Run Vale/CQA checks on all new and modified files**

Invoke the `docs-tools:lint-with-vale` skill (or `docs-tools:docs-review-style`)
against every file touched across Tasks 1-4. Expected: clean, or only
pre-existing/unrelated findings — fix anything the new content introduces
before proceeding.

- [ ] **Step 5: Commit**

```bash
git add modules/configure_configuring-rhdh/ref-ca-trust-proxy-allowlist-and-troubleshooting.adoc \
  assemblies/configure_configuring-rhdh/assembly-configure-ca-trust-for-an-ssl-inspecting-corporate-proxy.adoc
git commit -m "docs: add CA trust allowlist/troubleshooting reference (RHDHBUGS-3653)"
```

- [ ] **Step 6: Push and open PR**

```bash
git push -u origin rhdhbugs-3653-ca-trust-ssl-inspecting-proxy
gh pr create --repo redhat-developer/red-hat-developers-documentation-rhdh \
  --base release-1.10 --head themr0c:rhdhbugs-3653-ca-trust-ssl-inspecting-proxy \
  --title "RHDHBUGS-3653: Configure CA trust for RHDH behind an SSL-inspecting corporate proxy"
```
PR body: summary of the consolidation (what was added, what was retired and
why, ticket link), test plan (build-ccutil.sh clean, manual Firefox render
check). Run `gh`/`git push` outside the sandbox per
`feedback_gh_sandbox.md`.
