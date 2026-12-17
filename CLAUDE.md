# CLAUDE.md

Guidance for working in this repository.

## What this repo is

A Jekyll (GitHub Pages, `jekyll-theme-cayman`) workshop for deploying the TIBCO Platform Control Plane (CP) and Data Plane (DP) on Azure Kubernetes Service (AKS). Published at https://tibco-bnl.github.io/workshop-tp-aks/ from the `gh-pages` branch. Documentation only; there are no tests.

Sibling repos `workshop-tp-aro` and `workshop-tp-eks` follow the same pattern; `tp-quickstart` is a different (MkDocs) site with its own conventions.

## Layout

- `README.md` / `index.md` — landing page: current release, upgrade path, Start Here table, release matrix, repo map, docs links.
- `releases/vX.Y.0.md` — per-release notes (features, chart table, upgrade from the previous minor, known issues). Status line: the newest is "Current release", older ones "Previous release".
- `howto/vX.Y/QUICK-REFERENCE.md` — per-release quick reference. Older `howto/v1.1x/` folders also hold release-specific overlay guides; they are historical.
- `howto/*.md` — shared, version-independent guides (CP+DP setup, DP-only setup, observability, DNS, image sync, BW6 driver supplements, prerequisites checklist, topology options). Chart pins and docs.tibco.com links inside them are bumped each release.
- `scripts/` — env-variable scripts and connectivity tests in use today; `scripts/v1.1x*` are historical.
- `docs/` — firewall requirements, diagrams (`.drawio`), and older working notes.
- `.claude/commands/` — slash-command prompts for provisioning tasks.
- `_config.yml`, `_layouts/`, `_includes/` — Jekyll config. Files listed under `exclude:` are not published.

## Jekyll front matter

Shared guides in `howto/*.md` and `index.md` start with front matter (`layout: default`, `title:`). `releases/*.md`, `howto/vX.Y/*.md`, and `README.md` have none. Follow the convention of the file type you are editing.

## Publishing and tags

- **Push, publish, and tag only when the user explicitly asks.** The commands below describe how it is done, not standing permission to do it.
- `gh-pages` is kept identical to `main`:
  ```bash
  git branch -f gh-pages main
  git push origin main gh-pages
  ```
- Release tags are annotated, on `main`: `git tag -a vX.Y.0 -m "TIBCO Platform vX.Y.0 Release for AKS"`, then `git push origin vX.Y.0`.
- Commit style: `docs: <imperative summary>` (for releases, `docs: update AKS workshop for TIBCO Platform X.Y`).

## Facts must have a source

- Chart versions: `artifacts/<capability>/<capability>-<ver>-charts.txt` in [tp-helm-charts](https://github.com/TIBCOSoftware/tp-helm-charts) (local clone `../tp-helm-charts`; pull first). Never infer a chart version from the platform version.
- Upgrade specifics (version gating, value transformations, tool prerequisites): `scripts/<ver>/README.md` in tp-helm-charts.
- Features, known issues, removals, requirements: versioned pages under `https://docs.tibco.com/pub/platform-cp/<ver>/doc/html/` (`Release-Notes/new-features.htm`, `Release-Notes/known-issues.htm`, `Release-Notes/deprecated-and-removed-features.htm`, `UserGuide/system-requirements.htm`, `Installation/upgrading-from-previous-version.htm`). The site returns HTTP 200 with an empty body for missing pages — check the downloaded size, not the status code. Link to the explicit version, not `latest`.
- Latest published version and date: `https://docs.tibco.com/api/products/tibco-control-plane`.

## Container registry

Use the documented TIBCO registry in current guidance: `csgprduswrepoedge.jfrog.io` (US) or `csgprdeuwrepoedge.jfrog.io` (EU), repository `tibco-platform-docker-prod` ([Pushing Images to Registry](https://docs.tibco.com/pub/platform-cp/1.22.0/doc/html/UserGuide/pushing-images-to-registry.htm); also the `sync-images.sh` default). Tell readers to use the registry URL and credentials issued for their TIBCO account. `csgprdusw2reposaas.jfrog.io` / `tibco-platform-docker-dev` remain only in historical v1.16–v1.17 material. The Helm chart repository is `https://tibcosoftware.github.io/tp-helm-charts` (`TP_TIBCO_HELM_CHART_REPO`).

## Adding a new platform release (X.Y)

Model it on the previous release commits (`git log --grep "TIBCO Platform 1.2"`):

1. Add `releases/vX.Y.0.md` and `howto/vX.Y/QUICK-REFERENCE.md`; mark the previous release notes (and any older one still saying "Current") as "Previous release".
2. Update `README.md`: current release banner, upgrade path (one minor at a time — the official upgrade script requires the exact previous version), Start Here, release matrix, repo map, docs links.
3. Bump chart pins and docs.tibco.com links in the shared `howto/*.md` guides, `.claude/commands/`, and scripts; `RELEASE_VERSION` examples in `howto/how-to-sync-images.md`.
4. `git grep -n "<prev version>"` outside `releases/` and older `howto/vX.Y/`: update references to the *current* version, keep historical ones.
5. Check internal links resolve, then commit. Tag and publish only when the user asks.

## Known pre-existing issues

- The `./troubleshooting` link in `howto/how-to-sync-images.md` points to a page that does not exist.
- `CREATION-STATUS.md` and `docs/corrections-needed.md` are historical working notes, not maintained per release.
