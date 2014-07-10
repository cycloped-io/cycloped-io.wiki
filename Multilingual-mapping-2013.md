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