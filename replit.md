# Medical Data Visualizer

## Overview

This project is a Python-based medical data visualization tool that analyzes cardiovascular health data and creates informative charts. The application processes medical examination data to generate categorical plots showing the relationship between various health factors (cholesterol, glucose, smoking, alcohol consumption, physical activity, and weight status) and cardiovascular disease presence. It also creates correlation heatmaps to visualize relationships between different medical measurements.

The tool performs data preprocessing by calculating BMI to determine overweight status, normalizing categorical health indicators, and cleaning outliers from the dataset. The visualizations help identify patterns and correlations in cardiovascular health data that can be useful for medical analysis and research.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Data Processing Architecture
- **Pandas-based ETL Pipeline**: Uses pandas DataFrames for efficient data loading, transformation, and manipulation of medical examination CSV data
- **Feature Engineering**: Automatically calculates BMI from height/weight measurements and creates binary overweight indicators
- **Data Normalization**: Converts multi-level categorical variables (cholesterol, glucose) into binary good/bad indicators for consistent analysis
- **Outlier Filtering**: Implements quantile-based filtering to remove physiologically impossible measurements

### Visualization Framework
- **Seaborn Statistical Plots**: Primary visualization library chosen for its high-level statistical plotting capabilities and built-in categorical plot support
- **Matplotlib Backend**: Underlying plotting engine for figure management and file output
- **Dual Chart System**: 
  - Categorical plots for comparing health factor distributions between cardiovascular disease groups
  - Correlation heatmaps with upper triangle masking for clean correlation matrix visualization

### File Structure Design
- **Modular Function Architecture**: Separates chart generation into distinct functions (`draw_cat_plot`, `draw_heat_map`) for maintainability
- **Multiple Entry Points**: Provides both `medical_data_visualizer.py` and `medical_visualizer.py` implementations, suggesting iterative development
- **Development Testing**: Includes `main.py` for local testing and development workflow
- **Web Display Ready**: HTML file structured for displaying generated charts in web interface

### Data Validation Strategy
- **Multi-criteria Filtering**: Removes records with impossible blood pressure readings (diastolic > systolic)
- **Statistical Outlier Detection**: Uses 2.5th and 97.5th percentiles to filter extreme height and weight measurements
- **Data Integrity Checks**: Ensures data quality before visualization to prevent misleading charts

## External Dependencies

### Core Libraries
- **Pandas**: Data manipulation and CSV file processing
- **Seaborn**: Statistical data visualization and categorical plotting
- **Matplotlib**: Low-level plotting backend and figure management
- **NumPy**: Numerical operations and array manipulation for correlation matrices

### Data Sources
- **medical_examination.csv**: Primary dataset containing patient medical examination records with cardiovascular health indicators
- Expected data includes: height, weight, cholesterol levels, glucose levels, smoking status, alcohol consumption, physical activity, and cardiovascular disease diagnosis

### Output Formats
- **PNG Image Files**: Charts exported as `catplot.png` for categorical visualizations
- **Web-ready HTML**: Display interface for presenting generated visualizations
- **Static File Serving**: Generated charts designed for web display and sharing