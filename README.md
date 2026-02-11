# 🚴 Excel Bike Sales Dashboard

An interactive Excel dashboard analyzing bike sales data with comprehensive data cleaning, transformation, and visualization capabilities.

## 📊 Project Overview

This project demonstrates advanced Excel skills through a complete data analysis workflow—from raw data cleaning to interactive dashboard creation. The dashboard provides insights into bike sales performance across different demographics, regions, and customer segments.

## ✨ Features

- **Interactive Dashboard**: Dynamic visualizations with slicers and filters
- **Data Cleaning Pipeline**: Comprehensive data preparation and transformation
- **Multi-Sheet Architecture**: Organized workbook structure for maintainability
- **Age Group Analysis**: Customer segmentation based on age demographics
- **Sales Performance Metrics**: Key insights into purchasing patterns

## 🛠️ Data Cleaning & Transformation Process

### 1. Data Quality Improvements
- **Duplicate Removal**: Eliminated redundant records to ensure data accuracy
- **Text Standardization**: Applied `PROPER()` function for consistent capitalization
- **Whitespace Cleanup**: Used `TRIM()` combined with `PROPER()` for clean text data
- **Data Type Corrections**: 
  - Converted date fields to Short Date format
  - Transformed salary data from currency text to numeric values
  - Removed currency symbols for proper calculations

### 2. Data Standardization
- **Political Affiliation**: Normalized variations (e.g., "republican" → "Republicans") using Find & Replace
- **Status & Gender Fields**: Standardized categorical values
- **Column Management**: Removed unnecessary columns (prior column deleted)
- **Value Preservation**: Converted formulas to static values where appropriate

### 3. Feature Engineering
- **Age Grouping**: Created age brackets using nested IF statements for demographic analysis
  - Young Adults
  - Middle-Aged
  - Seniors

## 📁 Workbook Structure

```
📊 Bike-Sales-Dashboard.xlsx
├── 📋 Original Data (OG Data)    # Raw, unmodified dataset
├── 🔧 Working Sheet              # Data cleaning & transformation workspace
├── 📊 Pivot Tables               # Summary tables and aggregations
└── 📈 Dashboard                  # Interactive visualization layer
```

## 📈 Dashboard Components

The dashboard includes:
- **Sales by Demographics**: Age, gender, and regional breakdowns
- **Performance Metrics**: Key sales indicators and trends
- **Interactive Filters**: Dynamic slicers for custom analysis
- **Visual Charts**: Multiple chart types for comprehensive insights

## 🎯 Key Insights Delivered

- Customer purchasing patterns by age group
- Gender-based sales analysis
- Regional performance comparison
- Salary correlation with bike purchases
- Demographic trends and segments

## 💡 Skills Demonstrated

- **Data Cleaning**: Removing duplicates, standardizing formats, handling missing data
- **Excel Functions**: PROPER(), TRIM(), nested IF statements
- **Pivot Tables**: Creating multi-dimensional summaries
- **Data Visualization**: Chart creation and dashboard design
- **Workflow Organization**: Multi-sheet workbook management
- **Best Practices**: Preserving original data, documentation, version control

## 🚀 Getting Started

1. **Download** the Excel file from this repository
2. **Open** in Microsoft Excel (2016 or later recommended)
3. **Enable Editing** if prompted
4. **Navigate** to the Dashboard sheet
5. **Interact** with slicers and filters to explore the data

## 📋 Requirements

- Microsoft Excel 2016 or later
- Basic understanding of Excel functions and pivot tables

## 🔍 Analysis Workflow


A[Raw Data] --> B[Remove Duplicates]
B --> C[Text Standardization]
C --> D[Data Type Conversion]
D --> E[Feature Engineering]
E --> F[Pivot Tables]
F --> G[Dashboard Visualization]



---

⭐ **If you find this project helpful, please consider giving it a star!**
