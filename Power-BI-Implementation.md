
---

## 🧠 Objectives

- Create an automated data ingestion pipeline for annual sales files.
- Transform and model data to support rich visual analytics.
- Build dynamic and interactive visuals to showcase:
  - Revenue performance
  - Cost analysis
  - Gross profit trends
  - Geo-distribution of sales
  - Product-level breakdown

---

## ⚙️

### 🟩 Data Sources

- **Sales Data**: Excel files per year
- **Product Data**: CSV / Database
- **SalesRep, Category, SubCategory**: Excel
- **Geography**: Excel
- **Calendar Table**: Pre-loaded in `.pbix`

### 🛠️ Power Query Transformations

- Merged all yearly sales files into a **Sales fact table** using folder ingestion.
- Applied custom function to clean IDs:
  ```m
  let CleanID = (idText as text) => Text.Replace(idText, "ID - ", "")
  in CleanID
