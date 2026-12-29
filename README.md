# Network Intrusion Detection

Classifies network connections as normal traffic or one of nine attack types (such as DoS, Exploits and Reconnaissance). A security team could use a model like this to help sort alerts by attack type.

## Results

Models were compared with 3-fold cross-validation on the training data. Macro-F1 gives every class equal weight, so rare attacks count as much as common traffic.

| Model | Macro-F1 | Accuracy |
|---|---|---|
| **XGBoost** | **0.624** | **80.6%** |
| Random Forest | 0.579 | 78.7% |
| Support Vector Machine* | 0.479 | 70.3% |
| K-Nearest Neighbors* | 0.468 | 76.0% |
| Logistic Regression | 0.460 | 68.7% |

\* Trained on a 10,000-row sample because these models are slow on large data, so their scores are not directly comparable.

On the official test set, XGBoost scored **0.535 macro-F1 and 70.1% accuracy**. It flagged 99.1% of attacks, but also 35.3% of normal connections, which is too many for a security team to review.

### Reducing false alarms

I set a limit of 5% false alarms on held-out training data, then chose the version that caught the most attacks within it: lighter class weighting plus a stricter threshold for flagging a connection.

| Test set | Original model | With the 5% limit |
|---|---|---|
| Normal connections wrongly flagged | 35.3% | **18.5%** |
| Attacks flagged | **99.1%** | 96.2% |
| Macro-F1 | 0.535 | **0.547** |

- **False alarms nearly halved,** in exchange for missing 2.9 percentage points more attacks.
- **The limit did not fully carry over.** Test false alarms are 18.5%, not 5%, because normal traffic in the test set looks different from the training data. A real deployment would need its threshold set on that network's own traffic.
- **Most of the newly missed attacks are Fuzzers,** which look most like normal traffic: 75% are flagged, down from 95%. Every other attack type is still flagged at least 94% of the time.
- **Removing time-to-live columns did not help.** I suspected the model relied on them too heavily, but false alarms barely changed without them (18.3%).

![Attacks flagged at each false alarm rate](images/tradeoff.png)

### Telling attack types apart

The original model often mistakes DoS (15% recall) and Analysis (36%) for Backdoor:

![Confusion matrix](images/confusion_matrix.png)

## Approach

- **Official train/test split.** The dataset authors' own split is used instead of a random one. Models, settings and the threshold were chosen with training data only. The idea for the false alarm work did come from looking at test results, so those later test scores are slightly less independent.
- **No answer leakage.** The `label` column (normal or attack) is dropped because it gives away the target.
- **Duplicates removed from training.** 67,601 of the 175,341 training rows are exact copies. Left in, they could appear in both training and validation folds and inflate the scores. The test set is unchanged; 10.4% of its rows also appear in training, and the notebook reports the score without them.
- **Class weighting.** Rare attacks count for more during training, in every model that supports it. After removing duplicates, Worms has only 127 training rows.

## Run it

1. Download `UNSW_NB15_training-set.csv` and `UNSW_NB15_testing-set.csv` from the [UNSW-NB15 dataset page](https://research.unsw.edu.au/projects/unsw-nb15-dataset) and put them in `data/`.
2. Install the packages and open the notebook:

```bash
pip install -r requirements.txt
jupyter notebook network_intrusion_detection.ipynb
```

A full run takes about 8 minutes on a 12-thread CPU.

**Note:** in the copy used here, the two file names are swapped: the 175,341-row training set is in the file called `testing-set`. The notebook checks the row counts and stops if yours are the other way round. If so, swap `TRAIN_PATH` and `TEST_PATH`.

## Next steps

- Set the threshold on recent normal traffic from the network being protected
- Tune XGBoost's settings with cross-validation
- Try a two-stage model: first attack or normal, then the attack type
- Test the false alarm rate on real home network traffic

## Dataset citation

- Moustafa, N., & Slay, J. (2015). *UNSW-NB15: a comprehensive data set for network intrusion detection systems.* Military Communications and Information Systems Conference (MilCIS), IEEE.
- Moustafa, N., & Slay, J. (2016). *The evaluation of Network Anomaly Detection Systems: Statistical analysis of the UNSW-NB15 data set and the comparison with the KDD99 data set.* Information Security Journal: A Global Perspective.
