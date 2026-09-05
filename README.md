# NL2SQL-Assistant

This project is a **Text-to-SQL natural language** interface. It allows you to upload your own CSV/Excel files, query them in plain English, and get results using SQL under the hood.

The app runs in **Google Colab** and launches a **Streamlit UI** exposed via ngrok.
It uses Groq models (e.g., gemma2-9b-it) to generate safe SQL queries for SQLite.

---

## ✨ What it does

* Upload a `.csv` or `.xlsx` file (e.g., customers, sales, logs).
* The file gets turned into a SQLite table on the fly.
* Ask a question like:

  * *“Top 10 cities by count of customers?”*
  * *“List all customers from India with their company names.”*
* The app auto-generates a SQL query, runs it, and shows you the results.

No SQL knowledge needed — though you can peek at the generated queries if you’re curious!

---

## 🚀 How to run

1. Clone this repo:

   ```bash
   git clone https://github.com/divyanshis24/Natural-Language-SQL-Assistant.git
   cd Natural-Language-SQL-Assistant
   ```
2. Open the notebook `nl2sqlkn.ipynb` in **Google Colab**.
3. Install dependencies in the first cell:

   ```python
   !pip install -q streamlit pyngrok groq pandas==2.2.2 openpyxl sqlite-utils
   ```
4. Add your keys inside the notebook:

   ```python
   import os
   os.environ["GROQ_API_KEY"] = "your_groq_key"
   os.environ["NGROK_AUTH_TOKEN"] = "your_ngrok_token"   # optional
   ```
5. Run the notebook. It will:

   * write a `app.py` file,
   * start Streamlit,
   * and show you a **Public URL** from ngrok.

Click it and you’re live.

---

## 🧪 Example queries

On the sample dataset (`customers-1000.csv`), you can try:

* *“How many customers per country?”*
* *“Top 10 companies by number of customers.”*
* *“Show first 5 customers from India.”*

---

## 🖼️ Screenshots

Some quick shots of the app in action:

![UI](1s.png)
![Generated SQL](2l.png)
![Results](3pr.png)
![Schema](4f.png)

---

## 🔒 A quick note on keys

* Keep your **Groq API key** in `os.environ` (don’t hardcode into code if pushing to GitHub).
* Same for **ngrok token** (if you want more stable tunnels).
* The ngrok URL is temporary and private — it won’t show up in Google search results.
