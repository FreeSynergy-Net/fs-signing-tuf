# Open work – fs-signing-tuf

Open items for this repo. Done = tick the line in the same commit that does the work.

- [ ] 21.12. Library fs-lib-tuf (now fs-signing-tuf) and tool fs-tool-tuf-publish (I-2b) · Library landed locally, branches pushed; open: CI, admin click, fast-forward and tag (started)
- [x] 23.12. Problems list of 0.1.0 · rollback protection across calls (state per source, `TufState`), test data without fixed expiry (generated at test time), copied tough test data removed; done on `unreviewed/signing-tuf-r1`
- [ ] 23.12. Replacing a root out of band · an explicit, person-only reset of that source's state, never automatic from a changed record (the kept root wins)
- [ ] 23.12. Typed place for the scratch directory · `Tuf::new` takes a plain path today; use the typed module data place once fs-trusted-path offers one
- [ ] 23.12. Move to the contract 0.9 line · MUST before the TAG and before the catalog-module swap, in the same wave as the module pin (else two SourceTrust traits)
- [ ] 23.12. Built-in root as data · where the root of a source comes from (the source record); the object takes it as `Option<Vec<u8>>`
- [ ] 23.12. Display for errors · `StateFault` has one; the refusals are the contract's `TrustRefusal`; check whether a typed error with Display is still wanted
- [ ] 23.12. `TufState` in the module's standard store · the real implementor (separate wave); until then only `MemoryState`
- [x] 28.12. The repository is `fs-signing-tuf` (user created it; history of fs-lib-tuf kept on this branch; the old repo `fs-lib-tuf` is deleted by the user later).
- [ ] 23.12. Catalog module swap · fs-module-catalog `trust_tuf.rs` deleted and `standard_trust` takes `fs_signing_tuf::Tuf` after 0.2.0 is tagged and indexed; security list row
- [ ] 23.12. More than 16 new roots since the last check lock the source · honest limit (README); option: believe 16 and continue at the next check, not built
- [x] 23.12. Fast-forward recovery (TUF 5.3.11) and the counted questions · done on `unreviewed/signing-tuf-r1`
- [ ] 21.12. Signed map directory · A signed directory lists region, hash, date and size; trust lies in the signed directory, not the source, so any source (peer, server, mirror, fork) may deliver

## Cards from the old central list (audit 23.12.2026; carried here again: the bundle aaea17ac never landed on the old repo)
- [x] Fix the library: rollback protection across calls (`TufState`), the built-in root as data (the object takes it as `Option<Vec<u8>>`), test data without the 2030 expiry (generated at test time), a Display for the errors, the copyright/URL line: all done in 0.2.0 on this branch; the open rest stands in the lines above.
- [ ] Before the catalog module takes this crate: the caller (module catalog / packages) keeps the last trusted state (a host record kind), and a rollback acceptance test lives in that module.
- [ ] Resource distribution steps R0 to R10 (measure extract sizes without cargo, keep nothing in `/tmp`): not a card of this crate; belongs to the release tool; to be dropped here when its owner has it.
- [ ] `target_info` avoiding a whole-file download and `policy.rs` to the delivery family: OBSOLETE for this crate (`read_target` is gone; the transport answers only from the gathered proofs); re-check the webseed and blob-transfer maturity at the delivery owner.
- [ ] Read from the source profile whether an expiry date is required (network: yes, local file: no) and add one clock for signature validity and freshness (card O3 of the signing contract).
