# Gym Members Segmentation Pipeline

This project implements an end-to-end unsupervised data science pipeline to explore, cluster, and profile fitness club members using physiological and exercise features.

## 📋 Project Pipeline Stages
1. **Data Loading & Automated EDA:** Analysis of missing values, statistics, and feature correlation heatmaps.
2. **Preprocessing & Scaling:** Feature selection and continuous variable normalization using `StandardScaler`.
3. **K-Means Clustering:** Evaluating optimal cluster sizes using the Elbow Method (WCSS) and Silhouette Scores ($K=3$ chosen).
4. **Cluster Profiling:** Detailed cluster characterization using normalized Z-score heatmaps and diagnostic bar charts against the overall gym mean.
5. **Categorical Validation:** Overlaying unmodeled features (`Gender` and `Workout_Type`) using stacked bar charts for external model validation.

---

## 🎯 Discovered Gym Segments (Results Summary)

Based on the final $K=3$ K-Means model, the gym population was successfully segmented into three highly distinct, biologically sound profiles:

### 1. Cluster 1 — High-Performance Group
* **Workout Profile:** Elite group showing peak commitment, training an average of **1.8 hours** per session, **4.5 days a week**, and burning a maximum of **1,264.1 calories** per workout.
* **Physiology & Experience:** Maximum experience level (**3.0**), lowest average body fat percentage (**14.9%**), and highest daily hydration (**3.1 liters**).
* **Gender Validation:** Perfectly balanced **50/50** male-to-female ratio, showing extreme fitness is equally distributed.

### 2. Cluster 0 — Strength & Mass Group
* **Workout Profile:** Defined primarily by structural body composition rather than extreme cardiovascular metrics. They train moderately for **1.1 hours** per session, **3 days a week**, and burn an average of **858.4 calories**.
* **Physiology & Experience:** Significantly taller (**1.80m**) and heavier (**92.3kg**) with a moderate body fat profile (**25.1%**) and baseline experience (**1.5**). 
* **Gender Validation:** Isolated by the algorithm as **100% Male** based purely on structural physical dimensions.

### 3. Cluster 2 — Mainstream Lifestyle Group
* **Workout Profile:** General population focused on lifestyle maintenance and overall health. They exhibit a baseline training volume of **1.1 hours**, **3 days a week**, and burn the lowest average calories (**786.3**).
* **Physiology & Experience:** Characterized by the lowest average body weight (**61.0kg**) and a height of **1.70m**, but holding the highest average body fat percentage (**29.2%**) along with entry-level gym experience (**1.5**).
* **Gender Validation:** Composed of **~80% Female** members, aligning with natural anatomical mass and biological fat distribution traits.

---

## 📊 Dataset Source
The dataset used is the **Gym Members Exercise Dataset** from Kaggle:  
`valakhorasani/gym-members-exercise-dataset`

---

## 🛠️ Setup & How to Run
1. Clone this repository to your local machine.
2. Install the required dependencies:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn kagglehub

   
