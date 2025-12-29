🤖 Task 4: Context-Aware Chatbot Using LangChain & RAG

🎯 Objective

To develop a context-aware conversational AI capable of retrieving information from a custom knowledge base while maintaining conversation history.

🛠 Methodology / Approach

Knowledge Base:

Ingested AI-related Wikipedia pages

Split documents using RecursiveCharacterTextSplitter

Vector Store:

Generated embeddings and stored them in FAISS for semantic search

Chain Logic:

Implemented ConversationalRetrievalChain using Google Gemini 2.5-Flash

Memory:

Integrated ConversationBufferMemory to maintain conversational context

Deployment:

Built a Streamlit UI

Exposed via a secure Ngrok tunnel

📊 Key Results & Observations

Functionality:

Successfully answered grounded questions

🤖 Task 4: Context-Aware Chatbot Using LangChain & RAG
🎯 Objective

To develop a context-aware conversational AI capable of retrieving information from a custom knowledge base while maintaining conversation history.

🛠 Methodology / Approach

Knowledge Base:

Ingested AI-related Wikipedia pages

Split documents using RecursiveCharacterTextSplitter

Vector Store:

Generated embeddings and stored them in FAISS for semantic search

Chain Logic:

Implemented ConversationalRetrievalChain using Google Gemini 2.5-Flash

Memory:

Integrated ConversationBufferMemory to maintain conversational context

Deployment:

Built a Streamlit UI

Exposed via a secure Ngrok tunnel

📊 Key Results & Observations

Functionality:

Successfully answered grounded questions

Correctly resolved context in follow-up queries (e.g., pronouns like “he” or “that event”)

Insight: RAG significantly reduced hallucinations by grounding LLM responses in external data

<img width="1366" height="636" alt="image" src="https://github.com/user-attachments/assets/0ca12d62-d1d6-4475-b0ce-7d4350fc4f13" />

<img width="858" height="424" alt="image" src="https://github.com/user-attachments/assets/04a257d2-5ecb-4092-b854-c71bd763f8d9" />

<img width="622" height="590" alt="image" src="https://github.com/user-attachments/assets/3a8aa96b-970e-43eb-9efb-28b9e532f643" />


