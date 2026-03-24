# 🤖 AI Procurement Automation Agent

An AI-powered automation system that streamlines the procurement of construction materials — from client order intake to quotation email delivery, fully automated.

---

## 📌 Overview

This project automates the end-to-end procurement workflow for construction materials. A client submits an order via a Google Form, and the system:
- Matches the order with the best contractor from a supplier database
- Generates a professional quotation
- Sends it to the client via Gmail
- Updates the order status in Google Sheets

All of this happens in real-time with zero manual intervention.

---

## 🏗️ System Architecture Flow
Client Form → Webhook Trigger → AI Agent → Google Sheets DB
→ Contractor Matching → Quotation Generation
→ Structured Output Parsing → Gmail Automation → Status Update
---

## ⚙️ Core Components

### 1. Order Intake
- Client submits request via Google Form
- Fields captured: `email`, `product_type`, `material`, `quantity`, `location`, `deadline`
- Initial status set to `"new"`

### 2. AI Agent & Contractor Selection
The AI agent fetches contractor data and selects the best match based on:

**Filtering Criteria:**
- `product_type` match
- `material` match
- `contractor_capacity` ≥ requested `quantity`

**Final Selection Priority:**
1. Highest Rating
2. Lowest Price

### 3. Price Calculation
- **Contractor Total** = `price_per_unit` × `quantity`
- **Final Quotation Price** = Contractor Total + **20% Company Margin**

### 4. Automated Communication & Status Update
- AI agent generates a professional quotation email with product type, material, quantity, estimated delivery, and final price
- Email is sent automatically to the client via Gmail integration
- Order status updated from `"new"` → `"quoted"` to prevent duplicate processing

---

## 🚀 Key Benefits

| Feature | Description |
|---|---|
| ⚡ Speed | Real-time processing of client orders |
| 🎯 Efficiency | Automated contractor selection & quotation generation |
| 📧 Communication | Fully automated client email delivery |
| 📊 Visibility | Centralized order tracking via Google Sheets |

---

## 🛠️ Technologies Used

- **n8n** — Workflow automation platform
- **AI Agent with LLM** — Reasoning & contractor matching (OpenRouter)
- **Google Sheets** — Supplier & order database
- **Webhook** — Real-time automation trigger
- **Structured Output Parser** — Converts LLM response to JSON
- **Gmail** — Automated email delivery

---

## 📂 Repository Structure
├── README.md
├── documentation.pdf       # Full project documentation
├── workflow.png            # n8n workflow screenshot
├── email.png               # Sample quotation email
├── order.json              # Sample order payload
└── ordersheet.xlsx         # Sample contractor/order data
---

## 🔮 Future Improvements

- [ ] Order history based contractor ranking
- [ ] Automated contractor confirmation emails
- [ ] Follow-up automation for unconfirmed orders
- [ ] Integration with supplier APIs for real-time pricing

---

## 👨‍💻 Author

**Aditya Jaiswal**  