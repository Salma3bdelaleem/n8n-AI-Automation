# 🍽️ Sentiment Analysis for Restaurant Reviews

## 📌 Description
This project is an **n8n AI automation workflow** that performs sentiment analysis on restaurant customer feedback.  
Customers fill out a form with their **name** and their **opinion** about the food, quality, and service. Once the form is submitted, the workflow triggers an **Ollama model** to analyze the review and classify it into one of three categories:
- ✅ Positive  
- ❌ Negative  
- ⚖️ Neutral  

The result is then stored in an **google sheet**, saving each customer’s name alongside the sentiment output.

---

## ⚙️ How It Works
1. **Form Submission** – A customer submits their name and review through a form.  
2. **AI Analysis** – The review text is sent to the **Ollama model** for sentiment classification.  
3. **Data Storage** – The customer’s name and the sentiment result are automatically recorded in an Excel sheet.  

---

## ▶️ Usage
1. Import the workflow JSON file into your **n8n instance**.  
2. Configure the required nodes:
   - Form node for capturing responses.  
   - Ollama node for sentiment analysis.  
   - Google Sheets node for storing results.  
3. Run the workflow and test it by submitting a form entry.  

---

## 📊 Sample Output Table

| Name    | Review   |
|---------|----------|
| Ali     | Positive |
| Salma   | Neutral  |
| Ramy    | Positive |
| Hassan  | Positive |
| Hala    | Negative |
| Mohamed | Negative |

---

## 📂 Files
- `workflow.json` – The exported n8n workflow.  
- workflow image .  

---

💡 With this automation, restaurant owners can quickly monitor customer satisfaction and gain insights into overall service quality.
