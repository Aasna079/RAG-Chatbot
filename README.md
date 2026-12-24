# RAG Chatbot for Nepali News

Answers questions using scraped English-language Nepali news articles.

## How it works
Articles are split into chunks, embedded with nomic-embed-text and stored
in ChromaDB. The closest chunks are passed to qwen2.5:3b through Ollama.

## Run it
1. pip install -r requirements.txt
2. ollama pull nomic-embed-text
3. ollama pull qwen2.5:3b
4. Put nepalitimes.json (one JSON article per line, with "title" and "content") in this folder
5. python chatbot.py
