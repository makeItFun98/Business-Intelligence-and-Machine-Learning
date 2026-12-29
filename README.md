# Business Intelligence and Machine Learning (KNIME)

## 📌 Overview
This repository contains a collection of end-to-end **Business Intelligence (BI)** and **Machine Learning (ML)** workflows built using **KNIME Analytics Platform**. 

The projects in this repository span both **descriptive analytics** (understanding historical performance, customer behavior, and segmentation) and **predictive analytics** (using supervised machine learning, including **Decision Tree** models, to forecast sales, bookings, and customer actions).

## 📂 Repository Contents (KNIME Workflows)

| Workflow File | Focus Area | Description |
| :--- | :--- | :--- |
| **`Beyond The First Buy.knwf`** | Customer Retention / BI | Analyzes repeat-purchase behavior and customer journey patterns after the initial transaction. |
| **`Customer Segmentation.knwf`** | Customer Analytics / BI | Groups customers into distinct, actionable segments based on purchasing and behavioral metrics. |
| **`Smart Profiling.knwf`** | Data Profiling / BI | Builds structured customer profiles to uncover key characteristics and high-value traits. |
| **`Sales Lens.knwf`** | Descriptive Analytics / BI | Explores historical sales performance, trends, and key business drivers to support decision-making. |
| **`Predictive Booking.knwf`** | Predictive Analytics / ML | Uses machine learning (e.g., Decision Tree) to predict booking likelihood and optimize follow-up priorities. |
| **`Sales Predictive.knwf`** | Predictive Analytics / ML | Applies predictive modeling to identify high-potential sales opportunities and improve conversion rates. |

## 🔄 General Workflow Approach
1. **Data Preparation & Cleansing:** Importing raw datasets, handling missing values, standardizing text/contact formats, and filtering invalid records.
2. **Descriptive Analytics (BI):** Aggregating metrics, profiling customer characteristics, segmenting audiences, and analyzing historical sales/purchase trends.
3. **Predictive Modeling (ML):** Training and evaluating supervised learning models (such as **Decision Tree**) to score likelihood and forecast outcomes.
4. **Actionable Output:** Exporting clean, structured tables and prioritized target lists ready for business teams to execute.

## 🛠️ Tools & Technologies
* **Primary Platform:** KNIME Analytics Platform
* **Techniques:** Data Cleansing, String Manipulation, Row Filtering, Customer Segmentation, Profiling, Decision Tree Classification / Predictive Modeling

## 🚀 How to Use
1. Download the `.knwf` file of the workflow you want to inspect.
2. Open **KNIME Analytics Platform**.
3. Go to **File → Import KNIME Workflow...** and select the downloaded `.knwf` file.
4. Connect your own formatted dataset (if data is excluded for privacy) and execute the nodes.

> **Note on Data Privacy:** Real customer and proprietary company data are excluded from these workflow exports. Dummy or sanitized structures should be used when replicating the pipelines.

---
*Created & maintained by Fajrin Rizaldi (`makeItFun98`)*
