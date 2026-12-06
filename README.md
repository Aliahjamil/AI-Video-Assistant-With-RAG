# AI Video Assistant – Meeting Intelligence System

AI Video Assistant is an AI-powered application built using Python and Streamlit that transforms video and audio content into structured, searchable information. It processes YouTube videos and local media files, generates transcripts and summaries, extracts important meeting insights, and enables users to interact with the content through a Retrieval-Augmented Generation (RAG) based question-answering system.

## Features

- **Audio Processing:** Processes audio from YouTube videos and local media files.
- **Speech-to-Text Transcription:** Converts audio into text using an automated transcription pipeline.
- **Multi-language Support:** Supports English and Hinglish transcription.
- **Automatic Title Generation:** Generates meaningful titles based on video or meeting content.
- **AI Summarisation:** Generates concise summaries from lengthy transcripts.
- **Action Item Extraction:** Identifies important tasks and follow-up activities.
- **Key Decision Extraction:** Extracts significant decisions discussed during meetings.
- **Open Question Extraction:** Identifies unresolved questions and discussion points.
- **RAG-based Question Answering:** Allows users to ask questions about processed video or meeting content.
- **Interactive Streamlit Interface:** Provides a dashboard with processing status, summaries, transcripts, and an interactive chat interface.

## System Architecture

The application follows a sequential AI-powered processing pipeline:

1. **Input:** User provides a YouTube URL or local video/audio file path.
2. **Audio Processing:** Extracts and prepares audio for transcription.
3. **Transcription:** Converts audio into text.
4. **Title Generation:** Generates a suitable title from the transcript.
5. **Summarisation:** Produces a structured summary of the content.
6. **Information Extraction:** Extracts action items, key decisions, and open questions.
7. **RAG Engine:** Builds a retrieval-based question-answering system using the transcript.
8. **Interactive Chat:** Users can ask questions and receive answers based on the processed content.

## Tech Stack

- **Programming Language:** Python
- **Frontend:** Streamlit
- **AI/LLM:** Language Models
- **Speech Processing:** Speech-to-Text Transcription
- **RAG:** Retrieval-Augmented Generation
- **Vector Database:** Vector Store
- **Environment Management:** Python dotenv
- **Libraries:** Project-specific Python dependencies

## Project Structure

```text
AI-Video-Assistant-With-RAG/
│
├── core/
│   ├── extractor.py
│   ├── rag_engine.py
│   ├── summarizer.py
│   ├── transcriber.py
│   └── vector_store.py
│
├── utils/
│   └── audio