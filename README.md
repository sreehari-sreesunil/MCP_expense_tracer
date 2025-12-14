# 🧾 Expense Tracker – FastMCP Server

A lightweight **Expense Tracker MCP Server** built using **FastMCP**, **SQLite**, and **uv**.  
This server allows Claude (or any MCP-compatible client) to add, list, and summarize expenses using structured tools.

---

## 🚀 Features

- Add expenses with date, amount, category, subcategory, and notes  
- List expenses within a date range  
- Summarize expenses by category  
- SQLite-based persistent storage  
- Category definitions exposed as an MCP resource  
- Easy integration with **Claude Desktop**  
- Fast local development using **uv**

---

## 🛠 Tech Stack

- Python 3.10+
- FastMCP
- SQLite
- uv (Python package manager)
- Claude Desktop (MCP client)

---

## 📁 Project Structure

expense-tracker/
├── main.py # FastMCP server
├── expenses.db # SQLite database (auto-created)
├── categories.json # Expense categories
├── pyproject.toml # uv project config
└── README.md


## ⚙️ Setup Instructions

### 1️⃣ Initialize the project

```bash
uv init.
uv add fastmcp
uv run fastmcp dev main.py
uv run fastmcp run main.py
uv run fastmcp install claude-desktop main.py


➡ Restart Claude Desktop after installation
➡ The Expense Tracker tools will appear automatically