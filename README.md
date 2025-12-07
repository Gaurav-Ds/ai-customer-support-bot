# AI-Powered Customer Support Chatbot

## 🔥 Overview
An intelligent customer support chatbot powered by DeepSeek-R1 (via Ollama) that provides automated customer service by matching user queries with FAQ responses. Built with both a FastAPI REST API and a Gradio web interface, this tool is perfect for businesses looking to automate customer support, reduce response times, and provide 24/7 assistance.

The application demonstrates production-ready conversational AI integration with FAQ matching capabilities, making it ideal for e-commerce platforms, SaaS companies, and service providers.

## 🎯 Key Features
- **Intelligent FAQ Matching**: Uses DeepSeek-R1 to match customer queries with relevant FAQ responses
- **Predefined Knowledge Base**: Includes FAQ database for common customer inquiries (order tracking, returns, payments, shipping)
- **Multi-language Support**: Responds in different languages based on user preference
- **Dual Interface Options**: FastAPI REST API for programmatic access and Gradio web UI for interactive use
- **Local LLM Deployment**: Runs entirely on-premises using Ollama, ensuring data privacy
- **Real-time Processing**: Fast response times for immediate customer support

## 🧠 Tech Stack
- **Python 3.x**
- **FastAPI**: High-performance REST API framework
- **Gradio**: Interactive web interface for ML models
- **Ollama**: Local LLM runtime for DeepSeek-R1
- **requests**: HTTP client for API communication

## 🏗️ Architecture / Flow
- User submits a customer support query via Gradio UI or POST request
- Application uses DeepSeek-R1 to analyze the query and match it with relevant FAQs
- LLM identifies the best-matching FAQ from the predefined database
- Appropriate response is returned to the user
- Error handling ensures graceful degradation if the LLM service is unavailable

## 🚀 Getting Started

### 1️⃣ Prerequisites
- Python 3.8 or higher
- Ollama installed and running locally
- DeepSeek-R1 model downloaded in Ollama

### 2️⃣ Install Ollama and DeepSeek-R1
```bash
# Install Ollama (visit https://ollama.ai for installation instructions)
# Pull the DeepSeek-R1 model
ollama pull deepseek-r1
```

### 3️⃣ Clone the repository
```bash
git clone https://github.com/Gaurav-Ds/ai-customer-support-bot.git
cd ai-customer-support-bot
```

### 4️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 5️⃣ Run the application

**Option A: Gradio Web Interface**
```bash
python customer_support_bot.py
```
Then open your browser to the URL shown (typically `http://127.0.0.1:7860`)

**Option B: FastAPI REST API**
```bash
uvicorn app:app --reload
```
API will be available at `http://127.0.0.1:8000`
- API Documentation: `http://127.0.0.1:8000/docs`
- Chatbot endpoint: `POST http://127.0.0.1:8000/chatbot/`

### 6️⃣ Usage Examples

**Gradio Interface:**
1. Launch `customer_support_bot.py`
2. Enter your customer support question
3. Click submit to get an AI-generated response based on FAQ matching

## 📝 Project Structure
```
.
├── app.py                 # FastAPI REST API implementation
├── customer_support_bot.py # Gradio web interface
├── requirements.txt       # Python dependencies
├── README.md             # Project documentation
└── .gitignore           # Git ignore rules
```

## 🔧 Configuration
- **Ollama URL**: Default is `http://localhost:11434/api/generate`
- **Model**: DeepSeek-R1 (configurable in code)
- **FAQ Database**: Customizable in `customer_support_bot.py`

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License
This project is open source and available under the MIT License.

## 👤 Author
**Gaurav-Ds**
- GitHub: [@Gaurav-Ds](https://github.com/Gaurav-Ds)

---

⭐ If you find this project helpful, please consider giving it a star!

