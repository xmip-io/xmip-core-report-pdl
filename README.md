# xmip-core-report-pdl

PDL, as the Regulation Quest probes it (ADR-0072, amendment 2026-12-08).
Patientdatalagen (SFS 2008:355), Sweden's Patient Data Act, with
Socialstyrelsen's HSLF-FS 2016:40 where PDL points to it: access granted by
need, logged and checked, a patient told who accessed their data, the wire
and a second factor, `xmip-core-report-safeguard`'s probe. The care provider
carries every duty; each requirement is named in English and cited in the
Swedish form. Moved here whole from `xmip-core-report` on 2026-12-09, its
tests with it.

| Item | What it is |
| --- | --- |
| `Pdl` | The `report::Regulation`, offered on every surface as `PDL`, its requirements in order |
| `AccessByNeed` | Access granted by need: a gap, a role granted for a node as a whole |
| `AccessLogged` | Access logged: a gap behind `[audit] storage`, no record naming the patient (open problem 452) |
| `AccessChecked` | Access checked systematically and repeatedly: the care provider's, over an audit a node reads no retention window for |
| `tests.rs` | Every state of every probe, and every word the regulation says held to ADR-0072 clause 8 (`report::fixture::held_to_its_words`) |

Each requirement, its citation and what its probe finds is tabled once, in
ADR-0072's amendment of 2026-12-08; the text read, and when, is in
`src/lib.rs`. A finding is evidence, a gap or not applicable, never a
verdict: whether an installation meets the regulation is its owner's legal
judgment.

`xmip-core-operate` composes it among the regulations every surface offers,
the Regulation Report's choices (`reports::regulations()`); nothing else
names it.

`architecture.toml` carries the maturity.

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
