# Detecting-Phishing-URLs-Using-Machine-Learning-Techniques


## Project Overview
This project aims to build a machine learning model to detect phishing URLs based on various URL features such as length, presence of special characters, use of IP addresses, number of subdomains, and other lexical and structural patterns commonly associated with phishing attempts.


## Dataset
- Phishing URLs obtained from [PhishTank](https://www.phishtank.com/) and other open sources.
- Legitimate URLs sourced from Alexa Top Sites dataset
- Combined dataset contains X samples (replace with actual number)

  ## Feature Extraction
  - URL length
  - Number of dots and special characters
  - Presence of HTTPS
  - Domain and subodomain lengths


  ## model Used
  - Logistic Regression
  - Suppport Vector Machine(SVM)
  - Random Forest performed Classifier
 
  ## Evaluation
  - Models evaluated using accuracy, precision, recall, and f1-score
  - Random Forest performed best with X% accuracy (replace with results)
 
  ## Conclusion
  The project demonstrates simple URL-based features combined with machine learning models can effectively distinguish between phishing and legitimate URLs. Among the models tested, the Random Forest classifier achieved the highest performance, indicating its robustness in handling diverse URL patterns. This approach offers a lightweight, efficient solution for real-time phishing detection, making it a practical option for browser extensions, email filters, and cybersecurity tools. Future work could involve incorporating more advanced features such as WHOIS data, content-based signals, or deep learning techniques for further accuracy improvements.


  ## How to run
  1. Clone repository
  2. Install dependencies: pip install -r requirements.txt
  3. Run features_extraction.py to prepare data
  4. Run train_model.py to train and evaluate models

## Contact
Shamar Weekes- weekesshamar38@gmail.com
GitHub:github.com/Shamar12334
