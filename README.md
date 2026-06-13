# llm-zoomcamp-2026-code

## Setup: Running llama-server

### Download the model

```sh
curl -LsSf https://hf.co/cli/install.sh | bash
hf download llmware/granite-4.1-3b-gguf granite-4.1-3b-Q4_K_M.gguf --local-dir ./models
```

### Install llama.cpp

```sh
sudo apt install llama.cpp  # Debian/Ubuntu
```

### Start the server

```sh
llama-server -m ./models/granite-4.1-3b-Q4_K_M.gguf --port 8080
```

### Connect (OpenAI-compatible API)

```python
from openai import OpenAI

openai_client = OpenAI(
    base_url="http://localhost:8080/v1",
    api_key="not-needed",  # llama.cpp does not check the key, but the field is required
)
```

### Verify

```sh
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "test"}]}'
```
