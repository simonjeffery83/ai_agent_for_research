Based on the project details provided in your notebook and the feedback from your reviewers, here is the updated README for **UdaPlay**.

---

# UdaPlay: AI Game Industry Research Agent

**UdaPlay** is an advanced AI Research Agent designed for the video game industry. It leverages an agentic workflow to answer complex questions by combining internal historical data with real-time web search capabilities.

## Getting Started

To get a copy of this project running on your local machine, you will need to set up the environment variables for the required AI services.

### Dependencies

* **Python 3.12+**
* **ChromaDB**: For persistent vector storage.
* **OpenAI SDK**: For language model and embedding generation.
* **Tavily Python**: For advanced web search capabilities.
* **Pydantic**: For structured data validation and evaluation reports.

### Installation

1. **Clone the repository** to your local machine.
2. **Install the necessary libraries**:
```bash
pip install chromadb tavily-python openai pydantic

```


3. **Set up environment variables**:
Create a `.env` file or export the following keys in your terminal:
```bash
export OPENAI_API_KEY='your_openai_key'
export TAVILY_API_KEY='your_tavily_key'

```



## Testing

The project is tested using a series of specific queries designed to challenge the agent's internal knowledge and its ability to fall back to the web.

### Break Down Tests

* **Internal Knowledge Test**: "When was Pokémon Gold and Silver released?" — Checks if the agent can successfully retrieve data from the `udaplay` collection in ChromaDB.
* **Web Fallback Test**: "Was Mortal Kombat X released for Playstation 5?" — Forces the agent to evaluate its internal data and, upon finding it insufficient, perform a Tavily web search.
* **Stateful Session Test**: Asking "What platform was it on?" following a previous question to ensure the agent maintains context through its `session_id`.

## Project Instructions

The following deliverables were implemented to complete this project:

* **Data Pipeline**: Successfully loading, processing, and formatting game JSON files into a persistent ChromaDB vector database.
* **Retrieval Tool**: A `retrieve_game` function that performs semantic search using OpenAI embeddings.
* **Evaluation Tool**: An `evaluate_retrieval` function that uses an LLM judge to determine if retrieved documents are sufficient to answer the user query.
* **Web Search Tool**: A `game_web_search` tool powered by Tavily for real-time information gathering.
* **Stateful Agent**: A state machine-based agent that manages conversation state across multiple turns using sessions.

## Built With

* [ChromaDB](https://www.google.com/search?q=https://www.trychroma.com/) - The AI-native open-source embedding database.
* [Tavily](https://www.google.com/search?q=https://tavily.com/) - Search engine optimized for LLMs and AI agents.
* [OpenAI](https://www.google.com/search?q=https://openai.com/) - Used for GPT-4o reasoning and text-embedding-3-small models.
* [StateMachine](https://www.google.com/search?q=https://github.com/udacity) - A custom abstraction for agentic workflows.

## License

[License](https://www.google.com/search?q=../LICENSE.md)

---

**Would you like me to help you create a "Troubleshooting" section for common ChromaDB or API connection issues?**