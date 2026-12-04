FROM python:3.11-slim
WORKDIR /app

# CPU-only torch. The default torch wheel pulls ~3 GB of CUDA libraries, which
# blows past Railway's 4 GB image limit on Trial/Free and is useless without a GPU.
RUN pip install --no-cache-dir torch --index-url https://download.pytorch.org/whl/cpu

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Bake the embedding model into the image so containers don't download it on every start
ENV HF_HOME=/app/.hf
RUN python -c "from sentence_transformers import SentenceTransformer; SentenceTransformer('BAAI/bge-small-en-v1.5')"

COPY app ./app

# API by default. Railway sets $PORT. The worker service overrides this with a
# custom start command (see README).
CMD ["sh", "-c", "uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8000}"]
