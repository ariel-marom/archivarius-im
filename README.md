# Archivarius IM

A corpus navigator and consistency checker for the Informational Monism research archive.

**Status:** project scope and first milestones. The application is not implemented yet.

Archivarius IM is intended to help maintain, explore, and audit a growing scholarly corpus. It should make descriptive facts easy to retrieve while keeping interpretation and editorial decisions with the author.

## Planned capabilities

- **Corpus catalog:** inventory works and record identifiers, titles, versions, dates, DOIs, and links.
- **Integrity checks:** find broken links, duplicate identifiers, and inconsistent metadata.
- **Text metrics:** count words for each work and chapter; report the number of chapters.
- **Page counts:** use the page count of an associated PDF where available. Markdown files have no fixed pagination, so the tool must not present an estimated page count as an exact one.
- **Reference registries:** collect cited sources and the author's own works, normalize bibliographic records where possible, and show how often each source appears across the corpus.
- **Traceable search:** find terms and passages with their work, section, and source location.

## Initial milestones

1. Build a catalog of works and validate their identifiers, links, and DOI metadata.
2. Add word, chapter, and PDF page counts at both work and chapter level where the source format permits.
3. Extract references into a reviewable registry, including occurrence counts and links back to each citation in the corpus.
4. Add search and navigation across the indexed texts.

## Principles

- Keep source documents unchanged; report findings rather than silently editing or cleaning the corpus.
- Preserve provenance: counts, references, and search results should point back to the source file and section.
- Treat automated reference matching as a suggestion when records are ambiguous; allow human review.
- Do not infer the truth or evidential strength of philosophical or scientific claims.
- Never invent missing metadata or page counts; mark unavailable information clearly.

## Possible future work

A human-reviewed claim register and a map of relations among works may be added later. These are exploratory features, not part of the initial milestones.
