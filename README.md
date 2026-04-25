**Smart Farmer Price Advisor (Machine Learning Project)**

**Overview**

The Smart Farmer Price Advisor is a machine learning-based application designed to assist farmers in making informed decisions about selling their crops.

The system analyzes historical mandi (market) data and predicts future crop prices for the next 7 days. Based on these predictions, it provides actionable recommendations such as:

*   Sell immediately
*   Wait for better prices
*   Be cautious due to potential risk

This project integrates data preprocessing, feature engineering, and predictive modeling with a simple and accessible user interface.

**Problem Statement**

Farmers often face uncertainty in crop pricing due to:

*   Market fluctuations
*   Lack of access to predictive insights
*   Dependency on intermediaries

The objective of this project is to:

*   Provide data-driven price predictions
*   Reduce uncertainty in selling decisions
*   Deliver a simple tool usable by non-technical users

**Key Features**

**1\. 7-Day Price Forecasting**

*   Predicts crop prices for the next 7 days using machine learning
*   Uses iterative forecasting based on previous predictions

**2\. State-wise Crop Selection**

*   Displays only relevant crops for each state (North India)
*   Prevents incorrect or unrealistic crop selections

**3\. Decision Support System**

Based on predicted price trends:

*   SELL NOW → Significant price increase expected
*   WAIT → Moderate increase expected
*   RISK → Price may decline

**4\. Data Visualization**

*   Displays:
    *   Last 30 days price trend
    *   7-day forecast
*   Built using Plotly for clear interpretation

**5\. Data Cleaning and Preprocessing**

*   Missing values removed
*   Outliers handled using Interquartile Range (IQR)
*   Feature engineering includes:
    *   Month extraction
    *   Previous price (lag feature)

**6\. User Interface**

*   Built using Gradio
*   Simple workflow:
    1.  Upload dataset
    2.  Select state
    3.  Select crop
    4.  View prediction and decision

**Machine Learning Approach**

**Model Used**

*   Random Forest Regressor

**Reason for Selection**

*   Handles non-linear relationships effectively
*   Robust to noise in data
*   Suitable for tabular datasets

**Features Used**

*   Encoded State
*   Encoded Crop
*   Month
*   Previous Price

**Forecasting Technique**

*   Iterative prediction approach:
    *   Each predicted value is used as input for the next step
    *   Generates a 7-day forecast

**Dataset Information**

**Dataset Fields**

| Column Name | Description |
| --- | --- |
| State | Name of the state |
| Commodity | Crop name |
| Arrival_Date | Date of entry |
| Modal_Price | Market price |

**Data Source**

Agricultural mandi datasets containing historical price data.

**Preprocessing Steps**

*   Converted date column to datetime format
*   Removed null values
*   Applied IQR-based outlier removal
*   Created lag feature (prev\_price)

**Supported Regions**

This project currently focuses on North India:

*   Haryana
*   Punjab
*   Uttar Pradesh
*   Rajasthan
*   Himachal Pradesh
*   Uttarakhand
*   Delhi

Each state includes only its major crops based on real-world agricultural patterns.

**Installation and Setup**

**Step 1: Clone the Repository**

git clone https://github.com/your-username/Farmer-Price-Prediction.git

cd Farmer-Price-Prediction

**Step 2: Install Dependencies**

pip install -r requirements.txt

**Step 3: Run the Application**

python app.py

**Application Workflow**

1.  Upload the CSV dataset
2.  Select a state
3.  Select a crop
4.  View:
    *   Current price
    *   7-day forecast
    *   Decision recommendation

**Example Output**

Crop: Mustard  
State: Haryana

Current Price: 6200  
After 7 Days: 6590

Decision: WAIT

**Limitations**

*   Model performance depends on data quality
*   Does not include external factors such as weather or supply-demand variations
*   Limited to selected states

**Future Improvements**

*   Integration of deep learning models (LSTM) for time-series forecasting
*   Inclusion of weather and seasonal data
*   Mandi-level predictions
*   Deployment as a web application
*   Mobile-friendly interface

**Learning Outcomes**

This project demonstrates:

*   Data preprocessing and cleaning techniques
*   Feature engineering
*   Machine learning model development
*   Time-series forecasting concepts
*   Building interactive user interfaces using Gradio
*   End-to-end machine learning project workflow

**Author**

Jiten Hudda  
B.Tech CSE (Artificial Intelligence)  
Amity University Punjab

**Conclusion**

This project illustrates how machine learning can be applied to real-world agricultural challenges by providing actionable insights that support better decision-making for farmers.
