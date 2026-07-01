# Google Play Review Analyzer

A Python application that analyzes Google Play Store reviews by scraping user feedback, performing sentiment analysis, exporting structured reports to Excel, and visualizing common keywords using WordCloud.

---

# 📖 Project Overview

Understanding user feedback is essential for improving mobile applications.

This project automates the process of collecting and analyzing Google Play reviews for any application using its Play Store URL.

The generated reports help product teams and marketers understand customer opinions and identify common issues.

---

# ✨ Features

- Scrape reviews from any Google Play application
- Extract reviewer information
- Perform sentiment analysis
- Export results to Excel
- Generate WordCloud
- Summarize customer feedback

---

# 🔄 Workflow

1. Enter the Google Play application URL.
2. Scrape reviews.
3. Clean and preprocess the text.
4. Perform sentiment analysis.
5. Export results to Excel.
6. Generate WordCloud visualization.

---

# 📊 Output

The generated Excel report contains:

- Reviewer Name
- Review Text
- Rating
- Sentiment Classification

The project also generates:

- WordCloud
- Sentiment Summary

---

# 🛠️ Technologies

- Python
- Pandas
- Google Play Scraper *(or the library you used)*
- OpenPyXL
- NLTK / TextBlob / Transformers *(حسب المكتبة المستخدمة)*
- WordCloud
- Matplotlib

---

# 📸 Screenshots

## Application URL

![Input](screenshots/Input.png)

## Scraped Reviews

![Reviews](screenshots/Reviews.png)


## Sentiment Analysis

![Sentiment](screenshots/Sentiment.png)


---

# 📂 Project Structure

```
app.py
README.md
requirements.txt
screenshots/
sample_output/
```

---

# 👨‍💻 My Contribution

This project was fully designed and developed by me.

Responsibilities included:

- Google Play review scraping
- Text preprocessing
- Sentiment analysis
- Excel report generation
- WordCloud visualization
- Workflow automation

---

# 🚀 Installation

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

---

# 👤 Author

Karim Maher

Data Science | Machine Learning | Flutter | Digital Marketing