We have 6 methods of classification. For each one we created test set containing 600 samples. _Merged gold sets_ is a concatenation of all test sets. _Merged methods_ is classification based on all 6 methods without postprocessing.

Measures of choosing mid-level type:
* the most frequent
* the highest probability sum
* the lowest probability multiplication error

Types are sorted by measure and chosen these with maximum score. 

# Results of methods against its gold sets

## The most frequent

| Method                    | Precision | Recall     | F1          | Accuracy   |
| ------------------------- | --------- | ---------- | ----------- | ---------- |
| cc                        | 92.4      | 98.5       | 95.4        | 91.3       |
| cd                        | 94.6      | 98.9       | 96.7        | 93.7       |
| db                        | 95.6      | 98.6       | 97.1        | **94.3**       |
| di                        | 93.6      | 98.8       | 96.1        | **92.5**       |
| fs                        | 94.8      | 98.9       | 96.8        | 93.8       |
| lh                        | 93.3      | 95.2       | 94.3        | 89.5       |

## The highest probability sum

| Method                    | Precision | Recall     | F1          | Accuracy   |
| ------------------------- | --------- | ---------- | ----------- | ---------- |
| cc                        | 94.3      | 98.2       | 96.2        | **93.0**       |
| cd                        | 94.9      | 98.4       | 96.6        | 93.5       |
| db                        | 95.6      | 98.6       | 97.1        | **94.3**       |
| di                        | 93.7      | 98.4       | 96.0        | 92.3       |
| fs                        | 95.2      | 98.9       | 97.1        | **94.3**       |
| lh                        | 95.4      | 91.7       | 93.5        | 88.5       |


## The most frequent and then the highest probability sum

| Method                    | Precision | Recall     | F1          | Accuracy   |
| ------------------------- | --------- | ---------- | ----------- | ---------- |
| cc                        | 94.3      | 97.6       | 95.9        | 92.5       |
| cd                        | 94.9      | 98.6       | 96.7        | 93.7       |
| db                        | 95.6      | 98.6       | 97.1        | **94.3**       |
| di                        | 93.7      | 98.4       | 96.0        | 92.3       |
| fs                        | 95.1      | 98.8       | 96.9        | 94.0       |
| lh                        | 95.0      | 91.6       | 93.3        | 88.0       |


## The lowest probability multiplication error

| Method                    | Precision | Recall     | F1          | Accuracy   |
| ------------------------- | --------- | ---------- | ----------- | ---------- |
| cc                        | 94.3      | 98.0       | 96.1        | 92.8       |
| cd                        | 94.9      | 98.6       | 96.7        | 93.7       |
| db                        | 95.6      | 98.6       | 97.1        | **94.3**       |
| di                        | 93.7      | 98.4       | 96.0        | 92.3       |
| fs                        | 95.2      | 98.9       | 97.1        | **94.3**       |
| lh                        | 95.4      | 91.9       | 93.6        | **88.7**       |

# Results of methods against merged gold sets

## The most frequent
| Method                    | Precision | Recall     | F1          | Accuracy   | Coverage | F1' |
| ------------------------- | --------- | ---------- | ----------- | ---------- | -------- |-----|
| cc                        | 97.0      | 92.1       | 94.5        | 89.9       | 65.5 | 75.8    |
| cd                        | 97.8      | 93.4       | 95.6        | 91.7       | 60.0 | 72.5    |
| db                        | 98.8      | 90.8       | 94.6        | 90.1       | 84.7 | 87.3    |
| di                        | 93.9      | 98.0       | 95.9        | 92.2       | 18.0  | 30.0   |
| fs                        | 98.1      | 92.4       | 95.2        | 91.1       | 67.8 | 77.7    |
| lh                        | 98.0      | 88.5       | 93.0        | 87.5       | 94.4 | 90.8    |

| Method | total | coverage |  1 type assigned | more than 1 type assigned | no candidates |
| ------ | ------:|--------:| ---------------:| -------------------------:|-------------:|
| cc     |  2010611 | 49.2 | 1899905 | 110706 |  |
| cd     |  1806544 | 44.2 | 1780879 | 25665 |  |
| db     | 3017632 | 73.9 | 2969675 | 47765 | 192 |
| di     | 42666 | 1.0 | 40968 | 1612 | 86 |
| fs     | 2268581 | 55.5 | 2124439 | 144058 | 84 |
| lh     | 3424401 | 83.8 | 3118083 | 306126 | 192 |


### With genls to reference type

| Method                    | Precision | Recall     | F1          | Accuracy   | Coverage | F1' |
| ------------------------- | --------- | ---------- | ----------- | ---------- | -------- | ---- |
| cc                        | 96.5      | 94.4       | 95.4        | 91.4       | 65.0     | 76.0 |
| cd                        | 97.3      | 95.6       | 96.4        | 93.2       | 59.5     | 72.6 |
| db                        | 98.2      | 93.8       | 95.9        | 92.4       | 84.1     | 88.1 |
| di                        | 93.8      | 99.2       | 96.4        | 93.1       | 17.8     | 29.9 |
| fs                        | 97.7      | 96.3       | 97.0        | 94.3       | 67.3     | 78.6 |
| lh                        | 97.4      | 91.8       | 94.5        | 90.0       | 93.7     | 91.8 |

## The lowest probability multiplication error

| Method                    | Precision | Recall     | F1          | Accuracy   | Coverage | F1' |
| ------------------------- | --------- | ---------- | ----------- | ---------- | -------- |-----|
| cc                        | 97.7      | 91.8       | 94.7        | 90.2       | 65.0 |   75.6  |
| cd                        | 97.9      | 93.0       | 95.4        | 91.4       | 59.4 |   72.0  |
| db                        | 98.8      | 90.8       | 94.6        | 90.1       | 84.0 |   86.9  |
| di                        | 94.0      | 97.7       | 95.8        | 92.0       | 17.8  |  29.8  |
| fs                        | 98.3      | 92.5       | 95.3        | 91.3       | 67.2 |   77.4  |
| lh                        | 98.5      | 88.1       | 93.0        | 87.6       | 93.6 |   90.5  |

# Results of merged methods against merged gold sets

|                           | Precision | Recall     | F1          | Accuracy   |
| ------------------------- | --------- | ---------- | ----------- | ---------- |
| most frequent                | 96.8      | 93.3       | 95.0        | **90.8**       |
| highest probability sum                | 96.8      | 90.7       | 93.7        | 88.6       |
| most frequent and then the highest probability sum | 97.1      | 91.4       | 94.2        | 89.4       |
| lowest probability multiplication                | 95.9      | 77.2       | 85.5        | 75.6       |
| lowest probability multiplication error | 96.8      | 90.5       | 93.6        | 88.4       |
| maximum probability |  96.6      | 91.3       | 93.9        | 88.9       |

## With genls to reference type

|                           | Precision | Recall     | F1          | Accuracy   |
| ------------------------- | --------- | ---------- | ----------- | ---------- |
| most frequent             | 96.2      | 96.6       | 96.4        | 93.3       |
| maximum probability       | 96.0      | 94.7       | 95.4        | 91.4       |

## With genls to and from reference type (Thing is not excluded)

|                           | Precision | Recall     | F1          | Accuracy   |
| ------------------------- | --------- | ---------- | ----------- | ---------- |
| most frequent             | 96.0      | 98.4       | 97.2        | 94.7       |
| maximum probability       | 95.8      | 97.5       | 96.6        | 93.6       |

# Results of merged methods against test sets

## The most frequent

| Test set                  | Precision | Recall     | F1          | Accuracy   |
| ------------------------- | --------- | ---------- | ----------- | ---------- |
| cc                        | 97.8      | 98.0       | 97.9        | **96.2**       |
| cd                        | 97.7      | 96.1       | 96.9        | **94.2**       |
| db                        | 97.8      | 92.5       | 95.1        | 90.8       |
| di                        | 96.0      | 90.0       | 92.9        | 87.2       |
| fs                        | 96.5      | 93.3       | 94.9        | 90.5       |
| lh                        | 94.7      | 89.4       | 92.0        | 85.8       |

## The lowest probability multiplication error

| Test set                  | Precision | Recall     | F1          | Accuracy   |
| ------------------------- | --------- | ---------- | ----------- | ---------- |
| cc                        | 97.6      | 96.5       | 97.0        | 94.7       |
| cd                        | 97.5      | 95.1       | 96.2        | 93.0       |
| db                        | 95.8      | 92.0       | 93.9        | 88.5       |
| di                        | 97.5      | 83.8       | 90.1        | 82.8       |
| fs                        | 96.7      | 92.1       | 94.3        | 89.5       |
| lh                        | 96.0      | 83.7       | 89.4        | 82.0       |