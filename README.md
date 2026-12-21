## Hi, I'm Mohamed Aslam

I'm a software engineer at EmbedUR Systems in Chennai. I mostly write backend services in Python (FastAPI) and Go, and lately a fair amount of LLM tooling on the side.

At work I'm on two things right now:

- **A device management platform** for LoRaWAN-connected network amplifiers. I built the service that talks to devices over MQTT and ChirpStack, and I work across the rest of the backend: alarms and event batching, firmware-over-the-air APIs for third-party vendors, and a fair bit of security cleanup.
- **An edge-ML build pipeline** that compiles quantized models and ships them to ARM and Alif boards. It's a set of workers glued together with RabbitMQ, Redis and Postgres. I wrote one of them from scratch and spent more time than I'd like debugging the others.

### Side projects

**[PcapIQ](https://github.com/Mohamedaslam227/PCAP-MCP-Server)**: an MCP server that lets Claude, Copilot or Cursor read Wi-Fi and network captures through TShark. Every finding comes with a Wireshark filter and frame numbers, so you can check what the AI tells you instead of trusting it.

**[Agentic-Logs-Analyzer](https://github.com/Mohamedaslam227/Agentic-Logs-Analyzer)**: a Go service watches a Kubernetes cluster for CPU spikes, OOM kills and crashes, then hands each incident to a LangGraph agent that investigates through the Kubernetes API before deciding what to do. It runs on a small Qwen model through Ollama.

**[Local-RAG-API-System](https://github.com/Mohamedaslam227/Local-RAG-API-System)**: upload PDFs, docs or CSVs and ask questions about them. FastAPI, LangChain and FAISS, all on CPU, and nothing leaves your machine.

**[YOLO-ASCA](https://github.com/Mohamedaslam227/Safety-Management-In-Construction-By-Semantic-Matching-Using-YOLO-ASCA)**: checks construction-site video for safety violations. YOLO finds the workers and their gear, then a BiGRU model matches that against written safety rules. 92% accuracy, [published at IEEE WISPNET 2024](https://ieeexplore.ieee.org/document/11005349).

### What I work with

**Daily:** Python, FastAPI, Go, PostgreSQL, Redis, Docker, Kubernetes.<br/>
**Often:** MQTT, gRPC, Kafka, RabbitMQ, LangChain/LangGraph, Ollama.<br/>
**From my ML days:** PyTorch, TensorFlow, YOLO. My degree is in AI & Data Science (Mepco Schlenk, 2025).<br/>
**Also:** AWS ([certified](https://www.credly.com/badges/5b9e3b0f-bfe3-4529-85e9-0494e0b522d7/linked_in_profile)), a bit of Azure.

### Get in touch

Happy to talk about backend systems, IoT, agents, or anything above. Find me on [LinkedIn](https://www.linkedin.com/in/mohamed-aslam-ab4659222/) or email mhd.aslamwork@gmail.com.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Mohamedaslam227/Mohamedaslam227/output/github-contribution-grid-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/Mohamedaslam227/Mohamedaslam227/output/github-contribution-grid-snake.svg" width="100%" alt="Snake eating my contribution graph" />
</picture>
