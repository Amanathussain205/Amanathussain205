
 
 

👋 About Me
I'm a Junior Generative AI Engineer at Softrix Technologies (Faisalabad) and an Artificial Intelligence undergraduate at Superior University. I build LLM-powered applications that pair solid backend engineering with modern Generative AI techniques.

🔗 Building LLM apps with LangChain: prompt templates, LCEL chains, output parsers, structured outputs and memory
📚 Building RAG pipelines: document loading, chunking, embeddings, vector stores and semantic retrieval
🧠 Building Second Brain: a personal RAG knowledge base with local embeddings, idempotent indexing and cited, grounded answers
⚙️ Shipping AI features through FastAPI backends with authentication and database persistence
💼 Built the Stuck Invoice Assistant at Softrix: a full-stack TypeScript QuickBooks ↔ SAP Ariba connector, live on Vercel
🤖 Building TeamMind, my final year project: a multi-agent system where each team gets its own AI assistant built from its own documents
🧭 Next up: LangGraph and agentic AI workflows
🌱 Learning in public and shipping projects along the way
🛠️ Tech Stack




 
 
 
 
 
 
 
 
 
 
 
 

Area	Tools & Concepts
🐍 Languages	Python, TypeScript, JavaScript, SQL, C++
🧠 Generative AI	LLMs, LangChain, RAG, Embeddings, Vector Stores, Semantic Search, Prompt & Context Engineering
🤖 AI / ML	Machine Learning, Deep Learning, Computer Vision, NLP
⚙️ Backend	FastAPI, Node.js, Express, REST APIs, CRUD, Authentication, Authorization, OAuth2, JWT
🗄️ Databases	PostgreSQL, Neon, SQLAlchemy, Drizzle ORM
🎨 Frontend	Next.js, Tailwind CSS, Streamlit, HTML, CSS, JavaScript
🚀 Deployment	Vercel, Docker, Caddy
🧰 Tools	Git, GitHub, Claude Code, OpenCV, Dlib, PyTorch, TensorFlow, Keras, MediaPipe, NLTK
📐 Foundations	OOP, Linear Algebra, Calculus, Debugging, Testing (pytest)
🚀 Featured Projects
🧠 TeamMind: Team-Personalized Multi-Agent System ⭐ Final Year Project
A multi-agent framework for team-personalized AI assistants. Each team (Development, Sales, Social Media) gets its own agent built from its own documents, with team data isolated in code: team-scoped retrieval, JWT-authenticated FastAPI endpoints, and answers with sources and fallbacks. It ships with baselines (generic LLM and RAG-only) and an evaluation setup with a visible dev set, a hidden test set and prompt-injection test documents, and is growing into LangGraph team agents with a supervisor and a security layer.

Python LangChain LangGraph RAG ChromaDB FastAPI JWT pytest LLM Evaluation

💼 Stuck Invoice Assistant: QuickBooks ↔ SAP Ariba Connector 🏢 Softrix Internship · Live demo
Finds overdue B2B invoices in QuickBooks, gathers evidence from the supplier's Gmail and SAP Ariba, and diagnoses why each invoice is stuck (rejected, missing W-9, pending approval, disputed and more). A rules engine runs first and an LLM steps in only when the rules aren't sure, with its quotes checked against the real evidence. It then prepares a fix with a ready-to-send buyer email, acts only after the supplier approves, and follows up daily until the invoice is paid.

TypeScript Next.js Express PostgreSQL Drizzle ORM OAuth 2.0 QuickBooks API Gmail API LLM Vercel

📚 Second Brain: Personal Knowledge Base with RAG 🚧 In progress
Ask questions about your own notes and get answers grounded only in them, with numbered citations to the exact file and section, plus an honest "not in your notes" fallback. Notes are split by Markdown headings, embedded locally with Ollama and stored in Chroma using stable chunk IDs, so re-indexing never duplicates or leaves stale chunks. The prompt treats retrieved text as data to guard against prompt injection. Next: hybrid search, reranking and evaluation with RAGAS.

Python LangChain RAG Ollama ChromaDB Groq pydantic-settings

🐍 PyLumo: AI-Powered Python Tutor
Live demo · A tutoring app powered by Groq that teaches Python at the learner's level, with guided modes (learn, explain, debug, quiz, practice) and rolling conversation memory that summarizes every 5 exchanges. It has a Streamlit UI and a web app with accounts (email/password or Google sign-in).

Python Groq FastAPI Streamlit Prompt & Context Engineering pytest

✅ TaskFlow: Full-Stack Task Manager
Live demo · A task manager with a FastAPI REST backend: CRUD endpoints, file attachments, PostgreSQL via SQLAlchemy, and accounts with bcrypt-hashed passwords, JWT, Google sign-in and email password reset. Each user sees only their own tasks.

FastAPI PostgreSQL SQLAlchemy JWT Streamlit REST API

📂 More work on my repositories page.

📊 GitHub Stats
 



🎯 Learning Roadmap
FastAPI authentication & authorization patterns
Prompt engineering and structured LLM interaction
LangChain: chains, prompt templates, output parsers, memory
Retrieval-Augmented Generation (RAG) fundamentals
Full-stack TypeScript: Next.js, Express and PostgreSQL, deployed on Vercel
RAG ingestion engineering: header-aware chunking, idempotent vector indexing, grounded answers with citations
LangGraph and agentic AI workflows
Advanced RAG: hybrid search, reranking and evaluation
🤝 Let's Connect
 
 




“Reliable AI starts with strong software engineering.”
