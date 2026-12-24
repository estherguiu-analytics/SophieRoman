# Oral_proprioception — project context

One study so far (Study1) and one published article:

> Román-Richon, S., Vila-Frigola, A., Nosàs-García, M., Velasco-Torrent, C., Sánchez-Molins,
> M. and Quercia, P. (2026). Effect of oral proprioceptive stimuli on auditory–visual
> integration. *Multisensory Research*. Published online 6 November 2026.
> DOI: 10.1163/22134808-bja10224

The PDF is in `01_audiovisual_integration/Manuscript/published/`. The sections below describe
Study1; its question folder is marked legacy. Does oral proprioceptive stimulation influence visual perception, and
can it modulate sound-induced changes in visual perceptual stability?

Co-authors include Agustí Vila-Frigola (whose TFG produced the data), Patrick Quercia (INSERM
UMR1093-CAPS, Dijon) and others. The article is Sophie's. Registered NCT07051460,
retrospectively; reported per STROBE. Esther's scope was the statistical critique only.

One question, `01_audiovisual_integration`. Its `ANALYSIS_PLAN.md` was written after the data
were collected, analysed and published, and was never agreed: nothing in it is
pre-specified. Its §10 is the deviations log. No review agents were run.

## Measurement

The **Vertical Maddox Test (VM)**: a Maddox lens (17 biconvex cylinders) in front of the left
eye dissociates binocular vision vertically, so that eye sees a red horizontal line and the
other a white light spot. Twelve drawings flank the spot at 4 m. When part of the line
disappears, the participant names the drawings it disappeared in front of. That absence is a
**visual pseudo-scotoma (VS)**: functional, not lesional. The proposed pathway is trigeminal
convergence of extraocular and periodontal or orofacial afferents.

⚠️ The VM does not measure multisensory integration. It creates conditions under which visual
spatial representation is unusually sensitive.

## Design

Four phases, fixed order, never randomised. Within phases 3 and 4, COS before DS.

| Phase | Condition | Recorded as |
|---|---|---|
| 1 | no stimuli (screening, enters no comparison) | not in the data file |
| 2 | sound alone (500 Hz, 500 ms, 50 dB, bilateral, 1 s apart) | `E1` |
| 3 | sound + each of 11 oral stimuli | `E2`–`E12` |
| 4 | each of the same 11 oral stimuli, no sound | `E13`–`E23` |

The seven structural limitations of this design are in `ANALYSIS_PLAN.md` §2a; later ones are
listed there too.

**Regulador / perturbador** (per participant and sound + oral condition, against their own
`E1`): `regulador` = VS under `E1`, none of the 12 drawings under sound + oral;
`perturbador` = none under `E1`, at least one under sound + oral; otherwise
`no clasificado`. The two have disjoint denominators and must never be summed.

## Settled decisions

- Each study's raw data has its own subfolder of `data/raw/`. `data/raw/study1/` holds the Excel and the Spanish recount document. Both are client source
  material and are not edited. The recount was not filed in `admin/`, which would separate it
  from the data it recounts.
- The baseline 0/38 is a fact confirmed by Esther (2026-08-17), not a data column.
- The question folder is named after the claim, not after the instrument.
- Reconciliation of published counts came before any inference (agreed 2026-08-10).

## Position when work stopped

Numbers below are not repeated here: see `ANALYSIS_PLAN.md` and `Manuscript/MANUSCRIPT.md`.
Where those two differ from the plan's §10, the later §10 row holds. Item numbers are kept
because two scripts cite them (3 and 8).

3. ⚠️ **`E1` was measured once**, so response instability cannot be separated from the
   elimination endpoint. No repeated-measures data exists.
5. Target journal not recorded, so its AI-disclosure policy was not checked.
6. The reviewer letter on disk is incomplete (starts at point 2).
7. Whether there were other reviewers is unknown.
8. COS–DS concordance reproduces (5/3/3). The "spatial concordance" figures are not in the
   draft; the `manuscript` column of `reconciliation.csv` is unverified, and the submitted
   version is not on disk.
9. `perturbador` is description only, not evidence that oral stimulation disrupts vision.
10. The paired contrasts are uninformative: wide intervals crossing zero. That is not
    evidence of no effect.
11. Cochran's Q and the sound-vs-OPS McNemar were withdrawn from the manuscript and the reply
    (2026-08-19), although the script still computes them. An inconsistency over DS vs COS
    (in the reply, marked omitted from the manuscript, but declared in Methods) was flagged
    and not resolved on the record.
12. Text corrections raised for the revision: percentages given of 38 but described as of 34;
    elimination printed against 38 instead of the 23 at risk; "OPS" naming two phases.

Also left as they are:

- The two by-participant figures (`outputs/figures/vs_*_by_participant*`), both used in the
  2026-09-11 version of the manuscript, have no script that produces them.
- That version ("Versión 3") is in `Manuscript/revisions/`; `MANUSCRIPT.md` does not list it.
- No script writes `outputs/numbers/`.
