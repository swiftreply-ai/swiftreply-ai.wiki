# System Architecture

SwiftReply-AI follows a modular, scalable architecture combining WhatsApp Cloud API, FastAPI backend,
LLM-based AI engine, serverless infra, and a Next.js dashboard.

---

## 🏗 High-Level Overview

User (WhatsApp)
→ WhatsApp Cloud API  
→ FastAPI Webhook  
→ AI Engine (LLM + Prompts)  
→ Lead DB + Analytics  
→ Next.js Admin Dashboard  
→ AWS Lambda + API Gateway  

---

## 📌 Components

### 1. WhatsApp Cloud API
- Delivers user messages via webhook  
- Sending outbound messages (text, image, docs)  
- Media uploads for catalog response  

### 2. FastAPI Backend
- Webhook receiver  
- WhatsApp message parser  
- AI response generator  
- Lead capture pipeline  
- Analytics provider  

### 3. AI Engine
- Intent classifier  
- Response generator  
- Tone customization  
- Memory handler  

### 4. Database Layer
Options:
- DynamoDB (serverless)  
- MongoDB Atlas (flexible)  

Stores:
- Leads  
- Analytics  
- User sessions  
- Settings  

### 5. Dashboard (Next.js)
- Lead management  
- Analytics & charting  
- Business profile settings  
- Catalog & pricing manager  

### 6. AWS Infrastructure
- Lambda for backend  
- API Gateway for webhooks  
- CloudWatch logs  
- S3 for dashboard hosting (optional)  

---

## 📊 Architecture Diagram
*(Add your architecture.png here)*

