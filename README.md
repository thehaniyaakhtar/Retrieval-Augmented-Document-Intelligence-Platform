# Smart Document Assistant (RAG)

Upload a PDF and ask questions about it. Answers come only from the document, and if it
doesn't contain the answer, the assistant is told to say so.

**Built with:** Python, FastAPI, Sentence Transformers, FAISS, Google Gemini, PyMuPDF,
LangChain text splitters

```text
PDF ──> text ──> overlapping chunks ──> embeddings ──> FAISS index
                                                          │
question ──> embedding ──> five closest chunks <──────────┘
                                 │
                                 └──> prompt ──> Gemini ──> answer
```

## Example

```json
POST /ask
{ "question": "What color is the wallpaper?" }

{ "question": "What color is the wallpaper?", "answer": "The wallpaper is yellow." }
```

## Run it

```bash
git clone https://github.com/thehaniyaakhtar/Retrieval-Augmented-Document-Intelligence-Platform.git
cd Retrieval-Augmented-Document-Intelligence-Platform
python -m venv venv
venv\Scripts\activate          # Windows; on Mac/Linux: source venv/bin/activate
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and add your [Gemini key](https://aistudio.google.com). Then:

```bash
uvicorn main:app
```

Open http://127.0.0.1:8000/docs to upload a PDF and ask questions. To try the included
sample without the API, run `python app.py`.

## Design choices

- **Overlapping chunks.** 1,000 characters each, sharing 200 with the next, so a sentence at a
  boundary isn't lost.
- **Local embeddings.** `all-MiniLM-L6-v2` runs on your computer. Only the question and the
  five closest chunks are sent to Gemini.
- **One job per file.** Extraction, chunking, embedding, search, prompting and the model call
  are separate, so any of them can be swapped.

| File | Job |
| --- | --- |
| `pdf_processor.py` | Extract text from the PDF |
| `chunker.py` | Split it into chunks |
| `embedder.py` | Turn chunks and questions into vectors |
| `vector_store.py` | Build and search the FAISS index |
| `prompt_builder.py` | Combine the question and chunks |
| `llm.py` | Call Gemini |
| `main.py` | The API |

## Limits

- Holds one document at a time, in memory, shared by everyone using the server.
- Scanned PDFs need text recognition first.
- Answers don't show which part of the document they came from yet.
