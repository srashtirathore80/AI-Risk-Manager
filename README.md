# 🛡️ AI Risk Manager – Fraud Shield

## 📌 Project Overview

AI Risk Manager – Fraud Shield is a web-based fraud risk assessment system designed to identify potentially suspicious financial transactions using a rule-based risk scoring algorithm.

The system evaluates transaction details such as amount, location, device type, and transaction time to calculate a risk score and classify transactions into different risk levels.

## 🎯 Objectives

- Identify potentially suspicious transactions.
- Calculate transaction risk scores.
- Detect unusual transaction patterns.
- Provide a simple and understandable risk assessment interface.

## ✨ Features

- Transaction amount validation.
- Large transaction detection.
- International location detection.
- Unknown device detection.
- Unusual transaction time detection.
- Automatic risk score calculation.
- Low, Medium, and High risk classification.
- Displays reasons behind the risk assessment.

## ⚙️ Technologies Used

- HTML – Structure of the application.
- CSS – User interface and styling.
- JavaScript – Risk calculation and detection logic.

## 🧠 Risk Assessment Algorithm

The system uses a rule-based scoring mechanism.

| Risk Condition | Risk Points |
|---|---:|
| Transaction amount greater than ₹50,000 | +40 |
| International location | +35 |
| Unknown device | +20 |
| Unusual transaction time | +15 |

The total risk score is calculated based on the detected conditions.

## 📊 Risk Classification

The system classifies transactions into three categories:

- Low Risk
- Medium Risk
- High Risk

The classification is based on predefined risk score thresholds.

## 🚀 How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/srashtirathore80/AI-Risk-Manager.git
   ```

2. Open the project folder.
3. Open `index.html` in your web browser.
4. Enter the transaction details.
5. Click the analysis button to view the risk assessment.

## 🔮 Future Improvements

- Integrate machine learning for advanced fraud detection.
- Add transaction history.
- Connect a database for storing transaction records.
- Improve risk analysis using real-world transaction datasets.

## 👩‍💻 Author

**Srashti Rathore**

GitHub: [@srashtirathore80](https://github.com/srashtirathore80)

---

⭐ If you find this project interesting, consider giving this repository a star!
