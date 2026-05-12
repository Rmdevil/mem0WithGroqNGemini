Mem0 memory mangement System for AI Agents

add .env 
GROQ_API_KEY=""
GOOGLE_API_KEY=""

User asks question
↓
Search previous memories from vector DB
↓
Inject memories into prompt
↓
LLM generates personalized response
↓
Conversation stored as memory
↓
Future chats become personalized


to delete qdrant_data data
rm -rf "/Users/rohanmehra/Desktop/AI all Workspace/mem0/qdrant_data"


run code
uv run streamlit run app.py