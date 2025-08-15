# Dataset

**Source:** Jigsaw Toxic Comment Classification (Wikipedia talk pages)

**Volume:** 160K training samples, 64K test samples

**Target:** `moderation_label` = 1 if the comment is harmful (based on 6 toxicity types)

**Note:** ~10% of comments are flagged → requires class imbalance handling

---

## "Changed" Test Data

To test model robustness in real-world conditions:

- We modify test comments using techniques like synonym swaps or tone softening.
- Re-run predictions and capture metric changes.
- Monitor distribution drift and flag outliers using Evidently.

---

## Columns

- `id`
- `comment_text`
- `toxic`
- `severe_toxic`
- `obscene`
- `threat`
- `insult`
- `identity_hate`
- `moderation_label`

---

## Sample Data

| id               | comment_text                                                                              | toxic | severe_toxic | obscene | threat | insult | identity_hate | moderation_label |
| ---------------- | ----------------------------------------------------------------------------------------- | ----- | ------------ | ------- | ------ | ------ | ------------- | ---------------- |
| `0001ea8717f6de06` | `Thank you for understanding. I think very highly of you and would not revert without discussion.` | 0     | 0            | 0       | 0      | 0      | 0             | 0                |
| `000247e83dcc1211` | `:Dear god this site is horrible.`                                                        | 0     | 0            | 0       | 0      | 0      | 0             | 0                |
