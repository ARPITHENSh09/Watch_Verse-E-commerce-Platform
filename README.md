![Uploading Screenshot 2026-12-24 at 8.01.32 PM.png…]()
<img width="1470" height="945" alt="Screenshot 2026-12-24 at 7 58 27 PM" src="https://github.com/user-attachments/assets/467d55a0-fa3a-457b-bdcc-3c31a04e1205" />
# ⌚ WatchVerse - AI-Powered E-commerce Platform

WatchVerse is a premium watch e-commerce website featuring an integrated AI shopping assistant built with FastAPI, PostgreSQL, and Ollama.

## 🚀 Features
- **Premium Storefront:** Modern UI built with Jinja2, Tailwind CSS, and Stitch (Home, Watches, Product Details, Cart, Checkout).
- **Full E-commerce Flow:** Add to cart, update quantity, remove items, and place orders (Mock COD Checkout).
- **AI Shopping Assistant (Ollama + Qwen2.5-coder):**
  - Chat with the AI in natural language.
  - The AI can directly Add/Remove items from your cart.
  - The AI can redirect you to the checkout page automatically.

## 🛠️ Tech Stack
- **Backend:** FastAPI, Python, SQLModel
- **Database:** PostgreSQL (running via Docker)
- **Frontend:** Jinja2 Templating, HTML, Tailwind CSS, Vanilla JS
- **AI Integration:** Ollama (Local LLM - `qwen2.5-coder:1.5b`)

## 📸 Screenshots

### Home Page
<img width="1920" alt="WatchVerse Home Page" src="/Users/knoxx/Documents/internship project/Watch_Verse-E-commerce-Platform/img/home-page.jpg" />


### AI Chatbot (Cart Update)
<img width="1920" alt="WatchVerse AI Chatbot Cart Update" src="/Users/knoxx/Documents/internship project/Watch_Verse-E-commerce-Platform/img/ai-chatbot-cart.jpg" />


## ⚙️ How to Run Locally

1. **Start Database (Docker):**
   ```bash
   docker compose up -d db
    
Install Dependencies:
 ```bash
 cd backend
 uv sync
 ```
Run Backend Server:

```bash
uv run fastapi dev app/main.py
```
Start AI Model (Ollama):
Open a new terminal and run:

```bash
ollama run qwen2.5-coder:1.5b
```
Access the App:
Open your browser and go to http://127.0.0.1:8000

📌 Note
The AI assistant uses a local Ollama model. For cloud deployments, the AI model may need to be swapped to a cloud API (like Groq) due to RAM limitations.

