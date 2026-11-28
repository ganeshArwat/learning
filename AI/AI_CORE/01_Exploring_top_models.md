## Fundamental Concepts
### Models
- Open-source
- Closed-source
- Multi-Modal
- Architecture
- Selecting a Model

### Tools 
- Hugging Face
- LangChain
- Gradio
- Weights and Biases
- Model

### Techniques
- Apis
- Multi-shot prompting
- RAG
- Fine-tuning
- Agentiazation


## Frontier Models
- Closed source models
- GPT from openai
- Claude from Anthropic
- Gemini from Google
- Grok from X.ai

## Open Source Models
- Llama from Meta
- Mixtral from Mistral
- Qwen from Alibaba Cloud
- Gemma from Google
- Phi from Microsoft
- DeepSeek from DeepSeek AI
- GPT-OSS from OpenAI

## Ways to use Models
- Chat Interfase
- Cloud APIs
    - LLM Api
    - Frameworks like LangChain
    - Managed AI cloud Services:
        - AWS Bedrock
        - Google Vertex
        - Azure ML

- Direct Interface
    - Hugging Face Transformers library with Ollama to run locally


## Calling openai api manually vs using openai package?

### example of calling openai api manually
```python
import requests
import os
from dotenv import load_dotenv

load_dotenv(override=True)

openai_api_key = os.getenv("OPENAI_API_KEY")


url = "https://api.openai.com/v1/chat/completions"

headers = {
    "Authorization": f"Bearer {openai_api_key}",
    "Content-Type": "application/json"
}

data = {
    "model": "gpt-3.5-turbo",
    "messages": [{"role": "user", "content": "What is the capital of France?"}]
}

response = requests.post(url, headers=headers, json=data)

print(response.json()["choices"][0]["message"]["content"])
```
### example of using openai package
```python
import openai
import os
from dotenv import load_dotenv

load_dotenv(override=True)

openai_api_key = os.getenv("OPENAI_API_KEY")

openai.api_key = openai_api_key

response = openai.ChatCompletion.create(model="gpt-3.5-turbo", messages=[{"role": "user", "content": "What is the capital of France?"}])

print(response.choices[0].message.content)
```

### example of using openai package with langchain
```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-3.5-turbo")

response = llm.invoke("What is the capital of France?")

print(response.content)