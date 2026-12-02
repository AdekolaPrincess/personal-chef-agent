# personal-chef-agent

An AI agent that suggests recipes from the ingredients you have. Type them in or upload a photo.

## Features
- Text or image input (Gemini multimodal)
- Web search for real recipes (Tavily)
- Structured output (Pydantic): dishes, ingredients, steps, safety notes
- Conversation memory (LangGraph checkpointer)
- Simple Gradio UI

## Built with
LangChain, LangGraph, Google Gemini, Tavily, Gradio

## Run it
1. Install dependencies: `pip install langchain langgraph langchain-google-genai tavily-python gradio python-dotenv`
2. Copy `.env.example` to `.env` and add your own keys
3. Open the notebook and run the cells

## Demo

https://github.com/user-attachments/assets/0f6660c4-87f6-4e9a-8dd9-dce1c2f7f969



