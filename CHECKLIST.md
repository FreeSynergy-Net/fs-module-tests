# fs-module-tests checklist

What is left to complete this repo (English; public, no internal notes).

- [ ] 29.12. Second head: the generator that writes a suite into a marked test file (header line says it is generated; the header carries the digest of the database content) and the check that refuses a differing or hand-edited file; hand-written tests stay in their crates and are only referenced
- [ ] 29.12. The kind of a test (`test_kind`) is a key of a registry of test kinds (unit, integration, golden, security, ...): the registry object is not built; until then the field is text
- [ ] 29.12. `inputs` and `expected` of a row are value objects: shown as text until the value kinds are chosen
- [ ] 29.12. A case of kind `security` allows an AI actor Read at most: the sheet has no per-record ceiling word yet (every kind is `ai_access = "no"` meanwhile)
- [ ] 29.12. The result kind links the finding kind of the build module (`Finding`): the target kind exists when the finding object kind is built
- [ ] 29.12. Results are written by the run side only: the native or the machine actor that writes them is not built
- [ ] 29.12. German texts (`texts/de.mf2`): a translation card
