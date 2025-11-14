# 🇻🇳 Global Conflict Analysis (UCDP GED Data)

This is a Data Visualization project built using D3.js, aimed at analyzing and displaying trends in armed conflicts, casualties, and types of violence based on the Georeferenced Event Data (GED) dataset from the Uppsala Conflict Data Program (UCDP).

The project provides four main perspectives on the data, featuring an interactive Detail Panel to explore information about specific countries, regions, or years in depth.

---

## 🚀 Key Features

### Main Charts Panel

The project offers 4 main tabs to switch between visualizations:

| Tab | Chart Name | Description |
| :--- | :--- | :--- |
| **1** | **Summary by Country** | A **Bubble Packing** visualization where the size of each bubble represents the total number of **Casualties** (BEST) for a country. Bubble colors categorize by **Continent/Region**. |
| **2** | **Breakdown by Violence Type** | Divides the data into separate Bubble Packing visualizations based on the **Type of Violence** (State-based, Non-state, One-sided). Bubble size remains the country's casualty count within that specific violence type. |
| **3** | **Casualty Trends Over Time (Line)** | A **Line Chart** displaying total casualties over the years. Allows filtering and comparison of casualty trends between **Continents/Regions** (including a **Global** trend line). |
| **4** | **Top 15 Countries & Violence Types** | A series of small **Bubble Packing** charts, showing the Top 15 countries by total casualties, where internal bubbles represent the breakdown by **Violence Type** within that country. |

### Interactive Detail Panel

When hovering over a bubble (Country/Violence Type) or a data point (dot/Year) on the main chart, the detail panel displays the following information:

* **Basic Information:** Total Casualties, Total Events, Region.
* **Highest Casualty Event:** Event name, casualty count, and the victim composition (Biểu đồ Cột).
* **Most Frequent Side A:** The primary perpetrator responsible for the most events and/or total casualties.
* **Casualty Trend (Absolute) by Victim Type:** A **Stacked Area Chart** showing the trend of casualties over years, broken down by victim type (Side A, Side B, Civilians). (Displayed for multi-year data).
* **Percentage of Violence Type over Time (NEW):**
    * **For multi-year data (from Charts 1, 2, 4):** Displays a **Vertical Stacked 100% Bar Chart** (X-axis: Year, Y-axis: Percentage) showing the shift in the proportion of violence types year-over-year.
    * **For single-year data (from Chart 3):** Displays an **Horizontal Stacked 100% Bar** aggregated for that specific year.

---

## ⚙️ Structure and Setup

### Files and Configuration

| File | Description |
| :--- | :--- |
| `index.html` | The basic HTML structure, containing the `<svg>` tag and elements for the tab/detail panels. |
| `style.css` | The CSS file for styling all visual components. |
| `main.js` | The entire D3.js logic (including configuration, data loading, chart drawing, and interaction handling). |
| `GEDEvent_v25_1.csv` | **The required input data file.** |

### Data Requirements

* The project requires the data file `GEDEvent_v25_1.csv` to be located in the same directory as `index.html` and `main.js`.
* The CSV file must contain necessary data columns such as `year`, `region`, `country`, `best` (best casualty estimate), `deaths_a`, `deaths_b`, `deaths_civilians`, `deaths_unknown`, and `type_of_violence`.

### Libraries

The project uses the following library:

* **D3.js (v6/v7):** For data processing and graph drawing.

## 🤝 How to Use

1.  Ensure you have the unzipped `GEDEvent_v25_1.csv` file available.
2.  Open the `index.html` file in a web browser.
3.  Use the Tabs to switch between the main chart views.
4.  Use the color Legend at the top to **Filter data** by Continent/Region.
5.  Hover over elements on the main chart to view interactive details in the Detail Panel.