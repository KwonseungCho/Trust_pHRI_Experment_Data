# Data for personalized trust prediction during post-stroke exoskeleton walking

Data version: 2026-11-05. Documentation revision: 2026-11-13. The 12 CSV files are unchanged from the verified published version [69bc588](https://github.com/KwonseungCho/Trust-pHRI-Experment-Data/tree/69bc5883e70669360b3eec8a949b735049a72a31). This documentation revision updates the README and manifest only. The files correspond to the revised manuscript. Analysis code is excluded from this package and is available from the corresponding author on reasonable request.

## Units of analysis

- Seven participants provided 75 repeated questionnaire administrations. These are repeated measurements, not 75 independent participants.
- The retained signal export initially comprised 73 observations linked to 57 responses. Three S02 observations were excluded because eligible Zero-Torque observations were unavailable for the Delta input.
- Final prediction evaluation comprises 70 signal observations linked to 54 responses from six participants. Multiple signal observations may share one questionnaire response. Response-level evaluation averages eligible predictions within each response.
- `normal` is the source code for Zero-Torque/passive robot wearing. It does not denote healthy participants or the No-Brace condition.

## Contents and processing stage

| File | Content |
| --- | --- |
| questionnaire_scored_items_75.csv | 75 administrations, 18 already direction-aligned items, original repeated fatigue, chronological response order and prediction inclusion |
| questionnaire_scores_75.csv | Six scored groups on 0-100; direct trust plus five experience categories |
| preinteraction_items_7.csv | Original Q1-Q9 responses from seven participants |
| observation_response_linkage_73.csv | Retained observation-to-response mapping before final S02 exclusion, with final inclusion flag |
| signal_features_raw_70.csv | 264 processed features per observation before Delta; not sensor waveforms |
| signal_features_delta_70.csv | Same 264 features, with delta_ prefix, after the study's Zero-Torque-relative transformation |
| response_predictions_54.csv | Stored response predictions for each reported model/representation/baseline combination; 54 responses per combination, 864 rows total |
| classification_summary.csv | 16 reported comparison rows calculated from the stored classifications |
| personalization_settings_6.csv | Initial coefficients, fixed penalty and both classification baselines |
| fitted_coefficients_54.csv | Main five-category PCA-Delta calibration parameters for each held-out response; common to both baselines |
| feature_dictionary_264.csv | Feature identifiers, families and transformation stage |
| data_dictionary.csv | Column definitions and verified scales |

## Questionnaire scoring

The item columns in `questionnaire_scored_items_75.csv` are already direction-aligned. In each group the third item was reverse scored as `6 - original response`. Do not reverse it again. The three-item sum is an integer from 3 to 15; the score is `(sum - 3) * 100 / 12`. The possible values are separated by 8.333... points. The item values in this file are scored questionnaire responses, not an unprocessed transcription.

Category identifiers preserve the computation records: `ability` = assistance quality; `safety` = safety/control; `comfort` = psychological ease; `wearability` = wearing experience; `transparency` = understanding/predictability. `trust` comprises the three direct trust items and is the prediction outcome.

Pre-interaction Q3 asks fatigue only (0-10). For the exploratory Trust-and-state baseline, B1, B2 and B9 are `25*(Q-1)` and B3 is `10*(10-Q3)`. The state-derived penalty uses the original Q3 direction in its negativity score. Baseline transformation and penalty computation are distinct. Specifically, S_neg=(5-Q1)/4+(5-Q2)/4+Q3/10 and lambda=0.1/(1+0.5*S_neg). The initial coefficients are proportional to [Q8, (Q5+Q6)/2, 3, Q4, Q7] in the order assistance, safety/control, ease, wearing, understanding, then normalized to sum to one.

Delta values subtract the participant-specific Zero-Torque mean, excluding the evaluated observation itself when it belongs to that reference condition. This signal reference removes the passive-wearing offset and is distinct from the questionnaire-based classification baseline.

## Evaluation and interpretation

Layer 1 excludes the evaluated participant. Layer 2 excludes the evaluated response and every signal observation linked to it, and calibrates with the participant's other responses. Calibration is offline and can include earlier and later responses. The main state-derived penalty is fixed before choosing a classification baseline. The two baselines classify the same continuous predictions.

Class 0 is below baseline minus 10; class 1 includes both boundary values; class 2 is above baseline plus 10. The stored classes preserve the analysis implementation's floating-point boundary tolerance. For Trust-only, these classes correspond to decreased, no clear change, and increased trust relative to the pre-interaction trust item. For Trust-and-state, they denote below, near, and above the composite baseline.

`five_category` is the complete two-layer personalized model. The participant-mean comparator predicts the average of that participant's other response scores. The majority-class comparator uses the most frequent training-response class and has no continuous predicted score; its predicted_trust_score cells are intentionally empty. The three_category comparison retains assistance quality, psychological ease, and understanding/predictability and refits Layer 2 with renormalized retained priors. `direct_trust` predicts trust directly from signals followed by personal calibration. Model names in CSV files match the stored analysis records.

For PCA-Delta under Trust-only the main model classified 47/54 responses correctly (87.04% Accuracy, 86.21% Balanced Accuracy, 83.41% Macro-F1), compared with 45/54 for the participant mean. Under Trust-and-state the same main predictions yielded 50/54 correct classifications, compared with 49/54 for the mean. The baseline change altered 29/54 reported-score class labels.

## Relationship to the earlier repository export

Earlier files such as the 73-row `survey_data.csv` reflected an observation-level export, older scoring, and category terminology. The earlier `data` directory was removed in repository commit [05710af](https://github.com/KwonseungCho/Trust-pHRI-Experment-Data/commit/05710af); those exports remain accessible through the commit history and should not be used as current response-level targets. The current CSV version is fixed by the commit link above. This package distinguishes all 75 administrations, the 73-observation pre-exclusion linkage, and the final 70-observation/54-response prediction sample. The final three-item scoring is defined above. Feature columns use the harmonized EMG identifiers in the final analysis.

## Sharing scope

These files contain pseudonymous study IDs, questionnaire scores, processed signal features and derived prediction results. They exclude participant names, contact details, clinical records, photographs, raw continuous recordings and analysis code. Analysis code is available from the corresponding author on reasonable request. The existing participant-consent and institutional sharing scope still applies; this documentation update does not expand it. No license file was present in the verified repository version, and this package does not add a license or grant additional reuse permissions.

Detailed feature names are retained from the final extraction pipeline. Physical units not independently documented by the source metadata are not inferred; use the stored feature scales and the processing description in the manuscript.


## Recalculation and reproducibility

The stored response predictions and class labels support recalculation of the reported classification metrics, including the 16 comparison rows in `classification_summary.csv`. This package does not include executable training or analysis code, raw sensor waveforms, or the complete computational environment; it therefore does not provide an end-to-end rerun of model fitting. The manuscript describes scoring, linkage, held-out evaluation, and model settings.
