# Oral_proprioception — codes and missing values

Only what the client's workbook does not say. Derived by inspection, 2026-08-10 to 08-17.
The data are the Excel file in `data/raw/`, sheet `Datos` (row 1 a merged group header, row 2
the column names, then 38 participants).

## Raw files (`data/raw/`)

| File | Added for | Used by |
|---|---|---|
| `01_tfg_agusti_yolanda.xlsx` (received as `EXCEL TFG AGUSTÍ PARA YOLANDA.xlsx`) | 01 | 01 |
| `01_resultados_yolanda.docx` (received as `RESULTADOS YOLANDA. TFG Agustí.docx`) | 01 | 01 |

## Columns

| Column | Meaning |
|---|---|
| `Código de Participante` | Participant key, 1 to 54, not contiguous (54 screened, 38 eligible). Use this, not the row index |
| `SEXO` | 1 = male, 2 = female |
| `EDAD` | Age in years |
| `IM<1-12> E<1-23>` | 276 binary columns. **1 = VS present, 0 = VS absent**, one per drawing per stimulus |

## Stimulus codes

`E1` is sound alone. `E2`–`E12` are the oral stimuli with sound; `E13`–`E23` the same eleven
without sound, in the same order.

| With sound | Without | Stimulus | Type |
|---|---|---|---|
| `E2` | `E13` | M1: tongue tip behind upper incisors | COS |
| `E3` | `E14` | M2: lips pressed together | COS |
| `E4` | `E15` | M3: tongue tip behind lower incisors | COS |
| `E5` | `E16` | 11V: buccal pressure, tooth 1.1 | DS |
| `E6` | `E17` | 21V: buccal pressure, tooth 2.1 | DS |
| `E7` | `E18` | 31V: buccal pressure, tooth 3.1 | DS |
| `E8` | `E19` | 41V: buccal pressure, tooth 4.1 | DS |
| `E9` | `E20` | 11P: palatal traction, tooth 1.1 | DS |
| `E10` | `E21` | 21P: palatal traction, tooth 2.1 | DS |
| `E11` | `E22` | 31L: lingual traction, tooth 3.1 | DS |
| `E12` | `E23` | 41L: lingual traction, tooth 4.1 | DS |

COS = Combined Oral Stimuli, performed by the participant. DS = Dental Stimuli, applied by the
operator with a calibrated 0.2 N periodontal probe. Tooth numbers are FDI.

Anatomical equivalences tested by the paper (Fig. 2): M1 ↔ 11P/21P; M2 ↔ 11V/21V/31V/41V;
M3 ↔ 31L/41L.

## Drawing codes

`IM1` bell, `IM2` skull, `IM3` up arrows, `IM4` cross, `IM5` plane, `IM6` smiling face,
`IM7` left arrow, `IM8` scissors, `IM9` square, `IM10` flag, `IM11` hand, `IM12` sad face.
Their positions along the row are not recorded.

## Missing values

- **There is no baseline (no-stimulus) column.** Esther confirmed on 2026-08-17 that no
  participant showed a VS on any drawing at baseline (0/38). This is a stated fact,
  deliberately not written into any dataset. It rules out a pre-existing VS, not response
  instability.
- `E1` appears once; the sound-only condition was never repeated.

## Vocabulary

EV = VS (visual pseudo-scotoma). EO = OPS (oral proprioceptive stimuli). EOC = COS.
ED = DS. IM = drawing.
