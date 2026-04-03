# Global Video Game Sales — Hypothesis Testing & Statistical Inference

## 1. Dataset Description & Research Question

### Dataset Description

The dataset used for this analysis is the **"Global Video Game Sales"** dataset sourced from Kaggle. It contains records of video games that have sold more than 100,000 copies. The data includes 11 variables (columns):

- `Rank`, `Name`, `Platform`, `Year`, `Genre`, `Publisher`
- `NA_Sales`, `EU_Sales`, `JP_Sales`, `Other_Sales`, `Global_Sales`

### Research Question

Based on previous observations of the **"Japan Anomaly"** — where the Japanese market shows distinct preferences compared to the global average — this project investigates the popularity of Role-Playing Games (RPGs).

> **Question:** Do Role-Playing Games (RPGs) represent a significantly higher proportion of market share in Japan compared to North America?

***

## 2. Hypotheses Formulation

To investigate the research question, we define the following parameters and hypotheses:

Let:
- **p_jp** = the proportion of total gaming sales of RPG games in Japan
- **p_na** = the proportion of total gaming sales of RPG games in North America

**Null Hypothesis (H₀):** p_jp = p_na
> There is no significant difference in the market share of RPGs between Japan and North America.

**Alternative Hypothesis (H₁):** p_jp > p_na
> The market share of RPGs is significantly higher in Japan than in North America.

***

## 3. Test Selection & Justification

**Selected test:** Two-Proportion Z-Test

**Justification:**

1. **Variable types:** The analysis involves one categorical variable (regions: Japan, North America) and the measurement of a proportion (sales of a specific genre against total sales).
2. **Independent samples:** The Z-test for proportions helps figure out if the difference between two proportions is actually meaningful or just random noise in the data. For this analysis, it's a good fit because we're trying to see if Japan's preference for RPGs is genuinely different from North America's — not just a coincidence in our sample.

***

## 4. Interpretation of Results

Based on the Python analysis performed, the following results were obtained:

| Metric | Value |
|---|---|
| Z-statistic | ≈ 54.48 |
| p-value | ≈ 0.00001 |
| Significance level (α) | 0.05 |

**Interpretation:**

1. **Comparison:** The calculated p-value (0.00001) is less than the standard significance level (α = 0.05).
2. **Decision:** Because the p-value is less than alpha, we **reject the Null Hypothesis (H₀)**.
3. **Context:** The results provide strong statistical evidence supporting the alternative hypothesis (H₁). Role-Playing Games make up a significantly larger share of Japan's gaming market compared to North America. The high Z-score indicates this is a strong difference, not a weak finding.

***

## 5. Conclusion & Limitations

### Conclusion

From this hypothesis test, the "Japan Anomaly" is statistically real. The preference for Role-Playing Games in Japan is not a random coincidence but a key feature of that market. This suggests that game publishers can't treat the global market as uniform — a game that succeeds in North America may fail in Japan if it doesn't match local genre preferences (specifically the high interest in RPGs).

### Limitations

- **Data age:** The dataset stops in 2017.
- **Genre definitions:** The "Role-Playing" category is wide. It groups together Western RPGs (like *The Elder Scrolls*) and Japanese RPGs (like *Final Fantasy*). These sub-genres target different demographics, and grouping them together might hide more specific differences.
- **Sample size sensitivity:** When dealing with sales data in the millions, "N" (sample size) is very large. In statistics, very large sample sizes can make even small, practically not meaningful differences appear "statistically significant" (resulting in small p-values).