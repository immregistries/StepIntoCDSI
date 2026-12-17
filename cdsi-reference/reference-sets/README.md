# Reference Sets

Reviewed bindings that pin together an exact Logic Specification version, Supporting Data release, and `cdsi-fits-tests` fixture set, so a FITS run can record one identifier instead of three separately-drifting version numbers (Phase 16 of `StepIntoCDSi-Specification-Reference-Module-Plan.md`).

```bash
python -m cdsi_reference_tools reference-set create --logic-spec 4.6 --supporting-data 4.66
python -m cdsi_reference_tools reference-set list
python -m cdsi_reference_tools reference-set validate --id <id>
python -m cdsi_reference_tools reference-set export --id <id>
```

Each `<id>.yaml` here records its own checksums (the Logic Specification source PDF's, the Supporting Data release's bundle, and the FITS fixture set's) rather than just bare version numbers - `validate` re-derives all three from the current state of the repository and reports drift. The id itself (`acip-<logic-spec>-sd-<supporting-data>-fits-<fixture-checksum-prefix>`) is derived from those checksums, not chosen by hand.

`export` writes the subset of fields `cdsi-fits-tests`' Java code needs as a plain JSON file checked into that module (`cdsi-fits-tests/src/test/resources/reference-set.json`) - a one-way, reviewed export, not a live cross-module read. `ReferenceSetVerifier` (in `cdsi-fits-tests`) re-checks the Supporting Data and FITS-fixture-set checksums against what's actually bundled and on the classpath before every FITS run, and fails clearly if either has drifted since the reference set was created. The Logic Specification binding is recorded for traceability but not verified at Java runtime - `cdsi-engine` carries no marker of which specification version its code implements, so there is no runtime artifact to check it against.

One active reference set exists: `acip-4.6-sd-4.66-fits-578aa4e4`, binding the current Logic Specification version (4.6), the latest Supporting Data release (4.66), and the 1161 FITS fixtures currently committed to `cdsi-fits-tests` (1160 from the plans in `cdsi-fits-tests/fits-plans.txt` - current CDSi plan `6a9a9730e4b0770d260eede8` (CDC test cases v4.47, Oct 2026), AIRA v3, AIRA Extra - plus the hand-built `sample/SAMPLE-001.json`). It replaced `acip-4.6-sd-4.66-fits-4f705ec9` on 2026-12-17, which had briefly bound 4.66 to the previous fixture set; that set (CDSi plan `6a2034b8e4b0766bb234ded7`, now HISTORICAL on FITS) was `acip-4.6-sd-4.65-fits-4f705ec9`'s, and its 2025-26 season expectations no longer match 4.66.
