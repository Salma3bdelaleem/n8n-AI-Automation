# 💻 Computer Company Chatbot

## 📌 Description
This project is an **AI-powered chatbot** for a computer components company specialized in selling **CPUs & GPUs**.  
Since product prices change frequently, the company cannot display fixed prices on the website.  
To solve this, a **chatbot** was built using the **Gemini API** to provide real-time responses about products and handle purchase requests.  

---

## ⚙️ How It Works
1. **Customer Inquiry**  
   - A customer sends a message through the chatbot on the company’s website.  

2. **AI Processing with Gemini**  
   - The chatbot forwards the customer’s query to **Gemini API**, which retrieves product details (name, description, price) from a **Google Sheet** containing all products and their current prices.  
   - Gemini generates a response tailored to the customer’s request.  

3. **Purchase Handling**  
   - If the customer decides to make a purchase, the chatbot asks for their **name** and **phone number**.  
   - These details are automatically sent via **email** to the shop owner.  
   - The chatbot then confirms to the customer that their details have been forwarded and the owner will contact them shortly to complete the purchase.  

---

## ▶️ Usage
1. Import the workflow JSON into your **n8n instance**.  
2. Configure the required nodes:  
   - **Webhook / Chatbot node** – to capture customer queries.  
   - **Gemini API node** – to process and generate responses.  
   - **Google Sheets node** – to fetch product information (name, price, description).  
   - **Email node** – to send purchase details to the company owner.  
3. Deploy the workflow and connect it to the company’s website chatbot interface.  
4. Test by sending queries about products or initiating a purchase.  

---

## 📊 Sample Conversation

**Customer:**  
*"Hello, I want to know the price of RTX 4070 GPU."*  

**Chatbot (via Gemini):**  
*"The NVIDIA RTX 4070 GPU is currently available for $599. It features 12GB GDDR6X memory and excellent performance for gaming and AI workloads."*  

**Customer:**  
*"Great! I’d like to buy it."*  

**Chatbot:**  
*"Sure! Please provide your name and phone number to proceed."*  

**Customer:**  
*"My name is Ali, and my number is 01012345678."*  

**Chatbot:**  
*"Thank you Ali. Your details have been sent to the store owner. They will contact you soon to complete your purchase."*  

---

## 📂 Files
- `workflow.json` – Exported n8n workflow.  
- Example Google Sheet with product data.  

---

💡 With this automation, the company can provide **dynamic product information**, handle **customer interactions in real time**, and **streamline the purchase process** without updating static website content.
