# lossless-learning

A library of machine learning learning resources: books, YouTube videos, GitHub repositories and articles for over 150 topics in ML math, programming and theory. It runs on GCP as a set of serverless services.

## What it does

* Lists resources by topic, domain and resource type
* Shows a short summary for each topic, written by Gemini 2.0 Flash on Vertex AI
* Plays an audio summary for each YouTube video
* Lets signed-in users like resources and come back to them

The app was hosted on Cloud Run. That deployment is no longer running, so there is no live link.

## Architecture Overview

![Architecture Diagram](lossless_learning_architecture_diagram.png)

## Full System Workflow

### 1. Data Curation and Enrichment

* **Topics JSON:** Hierarchical ML topics structure across 5 domains
* **Data Fetch Pipelines:**
  * Articles via Google Search API
  * Videos via YouTube Data API
  * GitHub repositories via GitHub Search API
* **YouTube Transcripts:** Extract full transcripts per video (run locally via `scripts/fetching_youtube_videos/fetching_transcripts.py`; no hosted transcript API was available)
* **Topic Summarization:**
  * Gemini 2.0 Flash on Vertex AI writes a short summary per topic, with math in LaTeX
* **Audio Summaries:**
  * Text-to-speech generation of YouTube video summaries to MP3 stored in GCS

### 2. Storage and Processing

* **Firestore:**
  * Resource metadata stored with deduplication (hashing URLs)
* **CloudSQL (PostgreSQL):**
  * Users, sessions and resource likes

### 3. Backend Microservices (FastAPI)

Each FastAPI app is a separately deployed Cloud Run service, Dockerized individually:

| Folder | Purpose |
|:-------|:--------|
| `firestore_fast_api` | Filter and fetch resources (topic/domain/subdomain/resource type) from Firestore |
| `audios_fast_api` | Stream/download AI-generated MP3 audio summaries from GCS |
| `cloudsql_fast_api` | User register/login and resource like/unlike system |
| `autocomplete_fast_api` | Topic search autocomplete using a Trie data structure |
| `search_fast_api` | Full-text QA retrieval via Vertex AI Search with Gemini 2.0 Flash LLM |

### 4. Frontend

* Built in **React.js**, deployed to **Cloud Run**
* Topic browsing, search autocomplete, question answering over the resources through Vertex AI Search, embedded YouTube playback, likes and in-browser audio summaries

## GCP Services Used

* **Cloud Storage:** Resource files, transcripts, and audio summaries
* **Cloud Functions:** Serverless data fetching and processing (6 functions)
* **Firestore:** Resource metadata
* **CloudSQL (PostgreSQL):** User sessions and likes tracking
* **Cloud Run:** Hosting containerized backend APIs and frontend app
* **Vertex AI:** Gemini for the topic summaries and Vertex AI Search for question answering
* **Secret Manager:** API keys and credentials
* **Terraform:** The GCP resources, in `infrastructure/`
* **Cloud Build + Artifact Registry:** CI/CD pipelines for building and storing images

## Cloud Functions Breakdown

| Function | Role |
|:---------|:-----|
| `fetching_articles` | Fetch articles from Google Search per topic |
| `fetching_youtube_videos` | Fetch top YouTube videos per topic |
| `fetching_github_repos` | Fetch GitHub repositories per topic |
| `generating_topic_summaries` | Generate concise topic summaries with Vertex AI |
| `files_for_summaries` | Split video summaries into per-resource text files and build the filename/URL mapping CSV |
| `processing_files_to_firestore` | Deduplicate and ingest resources into Firestore |

> `fetching_transcripts` runs as a local script rather than a Cloud Function (see step 1).

## Deployment

* **Infrastructure:** Terraform
* **Containers:** Each API and the frontend has its own Dockerfile
* **Builds:** Cloud Build pushes the images to Artifact Registry, and they run on Cloud Run
* **Credentials:** Secret Manager
