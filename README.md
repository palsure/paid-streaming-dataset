# Paid Video Streaming Services - Analytics & Predictions

This folder contains comprehensive analysis of **paid video streaming services** worldwide, including market leaders, competitive landscape, demographic analytics, engagement metrics, ARPU insights, historical growth trends, and 5-year growth predictions using LLM-powered analysis.

## 📁 Files

- `paid_video_streaming_analytics.ipynb` - Main Jupyter notebook with all analysis and visualizations
- `paid_video_streaming_services.csv` - Dataset containing paid video streaming services data
- `paid_video_growth_predictions.csv` - Generated file with 5-year growth predictions (created after running notebook)
- `paid_video_market_summary.csv` - Generated file with market summary statistics (created after running notebook)
- `requirements.txt` - Python package dependencies

## 🚀 Setup Instructions

### Prerequisites

- Python 3.9 or higher
- pip (Python package manager)
- Jupyter Notebook or JupyterLab

### Step 1: Create Virtual Environment (Recommended)

```bash
# Navigate to the project root directory
cd /path/to/streaming-dataset

# Create virtual environment (if not already created)
python3 -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate
# On Windows:
# venv\Scripts\activate
```

### Step 2: Install Dependencies

```bash
# Navigate to the paid folder
cd paid

# Install required packages
pip install -r requirements.txt
```

### Step 3: Set Up OpenAI API Key (Optional)

For LLM-powered analysis, you'll need an OpenAI API key. If you don't have one, the notebook will use mock responses.

```bash
# Set environment variable (macOS/Linux)
export OPENAI_API_KEY="your-api-key-here"

# Set environment variable (Windows)
# set OPENAI_API_KEY=your-api-key-here
```

Or create a `.env` file in the project root:
```
OPENAI_API_KEY=your-api-key-here
```

## 📊 Running the Analysis

### Option 1: Using Jupyter Notebook

```bash
# Make sure you're in the paid folder
cd paid

# Start Jupyter Notebook
jupyter notebook

# Open paid_video_streaming_analytics.ipynb in your browser
```

### Option 2: Using JupyterLab

```bash
# Make sure you're in the paid folder
cd paid

# Start JupyterLab
jupyter lab

# Open paid_video_streaming_analytics.ipynb in JupyterLab
```

### Option 3: Using VS Code

1. Open VS Code
2. Install the Jupyter extension if not already installed
3. Open `paid_video_streaming_analytics.ipynb`
4. Select the Python interpreter (use the venv if you created one)
5. Run cells sequentially

## 📈 Notebook Contents

The notebook includes the following sections:

1. **Data Loading & Preprocessing**
   - Load paid video streaming services dataset
   - Data cleaning and type conversion
   - Calculate revenue metrics

2. **Market Overview & Key Metrics**
   - Total services and subscribers
   - Revenue metrics (monthly and annual)
   - ARPU (Average Revenue Per User) analysis
   - Churn analysis
   - Top services by subscribers
   - Pricing statistics

3. **Visualizations**
   - Top services by subscribers
   - Services by type and category
   - Subscriber distribution
   - Price distribution
   - ARPU distribution
   - Churn rate distribution
   - Engagement clusters
   - Revenue vs subscribers scatter plot

4. **Demographic & Device Analytics**
   - Age group distribution
   - Device OS distribution (Android, iOS, Web, Smart TV, Gaming Consoles, etc.)

5. **Historical Growth Analysis (2020-2024)**
   - Overall market growth trends
   - Top 5 services historical growth

6. **Country-by-Country Analysis**
   - Top 10 services for major countries (US, UK, India, China, Australia, Brazil, etc.)
   - Visualizations by country
   - Includes global services (Netflix, Amazon Prime Video, Disney+, etc.) in all country lists

7. **LLM-Powered Market Analysis**
   - Global market analysis with country insights
   - Country-specific analysis for major markets (US, India, China, UK, Australia)
   - Strategic recommendations with region-specific strategies

8. **Growth Predictions (5-Year Forecast)**
   - Predictive model for subscriber growth
   - ARPU projections
   - Revenue projections
   - Visualizations of current vs predicted metrics
   - Market size predictions

9. **Export Results**
   - Export growth predictions to CSV
   - Export top services by country to CSV
   - Export market summary to CSV

## 📤 Output Files

After running the notebook, the following files will be generated:

- `paid_video_growth_predictions.csv` - 5-year growth predictions for all services
- `paid_video_top_services_by_country.csv` - Top 10 services ranked by country
- `paid_video_market_summary.csv` - Market summary statistics

## 🔧 Troubleshooting

### Issue: FileNotFoundError for CSV file

**Solution**: Make sure you're running the notebook from the `paid/` directory, or update the file path in the notebook to use the correct relative path.

### Issue: OpenAI API Key Error

**Solution**: 
- If you don't have an API key, the notebook will use mock responses (this is fine for demonstration)
- If you have an API key, make sure it's set as an environment variable: `export OPENAI_API_KEY="your-key"`

### Issue: Import Errors

**Solution**: 
- Make sure you've activated your virtual environment
- Reinstall dependencies: `pip install -r requirements.txt --upgrade`

### Issue: Matplotlib Style Warnings

**Solution**: The notebook handles this automatically by falling back to default styles if seaborn styles aren't available.

### Issue: Netflix/Amazon Prime Video Missing from Country Lists

**Solution**: This has been fixed! Global services are now automatically included in all country-specific top 10 lists.

## 📝 Notes

- The notebook uses mock LLM responses if OpenAI API key is not set
- All visualizations are generated using matplotlib and seaborn
- The analysis includes both global and country-specific insights
- Historical data spans from 2020 to 2024
- Predictions are based on growth models that consider:
  - Service type (VOD, Sports, Live TV, Specialty, Regional)
  - Years since launch
  - Current subscriber base
  - Churn rates
  - Market maturity

## 🎯 Key Features

- **Comprehensive Market Analysis**: Covers 78+ paid video streaming services globally
- **Country-by-Country Insights**: Top 10 services for 17+ major countries
- **LLM-Powered Analysis**: Strategic insights using OpenAI GPT-4 (with fallback to mock responses)
- **Growth Predictions**: 5-year forecasts based on historical trends and service characteristics
- **Rich Visualizations**: Multiple charts and graphs for data exploration
- **Export Capabilities**: Generate CSV files for further analysis

## 🤝 Contributing

If you find any issues or have suggestions for improvements, please feel free to contribute!

## 📄 License

This project is for educational and analytical purposes.

