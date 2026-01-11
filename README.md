# ML-Based Soil Properties Prediction

Machine Learning model to predict soil parameters using LUCAS soil dataset combined with satellite-derived features from Sentinel-1 and Sentinel-2.

## 🎯 Project Overview

This project builds a machine learning model to predict soil parameters such as **Nitrogen (N)**, **Organic Carbon (OC)**, **Phosphorus (P)**, and **Potassium (K)** using a combination of soil survey data and satellite-derived features from Sentinel satellites. The predictions aim to provide near real-time soil intelligence that can support precision agriculture.

### Key Objectives
- Predict soil chemical properties using satellite data
- Combine LUCAS 2018 soil survey with Sentinel-1 SAR features
- Develop scalable ML pipeline for soil parameter prediction
- Support precision agriculture with near real-time soil intelligence

## 📁 Project Structure

```
soil_prediction/
├── data/
│   ├── raw/                              # Original datasets
│   │   ├── LUCAS-SOIL-2018.csv          # Main LUCAS soil dataset
│   │   ├── LUCAS-SOIL-2018.shp          # Spatial data files
│   │   ├── BulkDensity_2018_final-2.csv # Additional soil properties
│   │   └── LUCAS2018_*.csv              # Supplementary datasets
│   └── processed/                        # Processed datasets (generated)
├── notebooks/                           # Jupyter notebooks (workflow sequence)
│   ├── 01_satellite_feature_extraction.ipynb
│   ├── 02_lucas_satellite_data_merger.ipynb
│   ├── 03_data_cleaning_missing_values.ipynb
│   ├── 04_final_data_preparation_export.ipynb
│   └── 05_machine_learning_model_development.ipynb
├── outputs/                             # Generated outputs
│   ├── lucas_2018_clean.csv            # Cleaned LUCAS data
│   ├── lucas_2018_final_features_cleaned.csv # SAR features
│   ├── lucas_2018_final_merged_closest.csv   # Merged dataset
│   └── N_predictions.csv               # Final predictions
├── requirements.txt                     # Python dependencies
└── README.md                           # This file
```

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Google Earth Engine account
- Google Colab (recommended) or Jupyter Notebook
- Google Drive access

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd soil_prediction
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Set up Google Earth Engine**
```bash
earthengine authenticate
```

4. **Configure environment**
- Copy `.env.example` to `.env`
- Update paths and credentials as needed

## 📊 Dataset Information

### LUCAS 2018 Soil Dataset
- **Source**: European Commission LUCAS soil survey
- **Total samples**: ~18,983 soil sample points
- **Coverage**: European Union
- **Parameters**: pH, EC, OC, CaCO3, P, N, K, and more
- **Access**: Publicly available via official LUCAS portal

### Satellite Data
- **Sentinel-1 (SAR)**: VH, VV polarizations, VV/VH ratio
- **Sentinel-2 (Optical)**: Attempted but unavailable for 2018 survey dates
- **Processing**: Google Earth Engine
- **Temporal window**: ±7 days from soil survey date
- **Spatial buffer**: 20m around each sampling point

## 🔄 Workflow Pipeline

### Step 1: Satellite Feature Extraction
**Notebook**: `01_satellite_feature_extraction.ipynb`

- Extract SAR features from Sentinel-1 using Google Earth Engine
- Process ~18,983 soil sampling points
- Generate temporal matches within ±7 days of survey dates
- **Output**: `lucas_2018_final_features_cleaned.csv`

### Step 2: Data Merging
**Notebook**: `02_lucas_satellite_data_merger.ipynb`

- Merge LUCAS soil data with SAR features
- Implement closest temporal matching algorithm
- Handle missing values and data alignment
- **Output**: `lucas_2018_final_merged_closest.csv`

### Step 3: Data Cleaning
**Notebook**: `03_data_cleaning_missing_values.ipynb`

- Remove rows with missing critical values
- Handle outliers and data quality issues
- Standardize data formats and types
- **Output**: Cleaned dataset ready for modeling

### Step 4: Final Data Preparation
**Notebook**: `04_final_data_preparation_export.ipynb`

- Feature engineering (spatial coordinates transformation)
- Final data validation and export
- Prepare datasets for machine learning
- **Output**: Model-ready datasets

### Step 5: Machine Learning Model Development
**Notebook**: `05_machine_learning_model_development.ipynb`

- Train Random Forest Regressor
- Evaluate model performance
- Generate predictions and visualizations
- **Output**: `N_predictions.csv`

## 🤖 Model Performance

### Nitrogen (N) Prediction Results
- **R² Score**: 0.652
- **RMSE**: 2.302
- **MAE**: 1.166
- **Model**: Random Forest Regressor
- **Features**: SAR (VH, VV, VV/VH) + Spatial coordinates

### Key Findings
- Sentinel-1 SAR features are crucial predictors for soil nitrogen
- Spatial coordinates (latitude/longitude) provide significant predictive power
- VH and VV polarizations show strong correlation with soil properties
- Model performs well for nitrogen prediction but struggles with other parameters due to data sparsity

## 📈 Results and Outputs

### Generated Files
1. **`lucas_2018_clean.csv`**: Preprocessed LUCAS soil data
2. **`lucas_2018_final_features_cleaned.csv`**: Extracted SAR features
3. **`lucas_2018_final_merged_closest.csv`**: Merged soil and satellite data
4. **`N_predictions.csv`**: Final nitrogen predictions with metadata

### Prediction Format
```csv
sample_id,latitude,longitude,predicted_value,actual_value,model_type,date
14475,53.45922845,19.98692132,1.385,1.4,RandomForest,2025-10-26
```

## 🛠️ Technical Details

### Dependencies
```
earthengine-api>=0.1.300
pandas>=1.3.0
numpy>=1.21.0
scikit-learn>=1.0.0
matplotlib>=3.4.0
seaborn>=0.11.0
jupyter>=1.0.0
```

### Hardware Requirements
- **RAM**: Minimum 8GB (16GB recommended)
- **Storage**: 5GB free space
- **Internet**: Required for Google Earth Engine API calls

### Processing Statistics
- **Total soil samples**: 18,983
- **SAR features extracted**: 7,455 points
- **Final merged dataset**: 7,455 rows
- **Training samples**: ~5,964 (80%)
- **Test samples**: ~1,491 (20%)

## 🔍 Key Challenges and Solutions

### Challenge 1: Sentinel-2 Data Unavailability
- **Problem**: No Sentinel-2 optical data available for 2018 survey dates
- **Solution**: Proceeded with Sentinel-1 SAR features only
- **Impact**: Limited feature set but still achieved good performance

### Challenge 2: Temporal Alignment
- **Problem**: Exact date matching between soil surveys and satellite passes
- **Solution**: Implemented closest temporal matching within ±7 days
- **Result**: Successfully matched 7,455 out of 18,983 points

### Challenge 3: Missing Values
- **Problem**: Sparse soil parameter values (especially OC, P, K)
- **Solution**: Focused on Nitrogen (N) with best data availability
- **Outcome**: Achieved R² = 0.652 for nitrogen prediction

## 🔮 Future Improvements

1. **Expand Satellite Data Sources**
   - Include Landsat imagery
   - Add MODIS vegetation indices
   - Incorporate weather data

2. **Advanced Feature Engineering**
   - Temporal aggregation of satellite features
   - Topographic variables (elevation, slope)
   - Soil texture and land use data

3. **Model Enhancement**
   - Deep learning approaches
   - Ensemble methods
   - Multi-target prediction

4. **Validation and Deployment**
   - Cross-validation with independent datasets
   - Real-time prediction pipeline
   - Web-based prediction interface

## 📚 References

- LUCAS Soil Survey: [European Commission LUCAS](https://ec.europa.eu/eurostat/web/lucas)
- Google Earth Engine: [GEE Documentation](https://developers.google.com/earth-engine)
- Sentinel Satellites: [ESA Copernicus Programme](https://www.copernicus.eu/en)

---

**Note**: This project demonstrates the integration of satellite remote sensing with machine learning for soil property prediction. The methodology can be adapted for other soil parameters and geographic regions with appropriate data availability.