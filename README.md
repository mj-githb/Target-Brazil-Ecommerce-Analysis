# 🎯 Target Brazil E-Commerce Analysis

SQL-based business case analyzing **100k orders** to identify growth trends and operational bottlenecks. 🚀

---

### 📖 1. Project Overview
This project analyzes a dataset of **100,000 orders** from Target's operations in Brazil (2016-2018). I used **Google BigQuery** to perform exploratory data analysis (EDA) and extract actionable business insights. 📊

### ❓ 2. Key Business Questions Answered
* **📈 Is the business growing?** Yes, orders increased significantly from 329 in 2016 to 54,011 in 2018.
* **🕒 When do people shop?** Most orders occur in the **Afternoon** (13:00–18:00 hrs).
* **🚚 Are we efficient?** We identified delivery speed gaps across different Brazilian states.

### 📍 3. Top 5 States by Order Volume
| State | Total Orders | Avg. Delivery Time (Days) |
| :--- | :--- | :--- |
| **SP** (São Paulo) | 41,746 | 8.2 |
| **RJ** (Rio de Janeiro) | 12,852 | 14.8 |
| **MG** (Minas Gerais) | 11,635 | 11.5 |
| **RS** (Rio Grande do Sul) | 5,466 | 14.8 |
| **PR** (Paraná) | 5,045 | 11.5 |

### 🛠️ 4. Technical Highlights
* **🔗 CTEs** (Common Table Expressions) for modular, readable queries.
* **🔢 Aggregate Functions** such as `SUM()`, `AVG()`, and `COUNT()`.
* **📅 Date Functions** using `EXTRACT` and `DATE_DIFF` for trend analysis.

### 💡 5. Conclusion & Recommendations
* **Optimize Logistics in RJ & RS:** Delivery times in Rio de Janeiro and Rio Grande do Sul are nearly **double** those of São Paulo. Investigating local carrier partnerships here could improve customer satisfaction.
* **Targeted Marketing:** Since peak shopping happens between **1 PM and 6 PM**, flash sales or push notifications should be scheduled during these hours to maximize conversion.
* **Inventory Placement:** With ~42% of orders coming from São Paulo, maintaining a primary distribution hub there is efficient, but secondary hubs near MG/RJ could reduce the "lag" seen in neighboring states.

### 💻 6. Technologies Used
![SQL](https://img.shields.io/badge/SQL-00758F?style=for-the-badge&logo=mysql&logoColor=white)
![Google BigQuery](https://img.shields.io/badge/Google%20BigQuery-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
