# Customer Churn Prediction using Machine Learning 

**Customer churn directly impacts revenue in subscription-based businesses.**
**This project builds a machine learning pipeline to predict customer churn by analyzing historical customer data and behavioral patterns.**

**The system converts raw customer data into actionable business insights by identifying customers who are most likely to cancel their subscription.**

# Business Problem

Acquiring new customers is more expensive than retaining existing ones.
Businesses need a reliable way to identify:

**1.Which customers are likely to churn**

**2.What behavioral patterns lead to churn**

This project provides a predictive ML model that helps companies proactively reduce customer loss.

# Dataset
**The dataset contains 963 customer records with demographic, behavioral, subscription, and engagement-related attributes used to improve churn prediction accuracy**
The dataset contains customer-level information such as:

| Feature                      | Description                                                 |
| ---------------------------- | ----------------------------------------------------------- |
| **AccountAge**               | Duration (in months) the customer has been with the service |
| **MonthlyCharges**           | Monthly subscription cost                                   |
| **TotalCharges**             | Total amount paid by the customer                           |
| **SubscriptionType**         | Type of subscription plan                                   |
| **PaymentMethod**            | Mode of payment                                             |
| **PaperlessBilling**         | Whether paperless billing is enabled                        |
| **ContentType**              | Type of content mostly consumed                             |
| **MultiDeviceAccess**        | Whether multiple devices are used                           |
| **DeviceRegistered**         | Registered device type                                      |
| **ViewingHoursPerWeek**      | Weekly viewing activity                                     |
| **AverageViewingDuration**   | Average session duration                                    |
| **ContentDownloadsPerMonth** | Monthly downloads                                           |
| **GenrePreference**          | Preferred content genre                                     |
| **UserRating**               | Customer satisfaction score                                 |
| **SupportTicketsPerMonth**   | Number of support issues                                    |
| **Gender**                   | Customer gender                                             |
| **WatchlistSize**            | Number of saved shows/movies                                |
| **ParentalControl**          | Whether parental control is enabled                         |
| **SubtitlesEnabled**         | Subtitle usage                                              |
| **CustomerID**               | Unique customer identifier                                  |
| **Churn**                    | Target variable (Yes / No)                                  |

The target variable is Churn, which indicates whether the customer left the service.

# Technologies Used

**1. Python**

**2. Pandas & NumPy — Data processing**

**3. Matplotlib & Seaborn — Data visualization**

**4.Scikit-learn — Machine learning models**

 # Data Preparation & Analysis

**The following steps were performed:**

**1. Removed irrelevant identifiers such as Customer ID**

**2. Cleaned and validated the data**

**3. Performed exploratory data analysis (EDA)**

**4. Analyzed churn trends and customer behavior**

**5. Prepared features for ML model training**

# Machine Learning Pipeline

**The project follows a complete ML workflow:**

**1. Data preprocessing**

**2. Feature selection**

**3. Train-test split**

**4. Model training**

**5. Performance evaluation**

# The trained model classifies customers as:

**1. High-risk churn customers**

**2. Low-risk churn customers**

# Results
**Model achieved strong performance with Training Accuracy = 0.998, Testing Accuracy = 0.993, and ROC-AUC Score = 0.9827,
demonstrating excellent generalization.**

**The model successfully identifies customers who are likely to leave, allowing businesses to take preventive actions such as:**

**1. Personalized offers**

**2.Targeted customer engagement**

**3.Improved customer support**
