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
