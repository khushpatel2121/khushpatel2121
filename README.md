<h1 align="center">Khush Patel</h1>

<p align="center">
  <b>MS CS @ Northeastern University · AI Agents · LLM Fine-tuning · RAG Systems · MLOps</b><br/>
  <i>Open to Summer 2027 internships and new grad roles · Graduating December 2027</i>
</p>

<p align="center">
  <a href="mailto:khushpatel2121@gmail.com">📧 khushpatel2121@gmail.com</a> &nbsp;|&nbsp;
  <a href="https://www.linkedin.com/in/khush-patel-986250270/">LinkedIn</a> &nbsp;|&nbsp;
  <a href="https://github.com/khushpatel2121">GitHub</a>
</p>

---

## About Me

I build AI systems that run in production: tools for AI agents, LLM fine-tuning pipelines, and retrieval systems. I care about the full cycle, from clean data and training to evaluation, deployment, and monitoring once a model is live.

I'm pursuing an MS in Computer Science at Northeastern University (GPA: 4.0), and I just finished a software engineering co-op at Roebling, an a16z-backed AI startup.

---

## 📄 Resume

<a href="https://github.com/khushpatel2121/khushpatel2121/blob/main/Khush_Patel_Resume.pdf">
  <img src="https://img.shields.io/badge/Resume-View%20PDF-blue?style=for-the-badge&logo=adobe-acrobat-reader&logoColor=white" alt="Resume"/>
</a>

---

## 💼 Experience

**Software Engineer Co-op · Roebling** *(Aug 2026 – Dec 2026)*
Built the tools a production AI agent uses to edit engineering models, and an MCP server that lets AI coding tools like Claude Code make those edits safely: each session works on its own copy, and every change is checked before it's saved. Worked with the process engineers who use the product to turn their requests into features, and owned a feature from user request to launch across the database, backend, and frontend.

**AI Trainee Intern · Cloudoffis** *(Jan 2025 – Jun 2025)*
Fine-tuned and deployed a FinBERT model that classifies bank documents, built an OCR extraction pipeline after benchmarking 5+ engines, and designed live monitoring for data and concept drift on 500+ documents a day, which caught an accuracy drop after deployment.

**Machine Learning Intern · Fxis.ai** *(Jun 2024 – Oct 2024)*
Built an end-to-end RAG pipeline generating 20+ articles an hour. Benchmarked vision-language models on financial chart questions and compared generative image architectures (U-Net, SRGAN, Pix2Pix).

---

## 🚀 Featured Projects

### [Legal Contract Analyzer](https://github.com/khushpatel2121/legal-contract-risk-analyzer/tree/main)
**Python · QLoRA · Phi-3-mini · FastAPI · Docker · MLflow · W&B · Evidently AI**

Finds and extracts 25 types of clauses in legal contracts. Fine-tuned Phi-3-mini (3.8B) with 4-bit QLoRA on 5,100+ CUAD examples, splitting data by contract so no test contract appears in training. Evaluated with BERTScore, ROUGE-L, and an LLM judge for faithfulness, beating the zero-shot baseline. Deployed as a FastAPI + Streamlit app in Docker with drift monitoring and experiment tracking.

---

### [Multi-Domain RAG with Query Routing](https://github.com/khushpatel2121/Multi-Domain-Rag-)
**Python · BERT · LangChain · LangGraph · FAISS · PyTorch**

Search over 2.4M documents split across 4 FAISS indexes. A BERT classifier routes each query to the right index and skips the others when it's confident, reaching 94.1% routing accuracy and 2.6× faster retrieval (386ms → 147ms). Benchmarked three retrieval strategies with significance testing (p < 0.001).

---

### [Job Market Intelligence MCP Server](https://github.com/khushpatel2121/Job_market_mcp)
**Python · FastMCP · Groq API · SQLite · Pydantic**

An AI agent that answers job-market questions using 4 MCP tools: a salary database, an LLM analysis engine, web search, and Wikipedia. The AI agent loop is written from scratch (no LangChain) so independent tool calls run in parallel, with short-term, long-term, and episodic memory. Typed tool outputs make a failed tool return an error instead of a wrong answer.

---

### [SpecXtract: Vendor Spec Sheet Extraction](https://github.com/khushpatel2121/SpecXtract)
**Python · camelot · pdfplumber · Tesseract · Groq API · Pydantic · FastAPI**

Extracts specs from construction and electrical vendor PDFs in three layers: exact table parsing, then regex across 90+ label variants, then an LLM only for fields still missing. Handles scanned PDFs with Tesseract OCR, and tags every value with the layer that found it so each result can be audited.

---

## 🛠️ Tech Stack

**AI Agents & LLMs**
`MCP` `FastMCP` `Tool Calling` `LangChain` `LangGraph` `RAG` `QLoRA` `PEFT` `FAISS` `ChromaDB` `Pydantic` `Claude API` `AWS Bedrock`

**ML & Deep Learning**
`PyTorch` `TensorFlow` `Scikit-learn` `Hugging Face Transformers` `Pandas` `NumPy` `OpenCV` `NLTK`

**MLOps & Cloud**
`MLflow` `Weights & Biases` `Evidently AI` `Docker` `Kubernetes` `Terraform` `GCP (Cloud Run)` `AWS` `GitHub Actions` `Git` `Linux`

**Languages**
`Python` `SQL` `JavaScript` `TypeScript` `Java` `C`

**Web & Data**
`FastAPI` `Flask` `React` `Next.js` `Node.js` `PostgreSQL` `MongoDB` `MySQL`

---

## 📬 Contact

- **Email:** khushpatel2121@gmail.com
- **LinkedIn:** [khush-patel-986250270](https://www.linkedin.com/in/khush-patel-986250270/)
- **GitHub:** [khushpatel2121](https://github.com/khushpatel2121)

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs?username=khushpatel2121&show_icons=true&locale=en&layout=compact&theme=dark" alt="Top Languages"/>
</p>
