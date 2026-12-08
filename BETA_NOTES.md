# Scholarly Work Explorer — Experimental Public Beta
> **LIVE RELEASE UPDATE — 2026-12-09 KST:** This experimental public beta is **already published** at https://jooyeolkim.com/scholarly-work-explorer-demo/. The historical "Hosting" instructions at the end of this file were written **before** GitHub Pages was enabled; they are not unfinished setup steps. The [public beta release PR #2](https://github.com/jooyeolkim1990/scholarly-work-explorer-demo/pull/2) was merged, followed by the [header correction PR #3](https://github.com/jooyeolkim1990/scholarly-work-explorer-demo/pull/3). GitHub Pages deployment and integrity tests passed for the deployed SHA \`114f4a128485d0670f98323dd6dcb5bce35541d9\`. The owner also confirmed the URL opens in an incognito browser. See the dated addendum below for exact scope and remaining work.


This repository contains the **public-only** static Explorer site, not the private research archive or original audit materials.

## Coverage
- 27 selected scholarly Works and 202 registered intellectual Elements
- Three selected work-level analytical comparisons
- Four selected Element-level analytical relations in two illustrated trails
- Three interactive research-map modes: research lineage, within-paper argument, selected Element genealogy

## Interpretation boundaries
The Explorer is an independently authored editorial research guide. It is **not** a systematic literature review, an original-data statistical reanalysis, an endorsement by paper authors, a verified direct-citation genealogy, or certification of each intellectual Element. A selected editorial comparison does not by itself establish citation, causal transmission, methodological repair, or historical influence. Specific claims retain their recorded source and review qualifiers.

Errors, missing source anchors, version conflicts, unclear labels, and usability feedback may be reported through this repository's **Issues** tab. Improvements and corrections should be documented in subsequent revisions.

## Publication files
- `index.html`: stand-alone interactive static site with bundled allowlisted public data
- `data.json`: readable public data payload, matching the embedded dataset in `index.html`

This build derives from the private Explorer D3 public beta candidate reviewed in GitHub Actions run 48079775651. Neither the private repository nor third-party PDF scans are included.

## Hosting
Publishing the page through GitHub Pages requires the repository owner to enable Pages in **Settings → Pages**, choose **Deploy from a branch**, and select `main` / `(root)` after this PR has been reviewed and merged.

---

## Publication and operations addendum — 2026-12-09 KST

**Observed state:** The experimental public beta is live at **https://jooyeolkim.com/scholarly-work-explorer-demo/**, served from this public repository's \`main/(root)\` via GitHub Pages. The repository is public; the separately maintained scholarly source and audit repository remains private.

### Actual release sequence

1. **Private candidate:** [Scholarly-Work-Explorer PR #50](https://github.com/jooyeolkim1990/Scholarly-Work-Explorer/pull/50) was merged 2026-12-08 UTC, establishing a source-derived D3 public-beta candidate. Its [candidate QA run 48079775651](https://github.com/jooyeolkim1990/Scholarly-Work-Explorer/actions/runs/48079775651) concluded successfully. This was **not yet** a publicly hosted URL.
2. **Public release:** [This repo PR #2](https://github.com/jooyeolkim1990/scholarly-work-explorer-demo/pull/2), **merged 2026-12-09 05:59 KST**, added public-only \`index.html\`, parity \`data.json\`, this beta note, and integrity CI. Merge SHA: \`4ed14da79e277d836d40e3241819af50cc800944\`. [Integrity run](https://github.com/jooyeolkim1990/scholarly-work-explorer-demo/actions/runs/48160111990) and [initial Pages deployment run](https://github.com/jooyeolkim1990/scholarly-work-explorer-demo/actions/runs/48160935599) were successful.
3. **Release notice correction:** [This repo PR #3](https://github.com/jooyeolkim1990/scholarly-work-explorer-demo/pull/3), **merged 2026-12-09 06:08 KST**, replaced the obsolete header claiming \`D2 preview only—not yet approved for publication\`. The live page instead identifies an **experimental public beta**, an independent editorial guide, selected analytical comparisons that are **not verified citation pathways**, and welcomes corrections/feedback. Merge SHA: \`114f4a128485d0670f98323dd6dcb5bce35541d9\`. [Post-correction integrity](https://github.com/jooyeolkim1990/scholarly-work-explorer-demo/actions/runs/48161856171) and [Pages deployment](https://github.com/jooyeolkim1990/scholarly-work-explorer-demo/actions/runs/48161856324) succeeded.
4. **Anonymous access check:** The owner opened the deployed site in an incognito browser, observing the working Research Maps landing screen, visible map edges, and horizontal scrolling. This is a real observed smoke test, **not a full cross-browser, mobile or external researcher usability study**.

**Older staging:** [PR #1](https://github.com/jooyeolkim1990/scholarly-work-explorer-demo/pull/1) was a distinct November 2026 **five-Work / 48-Element draft** and remains open. It must not be confused with or merged over the 27/202 live beta.

### Current public product and interpretive boundary

- **27 selected Works**, **202 registered intellectual Elements**.
- **Three** selected work-level editorial analytical comparisons; **four** selected Element-level analytical relations across **two** illustrative trails.
- Three research-map views: research lineage, within-paper argument, selected Element genealogy.
- Top-level navigation and default screen: **Research Maps → Works → Relationships**, with **Research Maps** the landing view.
- \`index.html\` is a self-contained interactive public-only HTML with embedded allowlisted public JSON; \`data.json\` separately exposes the matching dataset. The published integrity workflow checks parity and structural invariants.
- The relationships and maps represent selected reading/editorial comparisons and qualified within-work connections, **not proven direct citations, causal influence, source-certified repair, or a comprehensive intellectual genealogy**. Neither 27 Works nor 202 Elements imply universal independent source re-verification.
- No private source repository, audit paths, internal ledger contents, or third-party scanned PDFs should be added to this public derivative.

### Early external AI reading: bounded observation

Immediately after launch, the owner used a Gemini browser assistant to ask what the Explorer was, who built it, and whether the builder was trustworthy. The assistant could summarize the site's purpose and interpretive cautions; initially it did not identify a named builder, while direct provision of the URL led to an external-information-based identification. Its credibility answer also referenced institutional affiliation and academic credentials. This was **exploratory assistant-response observation**, not a formal user study, not spontaneous search discovery without a supplied URL, and not endorsement or independent validation of the research. No specific changes to site discoverability or authorship attribution have been deployed on the basis of this observation.

### Continuation / next obligations

1. Check the actual public URL, build SHA, GitHub Pages workflow and data parity whenever resuming work; dated SHAs are snapshots, not guaranteed current heads.
2. Collect **actual** bug reports, missing sources, version-specific objections and navigation feedback through Issues and authorized outreach. Do not treat informal AI commentary as researcher acceptance.
3. Preserve release qualifications for the 27/202 inventory and all selected relation types. Distinguish edited comparisons from independently proven direct-citation relations.
4. Decide whether explicit authorship/organization attribution, accessibility improvements, research reading tasks, and search-discovery experiments are worth future **separately authorized** changes. None is asserted to be completed here.
5. Keep the private original private, the public-only files aligned, and the old PR #1 unmerged. Use branches and review PRs; do not modify \`main\` directly or merge without specific approval.

**D3 is live as an experimental public beta. D4 independent external researcher feedback, systematic usability validation, and remaining source/edition review obligations are not declared complete.**

**Cross-repository handoff:** The private source repository's \`docs/D3_PUBLIC_BETA_RELEASE_HANDOFF_20261209.md\` records the full D1–D4 continuity and links the verified publication chain; this file records the corresponding public-deployment state without exposing internal research materials.
