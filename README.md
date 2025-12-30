# 💡 Financial AI Decision System

An interactive AI‑powered assistant that helps analyze personal finances, visualize metrics, and suggest actions such as reducing expenses, increasing income, or converting currencies. Built with **Transformers**, **PyTorch**, and **Plotly**, this project demonstrates practical AI integration with NLP, financial logic, and data visualization.

---

## 🚀 Features
- **Natural Language Understanding**: Uses Hugging Face’s `facebook/bart-large-mnli` model for intent detection.
- **Financial Metrics**: Calculates savings rate, total expenses, and debt/income comparisons.
- **Currency Conversion**: Fetches live exchange rates via API.
- **Interactive Visuals**: Generates charts for expenses, savings vs. expenses, and income vs. debts.
- **Conversational Interface**: Accepts user commands like:
  - `show metrics`
  - `reduce food expenses by 10%`
  - `increase income by 5%`
  - `convert to USD`
  - `exit`

---

## ✨ Special Features
- **Zero‑Shot NLP Intent Detection**  
  Understands user commands without predefined training using Hugging Face’s `facebook/bart-large-mnli`.

- **Dynamic Financial Metrics**  
  Real‑time calculations of savings rate, total expenses, and debt/income ratios with PyTorch tensors.

- **Interactive Visualizations**  
  Clear charts with Plotly:
  - Expense distribution pie chart
  - Savings vs. Expenses bar chart
  - Income vs. Debts bar chart

- **Live Currency Conversion**  
  Instantly converts all financial values to INR or USD using live exchange rates.

- **Conversational AI Loop**  
  Natural language commands drive the system, making it intuitive and interactive.

- **Error‑Resilient Design**  
  Handles invalid inputs gracefully with clear feedback messages.


---

## 🛠️ Tech Stack
- **Python 3.8+**
- [Transformers](https://huggingface.co/docs/transformers/index)
- [PyTorch](https://pytorch.org/)
- [Plotly](https://plotly.com/python/)
- [Requests](https://docs.python-requests.org/)

---

## 📦 Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install -r requirements.txt
Note - In colab you can install using  !pip install transformers torch plotly requests

## ▶️ Usage

Run the script:

```bash
python financial_ai.py
Follow the prompts to:
- Choose your currency (INR or USD).
- Enter income, savings, debts, and expenses.
- Interact with the AI using natural language commands.


## Example input and output screenshots
<img width="803" height="457" alt="image" src="https://github.com/user-attachments/assets/abfeca34-e0c7-4ae6-bf0a-33224a30924b" />
<img width="796" height="445" alt="image" src="https://github.com/user-attachments/assets/21b1ecba-ef1b-4f73-b6a0-bb74d105a2da" />

