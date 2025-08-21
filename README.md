# Company Brochure Generator (LLM + Python)  

**Auto-generate company brochures from a single website link using Python, BeautifulSoup, and Llama 3.2 (Ollama).**  

This project demonstrates how Large Language Models (LLMs) can be combined with web scraping to create structured company brochures. By providing only a company’s website link, the system fetches its content, extracts relevant linked pages, and generates a **clean, concise, and professional brochure**.  

---

## 📌 Features  
- Input a **single website link**  
- LLM analyzes the main site and identifies **relevant links**  
- Fetches content from the main and relevant links  
- Processes everything through **Llama 3.2 (Ollama)**  
- Outputs a **streamlined, human-friendly company brochure**  

---

## ⚙️ Tech Stack  
- **Python 3.10+**  
- **Jupyter Lab (Anaconda environment)**  
- **BeautifulSoup4** – HTML parsing & content extraction  
- **Requests** – fetch website data  
- **Ollama + Llama 3.2** – natural language processing & summarization  

---

## 🔍 Workflow  

1. User provides a company website link  
2. The LLM processes the main page and identifies relevant links  
3. A Python function fetches the content of those links  
4. Combined content (main + relevant pages) is analyzed by the LLM  
5. Output → **Company Brochure (concise, structured, and professional)**  
