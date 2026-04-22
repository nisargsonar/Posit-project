# PyData Agent Skill Demo — Great Tables Edition

This project is a web-based side-by-side comparison tool designed to demonstrate the power of **Skill Definitions** when used with Large Language Models (LLMs) to generate data visualizations and tables using [Great Tables](https://github.com/posit-dev/great-tables).

![Demo Preview](https://raw.githubusercontent.com/nisargsonar/Posit-project/main/pydata_agent_skill_demo.html) <!-- Note: Replace with actual screenshot logic if available -->

## 🚀 Key Features

- **Side-by-Side Comparison**: See raw LLM output vs. Skill-guided output in real-time.
- **Advanced GT Styling**: Guided output features `fmt_nanoplot()` sparklines, dark themed headers, and conditional row coloring.
- **Self-Contained Data**: Uses `great_tables` built-in datasets (`sp500`, `gtcars`)—no local file uploads or Excel dependencies required.
- **Colab Optimized**: Generated code is ready to be pasted directly into [Google Colab](https://colab.research.google.com).
- **Posit Branding**: Clean, professional UI inspired by Posit's design language.

## 🛠️ Setup & Usage

1. **Clone the repository**:
   ```bash
   git clone https://github.com/nisargsonar/Posit-project.git
   ```
2. **API Configuration**:
   - Open `config.js`.
   - Paste your **Groq API Key** (get one at [console.groq.com](https://console.groq.com)).
3. **Run**:
   - Open `pydata_agent_skill_demo.html` in any modern web browser.
4. **Skills**:
   - Upload a `.Rmd` skill file to see how it transforms basic table generation into publication-ready outputs.

## 📦 Tech Stack

- **Core**: Vanilla HTML5, CSS3, ES6 JavaScript.
- **LLM Provider**: [Groq](https://groq.com/) (supports Llama 3, Mixtral, and Gemma).
- **Data Ecosystem**: Python, Pandas, [Great Tables](https://posit-dev.github.io/great-tables/).

## 🔒 Security Note

The `config.js` file is included in `.gitignore` by default to prevent accidental leakage of API keys. Ensure you never commit your keys to a public repository.
