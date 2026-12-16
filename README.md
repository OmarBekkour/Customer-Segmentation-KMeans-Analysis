# Customer Segmentation K-Means Analysis

In customer analytics and retail strategy, understanding distinct purchasing behaviors, income-spending dynamics, and segment-level value is critical for targeted marketing and resource allocation. Quantifying the behavioral drivers—specifically the interplay between `Annual Income (k$)` and `Spending Score (1-100)` across demographic cohorts—requires structured clustering methodology, feature scaling discipline, and an executive-grade analytical narrative.

I designed and developed this end-to-end customer segmentation analysis (`K-Means`, `K = 5`, `Silhouette: 0.5547`, across `200` customers and `8` documented fields/metrics) to evaluate cluster structure, segment profiles, and actionable marketing strategies.

---

## Executive Summary & Performance Overview

The analysis consolidates core customer and clustering metrics to provide an immediate diagnostic overview of the segmented customer base, model separation quality, and demographic distribution.

* **Core Clustering & Portfolio KPIs:** Tracks `200` customers (`112` Female / `88` Male), optimal cluster count `K = 5`, peak `Silhouette Score` of `0.5547`, overall mean annual income of `60.56k$` (`σ = 26.26k$`), mean spending score of `50.20` (`σ = 25.82`), and mean age of `38.85` years.
* **Live Filtering & Scale Switching:** Supports interactive filtering by cluster (`C0`–`C4`) and gender (`Female` / `Male`), as well as switching between original business units (`k$` and `1–100` spending score) and standardized `StandardScaler` (`z-score`) values.
* **Segment Distribution:** Partitions the `200` customers into `5` distinct clusters (`C0`–`C4`), with `Cluster 0` representing the largest share (`81` customers, `40.5%`).

---

## Key Analytical Components Included

### 1. Executive KPI & Live Slicers Overview

Consolidates top-level portfolio metrics (`200` customers, `Annual Income`, `Spending Score`, and `Age`) with interactive slicers (`Cluster 0–4`, `Gender`, and `Scale Mode`) and instant reset control.

![Executive KPI & Live Slicers Dashboard](Executive%20KPI%20%26%20Live%20Slicers%20Dashboard.png)

### 2. Interactive Visual Analytics & Clustering Charts

Deconstructs model selection across `K = 2..10` (`WCSS` and `Silhouette Score` peaking at `K = 5` with `0.5547`), scatter/bubble distribution of `Annual Income (k$)` vs. `Spending Score (1–100)`, cluster profile comparisons, and gender breakdown across segments.

![Interactive Visual Analytics & Clustering Charts](Interactive%20Visual%20Analytics%20%26%20Clustering%20Charts.png)

### 3. Comprehensive Data Dictionary & Metrics Matrix

Documents all `8` documented fields and analytical metrics (`CustomerID`, `Gender`, `Age`, `Annual Income (k$)`, `Spending Score (1–100)`, `Cluster`, `StandardScaler (z-score)`, and `Silhouette Score`), detailing data types, units/ranges, and analytical definitions.

![Comprehensive Data Dictionary](Comprehensive%20Data%20Dictionary.png)

---

## Strategic Business & Operational Insights

* **VIP Retention & Upselling (`Cluster 1` — High Income, High Spending):** Prioritize loyalty privileges, exclusive previews, and high-margin offers to maximize lifetime value and repeat engagement.
* **Growth & Conversion (`Cluster 3` — High Income, Low Spending):** Target with personalized outreach, tailored value propositions, and trust-building campaigns to convert purchasing capacity into higher spending engagement.
* **Promotional & Bundle Campaigns (`Cluster 2` — Low Income, High Spending):** Focus on high-appeal promotions, value bundles, and smart rewards that sustain active purchasing while respecting budget sensitivity.
* **Core Base & Cost-Conscious Segments (`Cluster 0` & `Cluster 4`):** Maintain steady, cost-effective engagement for the broad moderate core (`Cluster 0`) and deploy selective, high-ROI entry offers for low-income/low-spending customers (`Cluster 4`).

---

## Data Architecture & Statistical Notes

To maintain strict data integrity while ensuring analytical reliability, the underlying workflow incorporates rigorous statistical practices:

* **Feature Standardization (`StandardScaler`):** Standardizes continuous clustering variables (`Annual Income (k$)` and `Spending Score (1-100)`) using `z = (x - μ) / σ` (`μ = 0, σ = 1`) so scale differences do not distort distance calculations.
* **Cluster Quality & Scale Transparency:** Evaluates cluster cohesion and separation via `Silhouette Score` (`-1.0` to `+1.0`, `0.5547` at `K = 5`), while pairing standardized clustering outputs with raw business units (`k$` and `1–100`) for clear stakeholder interpretation.
* **Data Governance & Privacy:** Ensures reporting remains aggregated at the segment and demographic cohort level without exposing individual customer identifiers or sensitive personal attributes.
