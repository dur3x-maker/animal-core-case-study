# Results and evidence boundaries

Results refer to one personal production workflow, checked on 28 November 2026.

The input was approximately 77 minutes long. The final delivery set contains 35 releases: three initial releases, including corrected acceptance versions, plus 32 newly assembled batch releases. The latter contain 174 selected scenes.

All 35 current files match the recorded SHA-256 values and technical records. Each of the 32 new releases has a successful complete-decoding record before local delivery. A matching hash establishes that the delivered bytes match the checked artifact; it does not establish editorial quality.

| Measure | Value | What it does not establish |
|---|---:|---|
| Final MP4 files | 35 | 35 new files after the trial set |
| New batch releases | 32 | Separate independent experiments |
| Scenes in the new batch | 174 | Independently labelled evaluation examples |
| Current hashes matching technical records | 35/35 | Music-detection accuracy or visual correctness of every frame |
| New releases with full-decode success records | 32/32 | Fault tolerance under arbitrary failures |
| Duration range | 36.2–51.7 s | A strict 40–50-second guarantee |
| Median duration | 43.2 s | Processing latency |

The audio model was pretrained. No training or fine-tuning was performed for this project. The work did not establish precision, recall, F1, a labelled independent holdout, a general-purpose music-removal capability, or an end-to-end speedup.

Private source records support the aggregate figures. Raw records are withheld because they contain local paths, detailed edit plans and internal processing decisions.
