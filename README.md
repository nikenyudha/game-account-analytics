# game-account-analytics

## 📌 Project Overview
In complex Gacha RPGs like Love and Deepspace, managing multiple accounts often leads to Resource Overwhelm and inefficient spending. This project applies Data Analytics and Resource Optimization to manage 7 distinct accounts with a total dataset of 750+ entries.
The goal is to transition from an "intuition-based" playstyle to a Data-Driven Strategy, ensuring maximum combat efficiency while minimizing manual daily effort.

## 🛠️ The Improvement Process (Step-by-Step)
- 1. Data Engineering & Preprocessing
  Initial State: Fragmented progress data across 7 accounts.
 Improvement: Built a structured relational dataset using Pandas. Implemented automated data cleaning to handle string inconsistencies and whitespace errors.
- 2. Hierarchical Scoring System
Initial State: Judging account strength based on "Total Score" alone.
Improvement: Developed a 5-Tier LI Hierarchy to categorize Love Interests (LI) based on their strategic utility:
    - Dominant LI: Primary investment focus.
    - Support LI: Secondary combat rotation.
    - Tertiary LI: Situational utility.
    - Underdeveloped LI: Growth potential.
    - Dormant LI: Lowest priority/Inactive.
 
- 3. Account Segmentation (Tiering)
Initial State: Treating all 7 accounts with the same priority.
Improvement: Established threshold-based clustering to categorize accounts into Tier 1 (Main),
Tier 2 (Side/Project), and Tier 3 (Ghost).
This allowed for a 40% reduction in daily manual labor by "parking" low-value accounts.

- 4. Specialization Analysis (The Efficiency Pivot)Initial State: Spread resources thin across all characters.
- 5. Improvement: Created a Concentration Index metric.
 This visualization identified which accounts were "true specialists" (High Efficiency) versus "generalists" (High Risk/Low Performance).

## 📊 Key Visualizations
Gap Analysis: Visualizing the power difference between "Original Trio" and "New Generation" (Sylus/Caleb).
Account Distribution: Mapping account names to their respective Tier based on total investment.
Specialization Heatmap: A matrix showing the elemental and character coverage across the entire 7-account ecosystem.

## 💡 Results & Business Logic
Optimized Gacha Strategy: Implemented a Pity Tracker (Rate-On/Off) in Python to decide exactly which account should "pull" for specific banners.
Burnout Mitigation: Automated the identification of "Ghost" accounts, providing a logical excuse to ignore low-progress accounts.
Combat Readiness: Increased the probability of clearing high-level "Senior Hunter Contests" by focusing investment on the Dominant LI per account.
