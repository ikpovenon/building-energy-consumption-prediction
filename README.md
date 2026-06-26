# Building Energy Consumption Prediction

## Predictive Analytics and Decision Support for Energy Efficiency

### Project Overview

This project develops and validates a predictive model to identify the key factors influencing residential building energy consumption.

Using exploratory data analysis and multiple linear regression, the project demonstrates how statistical modeling can support evidence-based decision-making for energy efficiency initiatives and building renovation programs.

Beyond predictive modeling, the project illustrates how Data Analytics can be integrated into Project and Program Management to prioritize interventions, optimize resource allocation, and support strategic planning.

---
## Dataset

This project uses a dataset describing residential buildings and their annual energy consumption. The dataset was provided as part of an academic Data Analytics project and is used exclusively to demonstrate a complete predictive analytics workflow, from exploratory data analysis to statistical modeling and decision support.

The dataset contains 1,208 residential buildings described by structural, environmental, occupancy, and energy-related characteristics.

### Variables

| Variable | Description |
|----------|-------------|
| **conso_energie** | Annual energy consumption (kWh/m²/year) |
| **surface** | Building floor area (m²) |
| **hauteur_plafond** | Ceiling height (m) |
| **isolation** | Thermal insulation index |
| **nbr_occupants** | Number of occupants |
| **temperature_moy** | Average outdoor temperature (°C) |
| **orientation** | Building orientation index |
| **type_energie** | Primary energy source |
| **age_batiment** | Building age (years) |

> Dataset Notice
> The original source and licensing information for the dataset were not specified in the course materials. Consequently, this repository is intended to demonstrate analytical methodology, statistical modeling, and decision-support techniques rather than to serve as an official study of a specific residential building stock.

---

## Business Problem

Improving building energy efficiency is a major challenge for governments, organizations, and property owners seeking to reduce energy consumption and improve sustainability.

The objective of this project is to identify the factors that have the greatest influence on annual building energy consumption and demonstrate how predictive analytics can support decision-making for energy performance improvement.

---

## Objectives

- Explore and understand the dataset.
- Identify the variables influencing energy consumption.
- Develop and validate a Multiple Linear Regression model.
- Compare different regression models.
- Identify the most influential predictors.
- Formulate evidence-based recommendations.
- Demonstrate how predictive analytics can support decision-making.

---

## Methodology

The project follows a structured analytical workflow:

1. Data understanding
2. Data preparation
3. Exploratory Data Analysis (EDA)
4. Correlation analysis
5. Linearity assessment
6. Multiple Linear Regression
7. Model validation
8. Variable selection and model comparison
9. Model interpretation
10. Decision support recommendations

---

## Tools and Technologies

- R
- RStudio
- R Markdown
- Multiple Linear Regression
- Exploratory Data Analysis
- Statistical Diagnostics
- Model Selection (AIC / BIC)
- Data Visualization

---

## Project Structure

```
building-energy-consumption-prediction/

│
├── data/
│   └── energy_data.csv
│
├── report/
│   ├── Building_Energy_Consumption_Prediction.Rmd
│   ├── Building_Energy_Consumption_Prediction.pdf
│   └── Building_Energy_Consumption_Prediction.html
│
├── images/
│
├── README.md
├── LICENSE
└── building-energy-consumption-prediction.Rproj
```

---

## Key Findings

The analysis identified several variables significantly associated with annual energy consumption, including:

- Building energy source
- Building floor area
- Average outdoor temperature
- Building age
- Insulation quality
- Ceiling height
- Number of occupants

Among these variables, the energy source, floor area, outdoor temperature, and building age showed the strongest influence on energy consumption.

---

## Decision Support

The predictive model provides actionable insights that can support:

- Energy efficiency planning
- Building renovation prioritization
- Resource allocation
- Investment planning
- Performance monitoring
- Evidence-based decision-making

Recommended intervention priorities include:

- Transition toward renewable and low-carbon energy sources.
- Improve thermal insulation.
- Prioritize renovation of older buildings.
- Integrate energy performance criteria into building design.
- Promote energy-efficient behaviors among occupants.

---

## Limitations

The dataset used in this project was provided for educational and analytical purposes. The original source and data collection methodology are not documented.

Consequently, this project should primarily be considered as a demonstration of predictive analytics, statistical modeling, and decision-support methodologies applied to an energy efficiency context.

---

## Future Improvements

Potential extensions include:

- Random Forest
- Gradient Boosting
- XGBoost
- Cross-validation
- Feature Engineering
- Interactive dashboards (Power BI / Tableau)
- Machine Learning model comparison

---

## Author

**Ista Kpovenon**

Project & Program Management | Data Analytics | Applied AI

LinkedIn:
https://www.linkedin.com/in/kpedetin-ista-kpovenon-21b775418

GitHub:
https://github.com/ikpovenon

---

## License

This project is released under the MIT License.