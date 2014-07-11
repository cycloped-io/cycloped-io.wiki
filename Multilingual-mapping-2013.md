## Category mapping - local support

`categories_disambiguated_{X}_3.csv`

| languages | precision | recall | F1 |
|-----------|----------:|-------:|---:|
| en | 94.9% | 80.1% | 86.8% |
| en+nl | 94.6% | 80.7% | 87.1% |
| en+nl+de | 94.6% | 81.1% | 87.3% |
| en+nl+de+sv | 94.5% | 81.3% | 87.4% |
| en+nl+de+sv+fr | 94.5% | 81.3% | 87.4% |
| en+nl+de+sv+fr+it | 94.4% | 81.4% | 87.4% |
| en+nl+de+sv+fr+it+es | 94.4% | 81.4% | 87.4% |
| en+nl+de+sv+fr+it+es+ru | 94.4% | 81.4% | 87.4% |
| en+nl+de+sv+fr+it+es+ru+pl | 94.4% | 81.4% | 87.4% |

## Genus proximum mapping - local support

Sv Wikipedia causes decrease of metrics because 8 articles get wrong mapping to `County-State-Geopolitical` (should be `County`).

### `categories_disambiguated_{X}_2.csv`

| languages | precision | recall | F1 | Coverage |
|-----------|----------:|-------:|---:| ---:|
| en | 97.9% | 32.4% | 48.7% | 40.9% |
| en+nl | 97.9% | 32.1% | 48.4% | 41.8% |
| en+nl+de | 97.9% | 32.8% | 49.1% | 43.4% |
| en+nl+de+sv | 97.8% | 31.1% | 47.2% | 43.7% |
| en+nl+de+sv+fr | 97.8% | 30.8% | 46.9% | 44.0% |
| en+nl+de+sv+fr+it | 97.8% | 31.0% | 47.0% | 44.5% |
| en+nl+de+sv+fr+it+es | 97.9% | 31.1% | 47.2% | 45.1% |
| en+nl+de+sv+fr+it+es+ru | 97.9% | 31.4% | 47.6% | 45.8% |
| en+nl+de+sv+fr+it+es+ru+pl | 97.9% | 31.4% | 47.6% | 45.9% |

### `categories_disambiguated_{X}_2.csv` (fixed singularize)

| languages | precision | recall | F1 | Coverage |
|-----------|----------:|-------:|---:| ---:|
| en | 97.3% | 28.5% | 44.0% | 38.7% |
| en+nl | 97.4% | 28.8% | 44.5% | 39.8% |
| en+nl+de | 97.6% | 30.3% | 46.2% | 41.5% |
| en+nl+de+sv | 97.6% | 29.2% | 45.0% | 43.1% |
| en+nl+de+sv+fr | 97.6% | 28.9% | 44.6% | 43.4% |
| en+nl+de+sv+fr+it | 97.7% | 29.0% | 44.7% | 44.1% |
| en+nl+de+sv+fr+it+es | 97.7% | 29.1% | 44.9% | 44.6% |
| en+nl+de+sv+fr+it+es+ru | 97.8% | 29.5% | 45.4% | 45.6% |
| en+nl+de+sv+fr+it+es+ru+pl | 97.8% | 29.5% | 45.4% | 45.7% |

### removed filtering support and fixed reference file

0

Coverage: 491/930 52.8%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.958 |      0.965 |       0.951 |
| Recall                    |   0.379 |      0.837 |       0.782 |
| F1                        |   0.543 |      0.897 |       0.858 |
| Article-wise precision    |   0.956 |      0.961 |       0.949 |
| Article-wise recall       |   0.376 |      0.830 |       0.785 |
| Article-wise F1           |   0.540 |      0.891 |       0.859 |
 95.8 & 96.5 & 95.1 & 37.9 & 83.7 & 78.2 & 54.3 & 89.7 & 85.8 &
Tipalo P/R/F: | 83.7 |  43.8 |  57.5 |
1

Coverage: 506/930 54.4%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.961 |      0.967 |       0.955 |
| Recall                    |   0.391 |      0.835 |       0.782 |
| F1                        |   0.556 |      0.896 |       0.860 |
| Article-wise precision    |   0.959 |      0.963 |       0.953 |
| Article-wise recall       |   0.388 |      0.831 |       0.788 |
| Article-wise F1           |   0.553 |      0.892 |       0.863 |
 96.1 & 96.7 & 95.5 & 39.1 & 83.5 & 78.2 & 55.6 & 89.6 & 86.0 &
Tipalo P/R/F: | 83.5 |  45.2 |  58.7 |
2

Coverage: 516/930 55.5%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.963 |      0.969 |       0.958 |
| Recall                    |   0.407 |      0.837 |       0.786 |
| F1                        |   0.572 |      0.898 |       0.863 |
| Article-wise precision    |   0.961 |      0.965 |       0.955 |
| Article-wise recall       |   0.399 |      0.831 |       0.790 |
| Article-wise F1           |   0.564 |      0.893 |       0.865 |
 96.3 & 96.9 & 95.8 & 40.7 & 83.7 & 78.6 & 57.2 & 89.8 & 86.3 &
Tipalo P/R/F: | 83.7 |  46.1 |  59.5 |
3

Coverage: 528/930 56.8%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.965 |      0.971 |       0.959 |
| Recall                    |   0.407 |      0.843 |       0.788 |
| F1                        |   0.572 |      0.902 |       0.865 |
| Article-wise precision    |   0.962 |      0.967 |       0.956 |
| Article-wise recall       |   0.395 |      0.838 |       0.792 |
| Article-wise F1           |   0.560 |      0.898 |       0.866 |
 96.5 & 97.1 & 95.9 & 40.7 & 84.3 & 78.8 & 57.2 & 90.2 & 86.5 &
Tipalo P/R/F: | 84.3 |  47.5 |  60.8 |
4

Coverage: 531/930 57.1%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.966 |      0.972 |       0.960 |
| Recall                    |   0.412 |      0.839 |       0.785 |
| F1                        |   0.577 |      0.901 |       0.864 |
| Article-wise precision    |   0.963 |      0.967 |       0.957 |
| Article-wise recall       |   0.397 |      0.835 |       0.790 |
| Article-wise F1           |   0.562 |      0.896 |       0.866 |
 96.6 & 97.2 & 96.0 & 41.2 & 83.9 & 78.5 & 57.7 & 90.1 & 86.4 &
Tipalo P/R/F: | 83.9 |  47.7 |  60.8 |
5

Coverage: 535/930 57.5%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.966 |      0.972 |       0.960 |
| Recall                    |   0.411 |      0.839 |       0.785 |
| F1                        |   0.576 |      0.901 |       0.864 |
| Article-wise precision    |   0.963 |      0.967 |       0.957 |
| Article-wise recall       |   0.396 |      0.835 |       0.790 |
| Article-wise F1           |   0.561 |      0.896 |       0.866 |
 96.6 & 97.2 & 96.0 & 41.1 & 83.9 & 78.5 & 57.6 & 90.1 & 86.4 &
Tipalo P/R/F: | 83.9 |  48.1 |  61.1 |
6

Coverage: 540/930 58.1%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.960 |      0.968 |       0.955 |
| Recall                    |   0.410 |      0.836 |       0.781 |
| F1                        |   0.574 |      0.897 |       0.859 |
| Article-wise precision    |   0.957 |      0.963 |       0.951 |
| Article-wise recall       |   0.395 |      0.832 |       0.786 |
| Article-wise F1           |   0.559 |      0.893 |       0.861 |
 96.0 & 96.8 & 95.5 & 41.0 & 83.6 & 78.1 & 57.4 & 89.7 & 85.9 &
Tipalo P/R/F: | 83.6 |  48.3 |  61.2 |
7

Coverage: 544/930 58.5%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.960 |      0.968 |       0.955 |
| Recall                    |   0.410 |      0.837 |       0.782 |
| F1                        |   0.575 |      0.898 |       0.860 |
| Article-wise precision    |   0.957 |      0.963 |       0.951 |
| Article-wise recall       |   0.396 |      0.833 |       0.787 |
| Article-wise F1           |   0.560 |      0.893 |       0.861 |
 96.0 & 96.8 & 95.5 & 41.0 & 83.7 & 78.2 & 57.5 & 89.8 & 86.0 &
Tipalo P/R/F: | 83.7 |  48.7 |  61.6 |
8

Coverage: 545/930 58.6%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.960 |      0.968 |       0.955 |
| Recall                    |   0.410 |      0.837 |       0.782 |
| F1                        |   0.575 |      0.898 |       0.860 |
| Article-wise precision    |   0.957 |      0.963 |       0.951 |
| Article-wise recall       |   0.396 |      0.833 |       0.787 |
| Article-wise F1           |   0.560 |      0.893 |       0.861 |
 96.0 & 96.8 & 95.5 & 41.0 & 83.7 & 78.2 & 57.5 & 89.8 & 86.0 &
Tipalo P/R/F: | 83.7 |  48.8 |  61.6 |