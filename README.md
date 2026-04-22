# Customer Intelligence AI Agent

This project implements an AI agent for customer segmentation and hyper-personalization using machine learning and Large Language Models (LLMs). The system combines data-driven analytics with an agent capable of answering business questions using real customer data.

## 🚀 Features

- Customer segmentation using RFM (Recency, Frequency, Monetary)
- Clustering with KMeans
- Customer behavior analysis
- Hyper-personalization (top products, categories)
- Next Best Offer (NBO) logic
- AI Agent with tool usage for dynamic reasoning

## 🤖 Agent Capabilities

The system includes an AI agent that can:

- Retrieve customer segmentation data
- Analyze customer purchasing behavior
- Recommend products and categories
- Generate full customer profiles
- Answer business questions in natural language

The agent uses **tools** to access structured data and combine it with LLM reasoning.

## 🧰 Tools Implemented

- **TopProducts** → Returns top purchased products per customer
- **TopCategories** → Returns preferred categories
- **ClusterInfo** → Returns RFM metrics and segment
- **CustomerFullProfile** → Full analytical report of a customer

## 🛠️ Technologies Used

- Python
- Pandas, NumPy
- Scikit-learn
- LangChain
- Google Generative AI (Gemini)


## ⚙️ Setup

1. Clone the repository:

```bash
git clone https://github.com/TU_USUARIO/customer-intelligence-ai-agent.git
cd customer-intelligence-ai-agent
```

2. Install dependencies:

```bash
pip install pandas numpy scikit-learn langchain google-generativeai langchain-google-genai
```

3. Set your API key:

```bash
export GOOGLE_API_KEY="your_api_key_here"
```

## ▶️ Usage

1. Load your dataset (CSV or ZIP files)
2. Run the script
3. Query the agent using natural language

## 💡 Example Queries

```text
Tell me everything about CUS1
What are the top products for CUS5?
Which segment does CUS10 belong to?
What kind of customer is CUS3?
```

## 🧠 How It Works

1. Data is processed and transformed into RFM metrics
2. Customers are segmented using clustering
3. Business logic extracts preferences and behavior
4. Tools expose this data to the agent
5. The LLM decides which tools to use and generates explanations
