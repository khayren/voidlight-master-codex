---
name: voidlight-vdl
description: Author, revise, or migrate knowledge into this VDL repository (Voidlight Master Codex). Use for schema and entity design, modular Soul content, typed citations, document composition, and verification of rendered Markdown.
---

# Voidlight VDL

The VDL project lives in this repository. Paths below are relative to the
repository root. Before changing declarations or build targets, check:

- Build manifest: `vdl.toml`
- Schema: `schema.vdl`
- Project guide: `README.md`

Use the project files as the authority on supported types and existing IDs.
Rendered Soul documents are published to the Voidlight documentation
repository — see "Edit and verify" below.

## Module separation

A **module** is a top-level directory that owns its entities, its passages,
and at least one standalone document target in `vdl.toml`. Current modules:
`divine-alignment/`, `human-os/`, `dalil/`, `axiom/`.

- **Foundational concepts are their own module.** An axiom is not a part of
  a framework — frameworks `based_on` it. Keep axioms out of framework
  folders even when a framework is their only consumer today
  (`axiom/axiom-zero.vdl`, ID `soul.axiom-zero`, package `soul`).
- **A layer/section is its own document.** Every layer of a framework gets
  a `[[build.markdown]]` target (`soul/layers/<layer>.md`) while remaining
  a composed part of the framework's full document. Adding a layer =
  add the artifact folder + one build target; never edit other layers.
- **Passages live next to their artifact.** An artifact's typed passages
  live in a sibling file `<artifact>.passages.vdl` in the same folder as
  the artifact file; its `package` declares the artifact's full ID. The
  passages file follows the artifact whenever the artifact moves, and
  there is no separate passages tree
  (`divine-alignment/foundation/foundation.vdl` +
  `divine-alignment/foundation/foundation.passages.vdl`).
- **Moving a module's folder does not move its IDs.** `package` is declared
  in-file, so folder reorganization needs no rename; run `vdl validate .`
  after every move.
- New framework composition: the framework root references layers bare
  (same package or via import), `based_on` its axioms, and never reaches
  into another module's internals beyond its declared composition points.

## Writing best practices

- **One entity per file, file named after the entity.** The filename is
  part of the reading order contract for body-include composition.
- **Title carries the sentence; the ID carries the concept.** Never encode
  explanatory sentences into IDs (they become filenames and URLs).
- **No header-only artifacts.** Reading gates, section intros, and
  transitions ("Prerequisite: …", "(Advanced — …)") live as intro prose in
  the parent's `body` — never as a separate artifact whose only content is
  its title. A heading with an empty body is a structural smell.
- **No manual section separators.** The compiler inserts `---` between
  top-level sections and strips authored edge rules; never write `---` in
  bodies, and never leave `> Rujukan vX.Y.Z: §…` pointers — section
  references go through numbering or links.
- **Fenced diagrams open and close inside the same block.** An unclosed
  fence swallows the rest of the page at render time. Keep the whole
  diagram in one prose block.
- **Typed passages own their claims.** One claim per
  revelation/synthesis/analogy; inline `prose { … }` only for connective
  text; label discipline ([REVELATION]/[SYNTHESIS]/[ANALOGY]) is content
  law.
- **Cite dalil by stable coordinate ID** (`soul.revelation.quran.30.30`);
  never duplicate dalil text into framework bodies — the dalil module is
  the single source.
- **Import discipline.** One wildcard import per parent package; bare
  names inside `includes`/`passages`; quoted full IDs only across packages
  without an import. Numeric dalil coordinates cannot be bare names —
  alias them (`import soul.revelation.quran.55.33 as ar-rahman`) when a
  field needs a local handle.

## Epistemic positioning (all Voidlight knowledge modules)

Owner-approved 2027-01-01. Personal experience and reflection may explain the provenance of a framework, but do not constitute proof of its universal validity. Keep evidence, experiential provenance, interpretation, and normative orientation distinct. A formulated ideal is not a claim that its originator has achieved it, nor a standard for judging other people's worth. Keep all authored constructions open to criticism and correction; use the evidence standard appropriate to each domain.

## Intellectual provenance (all Voidlight knowledge modules)

Owner-approved 2027-01-01. Explicitly distinguish inherited concepts,
the source tradition or discipline, interpretations of those concepts,
and Voidlight's own synthesis, integration, and explanatory models.
Preserve traceable citations and acknowledgments in the reading flow
where they materially establish provenance. Do not imply that Voidlight
invented inherited concepts, that a particular classification represents
all traditions, or that an unverified attribution is established.
Unresolved source attribution belongs in a source-review backlog or
addressable audit note, not a fabricated citation. Personal credit policy
does not waive source acknowledgment.

For Divine Alignment, acknowledge tasawwuf and tazkiyat al-nafs as
intellectual roots identified by the originator. Distinguish Qur'an and
Hadith, attributed scholarly treatments and interpretations, DA's
conceptual synthesis, and its computational metaphors. Treat names or
categories adopted from those traditions as inherited, not as DA's
invention; distinguish any DA-specific selection or mapping from the
source classification. Do not introduce unsupported scholarly consensus.

## Content architecture and cross-domain provenance (all Voidlight modules)

Owner-approved 2027-01-02. Apply single responsibility, loose coupling,
single source of truth, and unidirectional provenance. Source documents
own their narrative or concepts; derivative works acknowledge and
reference their sources. Do not add reverse dependencies to source
documents merely to inventory later works or duplicate their content
across Soul, Music, and Labs. Preserve each module's independent scope.
Reference stable source entity IDs where the schema allows; do not
overload the Soul `cites` field, which refers to revelation entities,
for creative or cross-domain provenance. Introduce a separate mechanism
only through an approved schema change, not as an incidental editorial
change.

## Editorial standard (Soul)

Owner-approved 2026-12-31. Apply incrementally to all Soul modules.

- **Punctuation (owner-approved 2027-01-02):** do not introduce em dashes in authored Soul editorial prose. Prefer conjunctions or natural sentence boundaries; use an ordinary hyphen (`-`) when a dash is necessary. Preserve verbatim source quotations and historical archive text; apply this standard incrementally to authored revisions.

- **REVELATION:** present only the relevant source text or verified translation with its canonical `cites` ID. Prefer the canonical dalil registry; do not reproduce full transliterations, lengthy tafsir, or audit history in the reading flow. Never place a framework interpretation or analogy under REVELATION.
- **Tafsir / syarah:** include a short, clearly attributed explanation only when necessary to interpret the source. Distinguish the source's wording from paraphrase and the author's own interpretation; do not present unverified attributions as established.
- **SYNTHESIS:** place the author's premises, inference, interpretation, conclusion, and claim boundaries here. Cite the relevant revelation IDs. A synthesis is not revelation, even when derived from it.
- **ANALOGY:** place explanatory metaphors and mappings here, stating their limits where material. An analogy is not evidence for an ontological claim.
- **AUDIT:** preserve existing verification notes, disputed attributions, and uncertainty in the canonical registry or a separately addressable `audit_note` in the relevant passages file. Keep historical audit prose out of the primary reading flow; never silently discard an unresolved audit finding.
- **Publication:** keep the full composed document and standalone section build targets; retain existing entity IDs and citations. Edit source entities, not generated Markdown.
- **Review:** shorten presentation, not evidence. Review substantial theological or semantic changes with the owner rather than silently resolving them in editorial work. Run the existing validation, compilation, and affected-render checks before merge.

## Model the knowledge

- Give each entity an ID, an owner for its content, and a reason to be reused or addressed independently. Split by concept or role. A Markdown heading can suggest a boundary. Keep supporting paragraphs, tables, and caveats together when they explain one claim.
- Declare `package` in each source file and use a short local name for the entity. Use human-readable filenames and keep existing IDs stable when moving files or editing titles. Use full IDs across packages, or file-local imports where they improve readability. Wildcards expose direct members of one package.
- Keep ordinal numbers out of titles and filenames. Preserve meaningful designations such as `Axiom 0` and old section locators that prose still cites. Use `number_headings` per Markdown target in `vdl.toml` when a document needs generated numbering.
- A framework owns its identity and arranges reusable content. In the current Soul schema, `based_on` points to axioms, `grounded_in` points to revelations, and `cites` links a claim or module to its sources. Preserve these meanings when reorganizing a document.
- An artifact owns its title and prose and can render independently. Use `body { … }` for authored Markdown. A framework can place standalone `include <id>` directives among its prose when the schema enables body composition. Ordered `includes` and `opening_axioms` serve the existing Divine Alignment structure. Order comes from declarations in the parent.

## Keep evidence and prose editable

- Use `revelation`, `synthesis`, and `analogy` for the categories the author actually declared. A typed passage owns its full text. Keep quotations, interpretation, and audit notes together where they give context. Consolidate a synthesis when its parts develop the same claim. Sharing a citation alone is insufficient to establish that two claims are the same.
- Reuse a revelation ID for the same source and locator. Attach citations at the entity that uses them. Preserve uncertain attributions and audit flags from the source. Compiler validation establishes that references resolve and types match.
- In a mixed `passages` list, use inline `prose { … }` for connective text and typed references for reusable passages. The schema supplies the rendered block labels. Keep those labels out of passage bodies.

## Edit and verify

- Read the current source and relevant domain registry before migrating. Preserve authored wording, Markdown, and reading order unless the task calls for editorial changes. Record structural changes that affect headings, links, IDs, or output metadata.
- Edit `.vdl` here and regenerate Markdown with `vdl compile .`. Rendered Soul documents are published to the Voidlight documentation repository after compiling (copy `dist/soul/divine-alignment.md` and `dist/soul/voidlight-human-os.md` to their published names there; those are generated views, never edit them directly). Keep generated views under the output directory configured in `vdl.toml`.
- From the repository root, run `vdl validate .` and `vdl compile .` with a compiler that supports the current schema. Preview a reusable entity with `vdl compose . --root <full-id>`. Check the affected output for order, heading depth, prose fidelity, and expected citations. For a structural migration, compare the old and new renders and explain deliberate differences.

For a framework with imports and a body scaffold, read
[Human OS](human-os/framework.vdl). For typed evidence and a distinct axiom,
read [Divine Alignment](divine-alignment/framework.vdl) and
[the Axiom 0 passages](divine-alignment/passages/axiom-zero/dua-kelas-wujud.vdl).
