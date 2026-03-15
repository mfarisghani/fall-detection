# LOSO Cross-Validation — Annotation 1 (Fall / Near Fall / ADL)

## Summary Per Fold

| Fold | Train Subjects | Precision | Recall | F1-score | Best Params |
|------|---------------|-----------|--------|----------|-------------|
| Fold 1 (S1) | S[2, 3, 4] | 0.9067 | 0.9284 | 0.9131 | {'criterion': 'entropy', 'max_depth': 6, 'max_features': None, 'min_samples_leaf': 5, 'min_samples_split': 18} |
| Fold 2 (S2) | S[1, 3, 4] | 0.8614 | 0.8706 | 0.8642 | {'criterion': 'gini', 'max_depth': 5, 'max_features': None, 'min_samples_leaf': 6, 'min_samples_split': 16} |
| Fold 3 (S3) | S[1, 2, 4] | 0.9101 | 0.8862 | 0.8972 | {'criterion': 'entropy', 'max_depth': 8, 'max_features': 'sqrt', 'min_samples_leaf': 9, 'min_samples_split': 2} |
| Fold 4 (S4) | S[1, 2, 3] | 0.9120 | 0.9385 | 0.9238 | {'criterion': 'gini', 'max_depth': 5, 'max_features': None, 'min_samples_leaf': 9, 'min_samples_split': 2} |
| **RATA-RATA** | - | **0.8976** | **0.9059** | **0.8996** | - |

## Classification Report Per Fold

### Fold 1 — Test: Subject 1

```
              precision    recall  f1-score   support

         ADL       0.94      0.99      0.96       378
        Fall       0.88      0.50      0.64        30
   Near Fall       0.00      0.00      0.00        11

    accuracy                           0.93       419
   macro avg       0.61      0.50      0.53       419
weighted avg       0.91      0.93      0.91       419

```

### Fold 2 — Test: Subject 2

```
              precision    recall  f1-score   support

         ADL       0.93      0.92      0.93       352
        Fall       0.40      0.62      0.49        29
   Near Fall       0.00      0.00      0.00        13

    accuracy                           0.87       394
   macro avg       0.44      0.51      0.47       394
weighted avg       0.86      0.87      0.86       394

```

### Fold 3 — Test: Subject 3

```
              precision    recall  f1-score   support

         ADL       0.95      0.93      0.94       350
        Fall       0.60      0.45      0.51        20
   Near Fall       0.05      0.12      0.07         8

    accuracy                           0.89       378
   macro avg       0.53      0.50      0.51       378
weighted avg       0.91      0.89      0.90       378

```

### Fold 4 — Test: Subject 4

```
              precision    recall  f1-score   support

         ADL       0.95      0.99      0.97       343
        Fall       0.62      0.43      0.51        23
   Near Fall       0.00      0.00      0.00         8

    accuracy                           0.94       374
   macro avg       0.53      0.48      0.50       374
weighted avg       0.91      0.94      0.92       374

```

---

# LOSO Cross-Validation — Annotation 2 (Detail Activities)

## Summary Per Fold

| Fold | Train Subjects | Precision | Recall | F1-score | Best Params |
|------|---------------|-----------|--------|----------|-------------|
| Fold 1 (S1) | S[2, 3, 4] | 0.4411 | 0.4535 | 0.4275 | {'criterion': 'entropy', 'max_depth': 12, 'max_features': None, 'min_samples_leaf': 3, 'min_samples_split': 10} |
| Fold 2 (S2) | S[1, 3, 4] | 0.4390 | 0.4772 | 0.4372 | {'criterion': 'entropy', 'max_depth': 7, 'max_features': None, 'min_samples_leaf': 1, 'min_samples_split': 2} |
| Fold 3 (S3) | S[1, 2, 4] | 0.5691 | 0.5529 | 0.5315 | {'criterion': 'entropy', 'max_depth': 6, 'max_features': 'sqrt', 'min_samples_leaf': 8, 'min_samples_split': 18} |
| Fold 4 (S4) | S[1, 2, 3] | 0.4225 | 0.5749 | 0.4815 | {'criterion': 'entropy', 'max_depth': 5, 'max_features': None, 'min_samples_leaf': 3, 'min_samples_split': 10} |
| **RATA-RATA** | - | **0.4679** | **0.5146** | **0.4694** | - |

## Classification Report Per Fold

### Fold 1 — Test: Subject 1

```
                        precision    recall  f1-score   support

Unspecified activities       0.52      0.68      0.59       196
              Standing       0.15      0.16      0.15        19
          Fall forward       0.00      0.00      0.00         7
                 Lying       0.80      0.55      0.65        58
      Sitting on a bed       0.00      0.00      0.00        39
    Sitting on a chair       0.32      0.23      0.27        35
         Fall backward       0.14      0.25      0.18         4
             Near fall       0.00      0.00      0.00        11
               Walking       0.22      0.39      0.28        18
             Crouching       1.00      0.23      0.38        13
            Fall right       1.00      0.25      0.40         4
             Fall left       0.00      0.00      0.00         3
     Real fall forward       0.00      0.00      0.00         8
    Real fall backward       0.17      0.25      0.20         4

              accuracy                           0.45       419
             macro avg       0.31      0.21      0.22       419
          weighted avg       0.44      0.45      0.43       419

```

### Fold 2 — Test: Subject 2

```
                        precision    recall  f1-score   support

Unspecified activities       0.56      0.76      0.64       188
              Standing       0.00      0.00      0.00        15
          Fall forward       0.21      0.60      0.32         5
                 Lying       0.67      0.41      0.51        59
      Sitting on a bed       0.00      0.00      0.00        27
    Sitting on a chair       0.21      0.21      0.21        29
         Fall backward       0.10      0.50      0.17         2
             Near fall       0.00      0.00      0.00        13
               Walking       0.33      0.06      0.10        17
             Crouching       0.54      0.41      0.47        17
            Fall right       0.00      0.00      0.00         3
             Fall left       0.25      0.20      0.22         5
     Real fall forward       0.33      0.12      0.18         8
    Real fall backward       0.50      0.17      0.25         6

              accuracy                           0.48       394
             macro avg       0.26      0.25      0.22       394
          weighted avg       0.44      0.48      0.44       394

```

### Fold 3 — Test: Subject 3

```
                        precision    recall  f1-score   support

Unspecified activities       0.72      0.65      0.69       179
              Standing       0.00      0.00      0.00        17
          Fall forward       0.25      0.20      0.22         5
                 Lying       0.68      0.92      0.78        63
      Sitting on a bed       0.60      0.08      0.14        37
    Sitting on a chair       0.18      0.37      0.24        27
         Fall backward       0.00      0.00      0.00         3
             Near fall       0.00      0.00      0.00         8
               Walking       0.29      0.38      0.33        13
             Crouching       0.56      1.00      0.72        14
            Fall right       1.00      0.33      0.50         3
             Fall left       0.00      0.00      0.00         3
     Real fall forward       0.00      0.00      0.00         4
    Real fall backward       0.00      0.00      0.00         2

              accuracy                           0.55       378
             macro avg       0.31      0.28      0.26       378
          weighted avg       0.57      0.55      0.53       378

```

### Fold 4 — Test: Subject 4

```
                        precision    recall  f1-score   support

Unspecified activities       0.55      0.84      0.67       172
              Standing       0.00      0.00      0.00        17
          Fall forward       0.50      0.17      0.25         6
                 Lying       0.67      0.78      0.72        58
      Sitting on a bed       0.00      0.00      0.00        33
    Sitting on a chair       0.00      0.00      0.00        34
         Fall backward       0.00      0.00      0.00         3
             Near fall       0.00      0.00      0.00         8
               Walking       0.35      0.43      0.39        14
             Crouching       0.75      1.00      0.86        15
            Fall right       1.00      0.50      0.67         2
             Fall left       0.00      0.00      0.00         3
     Real fall forward       0.00      0.00      0.00         5
    Real fall backward       0.67      0.50      0.57         4

              accuracy                           0.57       374
             macro avg       0.32      0.30      0.29       374
          weighted avg       0.42      0.57      0.48       374

```