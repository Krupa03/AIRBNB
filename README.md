# 🏡 Airbnb Listings Analysis – EDA & Tableau Dashboard

### 📌 Project Overview
This project focuses on exploring and analyzing Airbnb listings dataset to uncover trends in pricing, availability, guest engagement, and neighborhood preferences.  
The final outcome includes a Tableau dashboard enabling business stakeholders to make data-driven decisions for revenue optimization and listing quality improvements.

---

### 🎯 Objectives
- Perform Exploratory Data Analysis (EDA) to understand key patterns in Airbnb listings.
- Identify pricing trends across neighborhoods and room types.
- Analyze host performance and customer demand indicators (reviews, availability).
- Build an interactive Tableau dashboard for visualization and insights presentation.
- Provide clear business recommendations to improve occupancy and revenue.

---

### 🗂️ Dataset Details
| Feature Group | Description |
|--------------|-------------|
| Listing Info | id, name, room_type, price, availability, minimum nights |
| Host Info | host_id, host_name, host listing count |
| Location | neighbourhood, latitude, longitude |
| Review Metrics | number of reviews, reviews per month |

Final datasets used for visualization:
- **listings_clean_for_viz** → fully cleaned dataset with availability %
- **listings_viz_table** → key fields used directly in Tableau

---

### 🔧 Tech Stack
| Tool | Purpose |
|------|---------|
| Python (Pandas, NumPy, Matplotlib/Seaborn) | Data Cleaning & EDA |
| Jupyter Notebook | Development environment |
| Tableau | Final Dashboard & Storytelling |
| Scikit-learn (optional) | Basic price prediction model |

---

### 📊 Key EDA Insights
- **Entire homes/apartments** dominate bookings and command higher prices.
- Pricing varies significantly across **neighbourhoods** (location = main cost driver).
- Listings with **more reviews** are generally lower in price — indicating **higher demand** but competitive pricing.
- Listings with **high availability %** struggle with demand → need listing improvements.
- Host listings count influences visibility — **professional hosts** rank better.

---

### 🚀 Business Recommendations
- Optimize pricing based on location trends and room type performance.
- Improve listing visibility via better photos, amenities listing, and review campaigns.
- Invest in **high-demand neighborhoods** for greater revenue.
- Apply **dynamic pricing** in peak seasons to reduce lost income.
- Support hosts with quality standards to improve review scores and occupancy.

---

### 🧩 Tableau Dashboard Features
✔ Price distribution by room type  
✔ Interactive map by neighborhood  
✔ Reviews vs. price insights  
✔ Availability % and demand snapshots  
✔ Filters for custom exploration  
