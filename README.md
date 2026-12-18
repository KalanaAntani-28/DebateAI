# DebateAI

DebateAI is a multi-agent AI debate application that allows multiple AI agents to discuss a given topic from different perspectives.

Instead of relying on a single LLM to generate an answer, DebateAI uses a Pro Agent, Con Agent, Moderator, Fact Checker, and Judge to generate arguments, verify claims against retrieved evidence, and evaluate the overall debate.

The goal is to make AI-generated discussions more structured, evidence-based, and reliable while reducing hallucinations.

## Key Features

- Multi-Agent Debate: Separate Pro and Con agents present opposing viewpoints.
- RAG-Based Fact Checking: Retrieves relevant information from a document collection to verify claims.
- Input Guardrails: Validate user input before processing.
- Prompt Injection Detection: Identify potentially malicious instructions attempting to manipulate the AI workflow.
- Output Guardrails: Check generated responses before displaying them.
- AI Judge: Evaluates the debate and produces a final assessment.
- Streamlit Interface: Provides a user-friendly interface to interact with the application.
- Evaluation Module: Measures fact-checking performance using a hand-labelled test dataset.

## Project Architecture

The application consists of the following modules:

| Module | Responsibility |
|---|---|
| `agents/` | Pro, Con, Moderator, Rebuttal, and Judge agents |
| `rag/` | Document loading, chunking, embeddings, and retrieval |
| `fact_checker/` | Evidence-based claim verification |
| `guardrails/` | Input validation, prompt injection detection, and output checking |
| `graph/` | Debate workflow and state management |
| `evaluation/` | Fact-checking evaluation and metrics |
| `ui/` | Streamlit application interface |
| `prompts/` | Prompts used by the debate agents |

## Technologies Used

- Python
- Google Gemini API
- LangGraph
- LangChain Google GenAI
- Retrieval-Augmented Generation (RAG)
- Sentence Transformers
- FAISS
- Streamlit
- Pydantic

## Project Structure

```text
DebateAI/
Γöé
Γö£ΓöÇΓöÇ agents/
Γö£ΓöÇΓöÇ Data/
Γöé   ΓööΓöÇΓöÇ Documents/
Γö£ΓöÇΓöÇ evaluation/
Γö£ΓöÇΓöÇ fact_checker/
Γö£ΓöÇΓöÇ graph/
Γö£ΓöÇΓöÇ guardrails/
Γö£ΓöÇΓöÇ prompts/
Γö£ΓöÇΓöÇ rag/
Γö£ΓöÇΓöÇ tests/
Γö£ΓöÇΓöÇ ui/
Γöé
Γö£ΓöÇΓöÇ build_index.py
Γö£ΓöÇΓöÇ run_evaluation.py
Γö£ΓöÇΓöÇ test_fc.py
Γö£ΓöÇΓöÇ test_guard.py
Γö£ΓöÇΓöÇ test_judge.py
Γö£ΓöÇΓöÇ requirements.txt
Γö£ΓöÇΓöÇ .env.example
Γö£ΓöÇΓöÇ .gitignore
ΓööΓöÇΓöÇ README.md
```

The generated FAISS index is stored locally in `Data/index/` and is excluded from Git.

## Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd DebateAI
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the API key

Create a `.env` file in the project root and add your Google Gemini API key:

```env
GOOGLE_API_KEY=your_google_api_key_here
```

Never upload your actual `.env` file or API key to GitHub.

### 5. Prepare the document collection

Add permitted source PDF documents to:

```text
Data/Documents/
```

The PDFs are not included in this repository. You must supply documents that you have permission to use.

### 6. Build the RAG index

```bash
python build_index.py
```

This loads the available documents, splits them into chunks, generates embeddings, and builds the FAISS vector index.

## Running the Application

Start the Streamlit application using:

```bash
streamlit run ui/streamlit_app.py
```

The application will open in your browser.

## Running the Evaluation

To evaluate the fact-checking module, run:

```bash
python run_evaluation.py
```

The evaluation module tests claims against a hand-labelled dataset and reports metrics such as:

- Exact-match accuracy
- Hallucination rate
- Category-wise performance

## Running Individual Tests

The project also includes individual test scripts:

```bash
python test_fc.py
python test_guard.py
python test_judge.py
```

These test the fact-checking, guardrail, and Judge components respectively.

## Fact-Checking Evaluation

The fact-checking module was evaluated using a 17-claim hand-labelled dataset covering different categories, including:

- Clearly true claims
- Fabricated claims
- Nuanced claims
- Insufficient evidence
- Irrelevant evidence
- Conflicting sources

The development evaluation reported:

- Exact-match accuracy: 100% (17/17)
- Hallucination rate: 0%

**Evaluation limitations:** The dataset is small and was created by the development team. These results should not be interpreted as proof of general-purpose fact-checking accuracy.

## Limitations

- Fact-checking accuracy depends on the quality and coverage of the available source documents.
- Claims outside the document collection may not have sufficient supporting evidence.
- Gemini API usage is subject to rate limits and service availability.
- The evaluation dataset is relatively small and requires broader independent testing.

## Contributors

Developed as a collaborative academic project by a team of three members.


DebateAI ΓÇö Multi-Agent Reasoning with Evidence-Based Verification.

## Team Contributions & Acknowledgements

DebateAI was developed collaboratively by a team of three members, with each member contributing to different components of the application.

### My Contribution – Guardrails, Judge, UI, and Integration

My primary responsibilities included:

- **Guardrails:** Implemented input and output guardrails to improve application safety and protect the workflow against prompt injection attempts.
- **Judge:** Developed the Judge component to evaluate the debate and generate a final assessment.
- **User Interface:** Designed and developed the Streamlit interface through which users can enter debate topics and view the results.
- **Integration:** Integrated the debate-generation agents, RAG-based evidence-checking pipeline, Judge component, and Streamlit UI into a unified application.

This project involved collaborative development, integration, and testing, with contributions from all three team members.
