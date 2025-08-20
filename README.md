Egg Production Optimization: Statistical and Machine Learning Analysis

This repository presents a study on the environmental and operational factors that influence poultry egg production. Using a combination of statistical analysis and machine learning methods, the project identifies key drivers, examines interaction effects, and recommends optimal conditions for maximizing production efficiency.

Objective

Identify the most influential variables affecting egg output.

Explore interaction effects between operational and environmental factors.

Determine optimal operational conditions for poultry farms.

Provide data-driven insights to support decision-making.

Dataset

Source: Egg_Production.csv

Size: 832 records, 8 features

Features:

Amount of chicken (number of birds)

Daily feed (kg)

Ammonia concentration (ppm)

Temperature (°C)

Humidity (%)

Light intensity (lux)

Noise level (arbitrary units)

Total egg production (eggs per day)

Methodology

Data Cleaning and Preparation

Outlier removal using the Interquartile Range (IQR).

No missing values.

Data modeling conducted on unscaled variables to preserve interpretability.

Descriptive and Correlation Analysis

Number of chickens showed the strongest positive correlation with egg production.

Temperature exhibited a moderate positive influence.

Ammonia levels showed a weak but significant negative effect.

Feeding, humidity, light, and noise displayed weak or insignificant linear relationships.

Random Forest Regression

R² Score: 1.0 (indicating near-perfect fit).

Root Mean Squared Error: 1.46 eggs per day.

Feature importance analysis revealed that flock size was overwhelmingly the most influential factor, while environmental variables contributed modestly.

Interaction Modeling

Light intensity combined with noise indicated potential sensitivity to sensory stress.

Ammonia combined with temperature highlighted possible negative impacts on poultry health in warmer environments.

Interactions between feeding and flock size confirmed the importance of resource allocation at scale.

Optimal Conditions for Production

Chicken population: approximately 2,744 birds

Daily feeding: approximately 190 kg

Temperature: around 31°C

Humidity: approximately 52%

Ammonia: below 15 ppm

Light intensity: approximately 312 lux

Noise level: around 191 units

Maximum predicted egg production: approximately 2,271 eggs per day

Key Insights

The number of chickens is the dominant determinant of egg production.

Environmental and sensory factors play a more significant role when considered in interaction rather than isolation.

Random Forest regression provides highly accurate and interpretable predictions for production outcomes.

Optimal results are achieved through careful management of flock size, feeding, and environmental conditions.

Future Work

Incorporate temporal dynamics to capture seasonal and long-term patterns.

Apply SHAP values for explainability at the level of individual predictions.

Benchmark against alternative models such as XGBoost and Lasso regression.

Develop real-time monitoring dashboards to support farm-level operations.

Conduct controlled experiments to validate the observed interaction effects.

Conclusion

The findings of this analysis demonstrate that operational scale, measured by the number of chickens, is the primary driver of egg production. Nonetheless, interaction effects among environmental variables such as light, noise, ammonia, and temperature also contribute meaningfully. By leveraging Random Forest regression and interaction modeling, this study provides actionable, data-driven insights that can enhance productivity and inform effective farm management strategies.
