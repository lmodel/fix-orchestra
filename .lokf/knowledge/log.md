# Change Log

## 2026-12-21

* **Changed**: added an `about` link from the neighbours' copies to the adapt copy, since the concept and `test_schema_rules.py`'s NEIGHBOURS check both exist to compare the two.
* **Changed**: added a `references` link from the security policy to the AI covenant, since SECURITY.md's "Not covered" section points there for who vouches for the bundle's truth.
* **Changed**: added a `references` link from the AI covenant to the licence and attribution policy, since AI_COVENANT.md's own words point to NOTICE for the terms.
* **Changed**: added `relatedTo` links from knowledge sync to the other knowledge workflows, since the concept's own body says they move with it.
* **Changed**: added `relatedTo` links from lint and docs to main and the knowledge registrar, since `lint-and-docs.yaml`'s own header names them as the checks it leaves to each other.
* **Changed**: the `/elements` redirect from the retired mkdocs site is gone from `website/site.toml`; only the `/about` redirect and a `schema/*` self-mapping remain, so the concept now says that.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The sources map re-checks the documentation site with the Hugo build script that replaced the Astro build.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `fix-orchestra.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-11-05

* **Prose**: reworded 13 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Changed**: reworded sentences that shared a run of four words with the Orchestra specification, so the bundle keeps to the project's own words; no fact changed.
* **Added**: The adapt copy.
* **Added**: The common module.
* **Added**: Where FIX's files break a rule.
* **Added**: The example data.
* **Added**: The example Orchestra files.
* **Added**: The example venue's order flow.
* **Added**: FIX Latest EP312.
* **Added**: The fix-orchestra LinkML schema.
* **Added**: The generated artefacts.
* **Added**: The neighbours' copies.
* **Added**: The rules a validator cannot state.
* **Added**: The copy of FIX's files.
* **Added**: The v1.0 module.
* **Added**: The v1.1 RC3 module.
* **Added**: The words table.
* **Added**: Where the schema departs from the XSDs.
* **Added**: How the schema reads an XSD.
* **Added**: Why the schema has two editions.
* **Added**: What the real files show.
* **Added**: Adapt copy.
* **Added**: Departure.
* **Added**: Edition.
* **Added**: Member.
* **Added**: Open XML.
* **Added**: Knowledge sources map.
* **Added**: Regenerate and test.
* **Added**: Release.
* **Added**: Move to another edition.
* **Added**: Validate an Orchestra file.
* **Added**: AI covenant.
* **Added**: Licence and attribution.
* **Added**: Security policy.
* **Added**: FIX Orchestra v1.0, the Technical Standard.
* **Added**: FIX Orchestra v1.1 Release Candidate 3.
* **Added**: FIX's orchestrations repository.
* **Added**: Documentation site.
* **Added**: The XML converter.
* **Added**: The XSD converter.
* **Added**: Knowledge librarian (knowledge-librarian.yaml).
* **Added**: Knowledge registrar (knowledge-registrar.yaml).
* **Added**: Knowledge release (knowledge-release.yaml).
* **Added**: Knowledge sync (knowledge-sync.yaml).
* **Added**: Knowledge website (knowledge-website.yaml).
* **Added**: Lint and docs (lint-and-docs.yaml).
* **Added**: Build and test (main.yaml).
* **Added**: Semantic release (semantic-release.yml).
* **Added**: Upstream watch (upstream-watch.yaml).
* **Removal**: Example Service A, the sidecar's placeholder, now that real services stand in its place.
* **Removal**: Example Service B, the sidecar's placeholder, now that real services stand in its place.
* **Initialization**: Scaffolded the LOKF bundle for fix-orchestra with placeholder
  services. Real concepts to follow.
