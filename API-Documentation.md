# API Documentation

This document covers all backend routes exposed by the FastAPI service.

---

## 🔔 1. Webhook

### **POST /webhook**
Receives incoming WhatsApp messages.

**Payload:**
- sender_id  
- message_text  
- message_type  
- timestamp  

**Response:**  
`{ "status": "received" }`

---

## 🔍 2. AI Processing

### **POST /ai/respond**
Generates AI reply based on:
- user message  
- intent  
- conversation history  

**Response:**
 {
  "reply": "Sure! Here’s our updated price list...",
  "intent": "price_request"
 }

---

## 📨 3. WhatsApp Sender

### **POST /whatsapp/send**
Sends text or media messages to the user.

---

## 💾 4. Leads

### **GET /leads**
Fetch list of leads.

### **POST /leads**
Store a new lead.

### **GET /leads/export**
Exports CSV file.

---

## 📈 5. Analytics

### **GET /analytics**
Returns:
- daily lead count  
- weekly aggregate  
- monthly summary  

