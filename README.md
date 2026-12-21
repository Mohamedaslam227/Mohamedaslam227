## Hi, I'm Aslam

I'm an ML engineer at EmbedUR Systems in Madurai. Most of my day goes into computer vision models: training them, then squeezing them down until they run on small edge devices. Outside of work I've been building with LLM agents and MCP, mostly to see how far you can push small models running locally.

### Things I've built

**[PcapIQ](https://github.com/Mohamedaslam227/PCAP-MCP-Server)**: an MCP server that lets Claude, Copilot or Cursor read Wi-Fi and network captures through TShark. I got tired of the AI confidently making things up about packet captures, so every finding it reports comes with a Wireshark filter and frame numbers you can check yourself.

**[Agentic-Logs-Analyzer](https://github.com/Mohamedaslam227/Agentic-Logs-Analyzer)**: a small SRE setup for Kubernetes. A Go service watches the cluster for CPU spikes, OOM kills and crashes, then hands the incident to a LangGraph ReAct agent that pokes around the cluster before deciding what to do. It runs on a 0.5B Qwen model through Ollama, which was half the fun.

**[Local-RAG-API-System](https://github.com/Mohamedaslam227/Local-RAG-API-System)**: upload PDFs, docs or CSVs and ask questions about them. FastAPI, LangChain and FAISS, all on CPU, nothing leaves your machine.

**[YOLO-ASCA](https://github.com/Mohamedaslam227/Safety-Management-In-Construction-By-Semantic-Matching-Using-YOLO-ASCA)**: my final-year research. It detects workers and safety gear on construction sites with YOLO, then matches what it sees against written safety rules. It hit 92% accuracy and was [published at IEEE WISPNET 2024](https://ieeexplore.ieee.org/document/11005349).

### What I work with

Mostly Python, with PyTorch, TensorFlow, YOLO and FastAPI. LangChain and LangGraph for agent work. Some Go, C++ and Node when a project needs it. Docker, AWS ([certified](https://www.credly.com/badges/5b9e3b0f-bfe3-4529-85e9-0494e0b522d7/linked_in_profile)), a bit of Azure, and a Raspberry Pi or two on my desk.

### Get in touch

Happy to talk about edge AI, agents, or anything in the projects above. Reach me on [LinkedIn](https://linkedin.com/in/mohamed-aslam) or at alifnisha89295@gmail.com.

<img src="https://raw.githubusercontent.com/Mohamedaslam227/Mohamedaslam227/output/github-contribution-grid-snake-dark.svg" width="100%" alt="Snake eating my contribution graph" />
