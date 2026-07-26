# 🏡 Real Estate AI Data Analyst Agent

An autonomous Python-based AI Agent designed for real estate dataset analysis. Powered by LLMs and a code execution sandbox, the agent iteratively generates Pandas code, executes it in a local sandbox environment, recovers from syntax or logic errors, and delivers human-like recommendations based on domain-specific business logic.

---

## ✨ Key Features

- **Autonomous Code Execution:** Writes and executes Pandas code dynamically based on user prompts.
- **Error Recovery & ReAct Loop:** Captures Python tracebacks automatically and self-corrects its logic in subsequent iterations.
- **Family Context Reasoning:** Interprets implicit family needs (evaluating bedrooms, yard size `sqft_lot`, living space, and overall condition) rather than doing simple price sorting.
- **Controlled Termination:** Halts execution clean once the goal is reached and outputs clear, plain-text recommendations.

---

## 🛠️ Tech Stack

- **Language:** Python 3.10+
- **Data Manipulation:** Pandas, NumPy
- **Orchestration / LLM API:** OpenAI Python SDK (connecting to local Ollama / Llama 3.2)
- **Code Execution:** Custom isolated Python sandbox using `contextlib` and `exec()`

---

## 🚀 How to Run

1. Clone the repository:
git clone https://github.com/blancatheilacker/real-estate-ai-agent.git
cd real-estate-ai-agent

2. Set up the virtual environment and install dependencies:
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

3. Ensure Ollama is running locally with Llama 3.2:
ollama run llama3.2

4. Run the agent:
python final_agent.py