# 😊 Employee Satisfaction Analytics Dashboard

Power BI dashboard designed to analyze employee satisfaction, compare survey results over time, and identify key HR trends that can support data-driven decision-making.

![Dashboard Overview](assets/dashboard-overview.png)

## 📌 Project Overview

This project presents an employee satisfaction analysis developed in Microsoft Power BI.

The dashboard compares the results of two employee interviews conducted at different points in time, making it possible to evaluate how employee perception has evolved across several workplace factors.

The analysis combines demographic, recruitment, historical employee, and satisfaction survey data to provide management with a clearer view of organizational climate and workforce trends.

## 🎯 Business Questions

The dashboard was designed to answer questions such as:

* How has employee satisfaction changed between Interview 1 and Interview 2?
* Which workplace factors show the greatest improvement or decline?
* What is the age distribution of employees?
* Which recruitment sources contribute the most employees?
* How has the workforce grown over time?
* Which areas should management prioritize to improve employee satisfaction?

## 📊 Key Performance Indicators

The dashboard includes key indicators such as:

* 👥 Total Employees: **35**
* 📝 Total Survey Responses: **210**
* 💼 Total Positions: **5**
* 😊 Employee Satisfaction
* 🏥 Health Satisfaction
* ⚖️ Workload Satisfaction
* 💰 Salary Satisfaction
* 📅 Employees Hired by Year
* 🎯 Recruitment Source Distribution

## 📈 Satisfaction Analysis

### Interview Comparison

The dashboard compares employee responses from two different interview periods.

This makes it possible to identify changes in employee perception and detect areas where organizational satisfaction has improved or deteriorated.

### Workplace Factors

Employee satisfaction is analyzed across important categories including:

* Health
* Workload
* Salary

Comparing these indicators provides management with a clearer understanding of which aspects of the work environment require additional attention.

### Employee Demographics

The dashboard includes employee distribution by age range, helping identify the demographic composition of the workforce.

This information can support workforce planning and HR strategy.

### Recruitment Analysis

Recruitment sources are analyzed to determine where employees originated.

This can help identify which recruitment channels have historically contributed the most employees to the organization.

### Workforce Growth

Employee hiring is analyzed by year to visualize organizational growth and changes in staffing levels over time.

## 🔎 Interactive Analysis

Power BI enables users to interact with the dashboard and dynamically explore employee satisfaction information.

The report can be used to compare different survey periods, demographic groups, recruitment sources, and satisfaction categories.

## 🎥 Interactive Dashboard Demo

The following preview demonstrates how the dashboard can be used to compare employee satisfaction results and explore workforce information interactively.

![Power BI Dashboard Demo](assets/dashboard-demo.gif)

## 🧩 Data Sources

The project uses structured datasets in CSV and Excel formats.

```text
data/
├── BD-RH-T.xlsx
└── bd_integrantes_T.csv
```

The datasets include information related to:

* Employee demographics
* Satisfaction survey responses
* Recruitment sources
* Historical employee records

Data preparation and transformation were performed before building the final Power BI model.

## 🧩 Data Model

The Power BI semantic model integrates employee, survey, recruitment, and historical workforce information to support the dashboard analysis.

The model connects employee information with satisfaction surveys, recruitment sources, and historical workforce data, enabling analysis across multiple HR dimensions.

![Power BI Data Model](docs/data-model.png)

## 🛠️ Tools & Technologies

* Microsoft Power BI
* Power Query
* DAX
* Data Modeling
* Data Cleaning & Transformation
* Data Visualization
* CSV Data Processing
* Excel Data Processing
* Business Intelligence
* Git
* GitHub

## 💡 Business Value

This dashboard can help management:

* Monitor employee satisfaction trends.
* Compare organizational perception over time.
* Identify workplace areas requiring improvement.
* Understand employee demographics.
* Evaluate historical recruitment channels.
* Support HR planning using data-driven insights.

## 📂 Repository Structure

```text
PowerBISatisfaction/
├── EntrevistaAmbienteLaboral.pbix
├── README.md
├── assets/
│   └── dashboard-overview.png
├── data/
│   ├── BD-RH-T.xlsx
│   └── bd_integrantes_T.csv
└── docs/
    └── data-model.png
```

## 📁 Power BI File

The original Power BI project is included in this repository:

`EntrevistaAmbienteLaboral.pbix`

The file can be downloaded and opened using Microsoft Power BI Desktop.

## 🚀 Roadmap

### Completed

* ✅ Employee satisfaction dashboard.
* ✅ Comparison between two interview periods.
* ✅ Demographic analysis.
* ✅ Recruitment source analysis.
* ✅ Workforce growth analysis.
* ✅ Professional GitHub documentation.
* ✅ Dashboard preview.

### Completed

- ✅ Employee satisfaction dashboard.
- ✅ Comparison between two interview periods.
- ✅ Demographic analysis.
- ✅ Recruitment source analysis.
- ✅ Workforce growth analysis.
- ✅ Professional GitHub documentation.
- ✅ Dashboard preview.
- ✅ Power BI data model documentation.
- ✅ Interactive dashboard demonstration.

### Next Steps

- ⏳ Explore additional demographic segmentation.
- ⏳ Add department-level analysis.
- ⏳ Explore Power BI Project (`.pbip`) format.
- ⏳ Explore CI validation with GitHub Actions.

## 👨‍💻 Author

**Cristiam Sanchez**

GitHub: [CristiamSanchez](https://github.com/CristiamSanchez)
