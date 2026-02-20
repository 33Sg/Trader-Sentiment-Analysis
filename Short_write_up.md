#  **Executive Summary** 

**Title:** Trader Behavior vs Market Sentiment Analysis – Hyperliquid

**Objective:**  
 To analyze how Bitcoin market sentiment (Fear/Greed) affects trader behavior and performance on Hyperliquid, and to generate actionable trading strategy insights.

---

### **Data Preparation**

* Loaded 2 datasets: Fear/Greed sentiment (Date, Classification) and Historical Trader Data (account, symbol, trade info, closedPnL, leverage).

* Cleaned data: removed duplicates, handled missing values, converted timestamps, merged datasets on daily level.

* Engineered key metrics:

  * Daily PnL per trader

  * Win rate per trader/day

  * Trade frequency, leverage distribution

  * Long/short ratio

  * Trader segmentation: high vs low leverage, frequent vs infrequent, consistent vs volatile

---

### **Key Findings / Insights**

| Insight | Evidence / Metric |
| ----- | ----- |
| 1\. Traders earn higher average PnL during **Greed** days, but volatility is higher. Fear days have lower PnL but more stability. | Daily PnL mean/variance by sentiment; Boxplots |
| 2\. **High leverage traders** underperform during Fear days, while low leverage traders maintain steadier returns. | Segmentation by leverage; PnL comparison table |
| 3\. **Trader behavior changes with sentiment:** Trade frequency and leverage increase during Greed, long bias decreases during Fear. | Aggregated trade counts, average leverage, long/short ratio by sentiment |
| 4\. **Consistent traders** reduce leverage during Fear, while volatile traders maintain high leverage → higher drawdowns. | Segment analysis: consistency vs performance by sentiment |

---

### **Actionable Strategy Recommendations**

1. **Leverage Management:**

   * Cap leverage for high-risk traders during Fear days. Data shows high leverage traders lose \~18% more on Fear days.

   * Consistent traders can maintain moderate leverage, volatile traders should reduce risk.

2. **Trade Frequency / Positioning:**

   * Increase short bias and reduce trade frequency during Fear periods to reduce drawdowns.

   * During Greed days, encourage frequent trades for consistent, low-leverage traders to exploit momentum.

3. *(Optional)* Behavioral segmentation can guide personalized strategies, e.g., only aggressive positions for frequent, consistent traders in Greed.

---

### **Predictive Model (Bonus)**

* Random Forest model predicts next-day profitability bucket (profitable vs loss) using sentiment \+ daily trader metrics.

* Feature importance indicates **sentiment** and **leverage** are most influential.

* Provides basis for real-time risk management rules.

---

### **Conclusion**

Market sentiment significantly impacts both trader performance and behavior. By combining sentiment analysis with behavioral segmentation, Hyperliquid can implement **data-driven trading rules** to manage risk and optimize profitability.

