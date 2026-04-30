# AI-Powered-Code-Review-Assistant
📌 Overview
CodeSense automates the first pass of code review. It connects to the GitHub REST API, pulls PR diffs, runs each hunk through a fine-tuned CodeBERT classifier, and surfaces inline suggestions directly on a syntax-highlighted diff viewer.
The model was fine-tuned on 80,000+ real GitHub PR comments across Python, Java, and JavaScript repos. After INT8 quantization, it runs on CPU-only instances with a 4× smaller memory footprint and negligible accuracy loss.
Key Metrics:

🎯 87.4% accuracy on held-out PR comment test set
⚡ 200 req/sec inference throughput with batching
🧠 45ms average inference latency per request
📦 4× memory reduction via INT8 quantization (< 2% accuracy drop)


✨ Features

3-Class Issue Detection — Bugs, Style violations, Security vulnerabilities
GitHub PR Integration — Paste a PR URL and diffs are fetched automatically
Inline Suggestions — Issues highlighted directly on the diff with line-level annotations
Batch Inference — Server batches concurrent requests for GPU/CPU efficiency
Quantized Model — INT8 quantization for CPU-friendly deployment
REST API — Language-agnostic, integrate with any CI/CD pipeline
Confidence Scores — Softmax probabilities shown per suggestion


🧠 Model & Training
Base Model

CodeBERT (microsoft/codebert-base) — a RoBERTa model pre-trained on bimodal data (code + natural language) from GitHub
Fine-tuned for sequence classification (3 output classes)

Dataset
SourceSizePython PR comments (GitHub Archive)35,000Java PR comments28,000JavaScript PR comments17,000Total80,000+
Labels were automatically extracted from PR comment categories (bug-fix, style, security-related keywords) and manually verified on a 5,000-sample subset.
Training Config
pythonTrainingArguments(
    num_train_epochs=5,
    per_device_train_batch_size=32,
    learning_rate=2e-5,
    warmup_ratio=0.1,
    weight_decay=0.01,
    evaluation_strategy="epoch",
    load_best_model_at_end=True,
    metric_for_best_model="f1",
)
Results
ClassPrecisionRecallF1Bug0.890.860.87Style0.910.880.89Security0.840.810.82Overall87.4%
Quantization
pythonfrom torch.quantization import quantize_dynamic

quantized_model = quantize_dynamic(
    model,
    {torch.nn.Linear},
    dtype=torch.qint8
)
# Result: 4× smaller, <2% accuracy drop, CPU-deployable

🏗 Architecture
┌───────────────────────────────────────────────────────────────┐
│                      React.js Frontend                        │
│        (Diff viewer, inline annotations, PR URL input)        │
└───────────────────────────────┬───────────────────────────────┘
                                │ REST API
                                ▼
┌───────────────────────────────────────────────────────────────┐
│                   FastAPI Inference Server                    │
│         Request batching │ Rate limiting │ Auth (API key)     │
└────────────┬──────────────────────────────────┬──────────────┘
             │                                  │
             ▼                                  ▼
┌────────────────────────┐          ┌───────────────────────┐
│  CodeBERT Classifier   │          │   GitHub REST API     │
│  (INT8 Quantized)      │          │   (PR diff fetcher)   │
│  Tokenizer + Model     │          │                       │
└────────────────────────┘          └───────────────────────┘
Design decisions:

Batched inference — requests queued for 50ms, then processed together → ~4× throughput gain
INT8 quantization — enables deployment on free-tier CPU cloud instances
Streaming response — server sends suggestions as they're generated (Server-Sent Events)


🚀 Getting Started
Prerequisites

Python 3.11+
Node.js 20+
Docker (optional but recommended)
GitHub Personal Access Token (for PR fetching)

Option A — Docker (Recommended)
bashgit clone https://github.com/yourusername/codesense.git
cd codesense
cp .env.example .env   # Add your GITHUB_TOKEN
docker-compose up --build

Frontend: http://localhost:5173
API Docs: http://localhost:8000/docs

Option B — Manual Setup
bash# 1. Clone
git clone https://github.com/yourusername/codesense.git
cd codesense

# 2. Backend
cd api
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# Download + quantize the model
python scripts/download_model.py
python scripts/quantize_model.py

# Run API server
uvicorn main:app --reload --port 8000

# 3. Frontend (new terminal)
cd ../client
npm install && npm run dev
Environment Variables
env# api/.env
GITHUB_TOKEN=ghp_your_token_here
MODEL_PATH=./models/codebert-finetuned-int8
BATCH_WINDOW_MS=50
MAX_BATCH_SIZE=16
API_KEYS=key1,key2,key3          # comma-separated valid API keys

📡 API Reference
Analyze a PR
httpPOST /api/analyze/pr
Authorization: Bearer <api_key>
Content-Type: application/json

{
  "pr_url": "https://github.com/owner/repo/pull/42",
  "languages": ["python", "javascript"]
}
Response:
json{
  "pr_id": 42,
  "total_hunks_analyzed": 18,
  "issues": [
    {
      "file": "src/auth/middleware.py",
      "line": 47,
      "issue_type": "security",
      "confidence": 0.91,
      "suggestion": "Potential SQL injection — use parameterized queries instead of string formatting.",
      "severity": "HIGH"
    }
  ],
  "summary": {
    "bugs": 2,
    "style": 5,
    "security": 1
  },
  "latency_ms": 43
}
Analyze Raw Code
httpPOST /api/analyze/snippet
Authorization: Bearer <api_key>
Content-Type: application/json

{
  "code": "def get_user(id):\n    query = f'SELECT * FROM users WHERE id={id}'\n    ...",
  "language": "python"
}
Health Check
httpGET /api/health

🗂 Project Structure
codesense/
├── api/
│   ├── main.py                    # FastAPI app entrypoint
│   ├── routers/
│   │   ├── analyze.py             # Inference endpoints
│   │   └── health.py
│   ├── services/
│   │   ├── inference.py           # Batch inference engine
│   │   ├── github_client.py       # GitHub API integration
│   │   └── diff_parser.py         # PR diff → code hunks
│   ├── models/
│   │   └── classifier.py          # CodeBERT model wrapper
│   └── scripts/
│       ├── download_model.py      # Pull from HuggingFace Hub
│       ├── quantize_model.py      # INT8 quantization
│       └── evaluate.py            # Test set evaluation
│
├── training/
│   ├── dataset/
│   │   ├── collect_data.py        # GitHub Archive scraper
│   │   └── preprocess.py          # Tokenization + label encoding
│   ├── train.py                   # Fine-tuning script
│   └── config.yaml                # Training hyperparameters
│
├── client/                        # React.js frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── DiffViewer.jsx     # Syntax-highlighted diff
│   │   │   ├── InlineComment.jsx  # Issue annotation overlay
│   │   │   └── PRInput.jsx        # URL input + submit
│   │   └── App.jsx
│   └── vite.config.js
│
├── docker-compose.yml
├── requirements.txt
└── README.md

🧪 Testing
bash# Model evaluation on test set
python training/evaluate.py --model-path models/codebert-finetuned-int8

# API tests
cd api && pytest tests/ -v

# Load test (200 req/sec benchmark)
k6 run load-tests/inference-load.js

📈 Performance Benchmarks
ConfigLatency (avg)ThroughputMemoryFP32 (base)61ms52 req/sec1.6 GBFP32 + batching48ms140 req/sec1.6 GBINT8 + batching45ms200 req/sec410 MB
