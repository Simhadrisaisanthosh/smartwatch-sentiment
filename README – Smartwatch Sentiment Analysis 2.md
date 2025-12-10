README – Smartwatch Sentiment Analyzer (TextBlob Version)

Project Title

Smartwatch Sentiment Analyzer using NLP and Streamlit

Project Overview

This project is a simple web-based application that analyzes the sentiment of smartwatch reviews.
The user enters a review, and the system classifies it into one of the following:

Positive

Negative

Neutral

The project uses TextBlob, a Python NLP library, for sentiment analysis and Streamlit for creating the user interface.

This version does not use any external API or AI model.

Technologies Used

Python

Streamlit

TextBlob

File Information

main.py → Contains the complete TextBlob-based sentiment analyzer

README.md → Documentation for understanding and running the project

How to Install and Run
1️⃣ Install dependencies

Run the following commands:

pip install streamlit textblob

2️⃣ Download TextBlob corpora (only first time)
python -m textblob.download_corpora

3️⃣ Run the application
streamlit run main.py


A browser window will open showing the Smartwatch Sentiment Analyzer.

How It Works

User enters a smartwatch review in the text area

TextBlob calculates two values:

Polarity (range −1 to 1)

Subjectivity (range 0 to 1)

Based on polarity:

Polarity > 0.1 → Positive

Polarity < -0.1 → Negative

Otherwise → Neutral

The app displays the sentiment and the numerical scores

Example

Input:
“The watch is very smooth and responsive, totally worth it.”

Output:

Sentiment: Positive

Polarity: 0.56

Subjectivity: 0.68

Features

Simple and clean UI

Fast sentiment analysis

Works offline (no internet required)

No external API involved

Suitable for smartwatch review analysis

Future Improvements

Add visual charts for results

Support for multiple reviews at once

Improve accuracy with additional NLP models

Add multilingual support