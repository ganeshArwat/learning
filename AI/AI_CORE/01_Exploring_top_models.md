# **AI Engineering – Fundamental Concepts, Models, APIs & Local LLMs**

## **1. Fundamental Concepts**

### **1.1 Models**

An AI model is a mathematical system trained on data to recognize patterns and generate predictions or outputs.

An LLM (Large Language Model) is a type of AI model trained on large amounts of text to understand and generate human language.

Examples:

- GPT models – OpenAI
- Claude models – Anthropic
- Gemini models – Google
- Llama models – Meta
- Qwen models – Alibaba

**How an LLM works at a high level:**

**Input Prompt**

"Explain artificial intelligence"

**Tokenization**

Text is converted into tokens

**Transformer Model**

Processes context and predicts next tokens

**Output Generation**

Generates a response token by token

#### **A. Open-source vs Closed-source models**

| Feature       | Open-weight models    | Closed-source models            |
| ------------- | --------------------- | ------------------------------- |
| Model weights | Available to download | Not publicly available          |
| Customization | Often possible        | Usually through APIs            |
| Hosting       | Local or cloud        | Usually provider infrastructure |
| Cost          | Infrastructure cost   | API usage cost                  |
| Control       | Greater control       | Provider-dependent              |
| Examples      | Llama, Qwen, Gemma    | GPT, Claude, Gemini API models  |

**Important terminology:** Open-source and open-weight are not exactly the same.

- Open-source: Source code and other components are available under an open-source license.
- Open-weight: Trained model weights are available, but training data, code or usage rights may be restricted.

Many popular downloadable LLMs are more accurately described as open-weight models.

#### **B. Multimodal Models**

A multimodal model can process or generate more than one type of data.

Traditional text-only LLM:

- Input: Text
- Output: Text

Multimodal LLM:

- Input: Text, images, audio, video
- Output: Text, images, audio or other supported modalities.

Examples:

| Modality     | Example use case               |
| ------------ | ------------------------------ |
| Text         | Chatbot                        |
| Image        | Understand an uploaded receipt |
| Audio        | Speech recognition             |
| Text + Audio | Voice assistant                |
| Video        | Analyze video content          |
| Image + Text | Answer questions about images  |

<img src="https://images.openai.com/static-rsc-4/TQjM_mw-lgvgU0CBv14meaDJANRgvexGgoeXRRne6MdBZjKV6nak4tDXVYKFZHNtLDYfiw92UAkVbA6OHlBhXu7vkoXtBUu0WcCy3QYAdraZmXJuQGTQwKwAzW4wou9Lt1CuIp1-wpivKdWLbTtYqycjpR2kx3DOe5dM7TVW1LM?purpose=inline" width="500">

![AI and Language  - Scaler Topics](https://images.openai.com/static-rsc-4/YXqyOpiSNS7ci5YpLzwhdr1oiVWUhRH5eN7Pi0sZzF40hWDwnVaSWRlF8fwT6qoLTnJqbl-vL1vqrWJsClpLhXm7txLlHBU_r7DYrr5iJfNkq65tGZTN6fRiGK69oXIu8y_COcmprDs7l3svLYZhwloF7yfbhNFe2x7kUh456mw?purpose=inline)

![How Multimodal LLMs Actually Work: Part 1 — Foundations and Vision Processing | by Sweety Tripathi | Coinmonks | Medium](https://images.openai.com/static-rsc-4/EubOZQTTxEDDJiLTaYbHc6FpiOzPA4UCXTiPN34Y34__WY_Ayo5MH_Q3ZgvZumWdd-PB1wDTfj5a3uknyTURTMp7ptUqUGn9FrENxYERUG4DOZl34ioAp_2X8YklsdotMxcEw3XpR2Cl8WawgXQts6PF012Jlpp_OLR8r9dQT_g?purpose=inline)


**Real-world example:** A user uploads a photo of a damaged package and asks, "What is wrong with this package?"

A multimodal model can analyze the image and answer using natural language.

#### **C. Model Architecture**

Model architecture describes how the internal components of a model are organized and how information flows through it.

The Transformer architecture is the foundation of most modern LLMs.

Important concepts:

1. **Encoder:** Processes input and creates contextual representations.
2. **Decoder:** Generates output tokens.
3. **Self-attention:** Determines which other tokens are important when processing a token.
4. **Feed-forward network:** Processes representations after attention.
5. **Token embeddings:** Converts tokens into numerical representations.

Three common architecture categories:

| Architecture    | Main purpose                    | Examples         |
| --------------- | ------------------------------- | ---------------- |
| Encoder-only    | Understanding text              | BERT             |
| Decoder-only    | Generating text                 | GPT, Llama, Qwen |
| Encoder-decoder | Input-to-output transformations | T5               |

Most modern conversational generative LLMs use decoder-only Transformer architectures.

#### **D. Selecting a Model**

Choosing a model is an important AI engineering decision.

Do not select a model simply because it is popular.

Evaluate:

| Factor             | What to consider                      |
| ------------------ | ------------------------------------- |
| Accuracy           | Does it solve your problem correctly? |
| Reasoning          | Can it handle complex instructions?   |
| Latency            | How quickly does it respond?          |
| Cost               | What is the cost per request/token?   |
| Context window     | How much information can it process?  |
| Multimodal support | Does it support image/audio/video?    |
| Privacy            | Where is the data processed?          |
| Deployment         | Cloud API or local infrastructure?    |
| License            | Are commercial uses permitted?        |

**Example: Selecting a model for a customer-support chatbot**

- Simple FAQ: Smaller, cheaper model.
- Complex technical support: Stronger reasoning model.
- Document-based support: Model with a RAG pipeline.
- Private company data: Consider approved private deployment or an appropriate managed service.

**Senior engineer insight:** Model selection should be based on evaluation using your own test dataset, not only benchmark rankings.

### **1.2 Tools**

AI engineers use different tools throughout the AI development lifecycle.

#### **A. Hugging Face**

<img alt="MTEB Leaderboard - a Hugging Face Space by mteb" src="https://images.openai.com/static-rsc-4/7gWk-ifaxMvDUAvXO0hC6zoU7a2YPJ7qh1IdZxg72H1qn06UmNIuLBVq1wSorq_I7VouyOXMNZAlvXzhrUyP0umH2qV9t3xesqTCnl5r6bTbhgMTQmZne3kEoYW5NAqd5_X2Sh1hs3W9B-13fZeHyCsI-HjErQ4ieEsx5ltz-pk?purpose=inline" width="100" />

**Hugging Face**

Model hub, datasets and ML libraries

[Official website](https://huggingface.co/?utm_source=chatgpt.com)

Hugging Face is a platform and ecosystem for machine learning and AI development.

Main components:

- **Model Hub:** Discover and download pretrained models.
- **Datasets:** Access training and evaluation datasets.
- **Transformers:** Load and use pretrained models.
- **Tokenizers:** Convert text into tokens.
- **PEFT:** Parameter-efficient fine-tuning.
- **Accelerate:** Simplify distributed and hardware-aware training.

Example:

```
from transformers import pipelinegenerator = pipeline(    "text-generation",    model="distilgpt2")result = generator(    "Artificial intelligence is",    max_new_tokens=50)print(result[0]["generated_text"])
```

Use Hugging Face when you want to explore open-weight models, work with tokenizers, fine-tune models or build local inference workflows.

#### **B. LangChain**

[Upsurge | Sovereign Agentic Infrastructure](https://images.openai.com/static-rsc-4/aLIlKpJiXKJl6y-cJpfmvEqD35lbjmlL5Ns-gvZ2aSkAsHQSX39cfCm1QJ4aj5WYA36Ci_eYlGv7Ohjzeo-hsPl_cbe_saFAhv851oGz_leTTu7CjeEsJnmzG4DC0uiJ_FmjYcU5_mUhE1sRSG_k0fgsvMywESiZF1q_i2JMWCE?purpose=inline)

**LangChain**

Framework for building LLM applications

[Official website](https://www.langchain.com/?utm_source=chatgpt.com)

LangChain helps developers connect LLMs with external components.

It provides abstractions for:

- Connecting to different LLM providers.
- Prompt templates.
- Document loaders.
- Text splitting.
- Retrievers.
- Tool calling.
- Agents.
- Output parsers.

Example:

```
from langchain_openai import ChatOpenAIllm = ChatOpenAI(    model="YOUR_SUPPORTED_MODEL")response = llm.invoke(    "Explain RAG in simple words")print(response.content)
```

**Without LangChain:** You can directly call the provider API.

**With LangChain:** You can use a common framework to integrate models and build more complex workflows.

Note: LangChain is not an LLM. It is a framework for building applications around LLMs.

#### **C. Gradio**

[Gradio Logo PNG Vectors Free Download](https://images.openai.com/static-rsc-4/4wDtpVT5l_N_e73krsTM4mKiBqB95Gix_V68Frp1AFCihGCtD2_tLReC7gQklOAIXeAhjZrB_nLbop3ElSkpNMdC0i7G08BpYOOFtKLVrwNN1XMr70EnYuYbZ13uClQ6fZIgWIyKhUGWq8VFe1tQKTYtTcyibwRRaHJM-dzDeXE?purpose=inline)

**Gradio**

Create interfaces for AI applications

[Official website](https://www.gradio.app/?utm_source=chatgpt.com)

Gradio helps you create a web interface for Python-based ML and AI applications.

Example:

```
import gradio as grdef generate_response(message):    return f"You said: {message}"demo = gr.Interface(    fn=generate_response,    inputs="text",    outputs="text",    title="My AI Chatbot")demo.launch()
```

Use cases:

- Chatbot interface.
- Image classification demo.
- Audio transcription interface.
- LLM experimentation.
- Model demonstration.

#### **D. Weights & Biases (W&B)**

[W&B releases Articles & Tutorials by Weights & Biases](https://images.openai.com/static-rsc-4/Ipc6NLPK2OGiyH_DSZMcJoiHVw89vNIq6baDZTVsZPMGIxjfTxny0SzEFHaXQb9Nkb3BaWlhBbX_iDVDEK0UOr98AzPxpbrXEU4ddMA5p28qO_CobszDn0c7lLkDdln6axMRdyvbtSVJ6u9F7IIaxC5w2MjY1f5b1rKyAatSUTI?purpose=inline)

**Weights & Biases**

Experiment tracking and model evaluation

[Official website](https://wandb.ai/?utm_source=chatgpt.com)

W&B is used to track and monitor machine learning experiments.

Important capabilities:

- Experiment tracking.
- Training metrics.
- Hyperparameter tracking.
- Model comparison.
- Dataset and artifact versioning.
- Evaluation and observability workflows.

Example:

```
import wandbwandb.init(    project="ai-engineering-learning",    config={        "model": "llama",        "learning_rate": 0.001,        "epochs": 5    })wandb.log({    "accuracy": 0.95,    "loss": 0.12})wandb.finish()
```

Why is this useful?

Imagine you fine-tune three models with different parameters. W&B helps you compare their performance instead of relying on memory or manually maintained spreadsheets.

#### **E. Model**

A model is the actual trained AI system that performs inference.

Examples:

- GPT-5.1
- Claude Sonnet
- Gemini
- Llama
- Qwen

Remember the distinction:

| Tool         | Responsibility                     |
| ------------ | ---------------------------------- |
| Hugging Face | Discover and use models            |
| LangChain    | Build LLM application workflows    |
| Gradio       | Build AI user interfaces           |
| W&B          | Track and evaluate experiments     |
| Model        | Generate predictions and responses |

### **1.3 Techniques**

These are the techniques you will repeatedly use when building AI applications.

#### **A. APIs**

An API (Application Programming Interface) allows two software systems to communicate.

In AI engineering, APIs allow your application to communicate with an AI model hosted by a provider.

Example architecture:

**Frontend**

React application

**Backend**

Node.js / Python / PHP

**LLM API**

OpenAI / Gemini / Claude

**Model Response**

Typical API workflow:

1. Obtain an API key.
2. Configure authentication.
3. Prepare a request.
4. Send the request to the provider.
5. Receive the response.
6. Process and return the result.

Important API concepts:

- Endpoint
- HTTP methods (GET, POST, PUT, DELETE)
- Headers
- Request body
- Response body
- Authentication
- Rate limits
- Error handling
- Streaming

#### **B. Multi-shot Prompting**

Prompting is the process of providing instructions and context to an LLM to obtain the desired output.

There are different prompting approaches:

| Technique | Explanation                        |
| --------- | ---------------------------------- |
| Zero-shot | Give instructions without examples |
| One-shot  | Give one example                   |
| Few-shot  | Give multiple examples             |

Example – Zero-shot:

```
Classify this review as Positive or Negative.

Review: The product is excellent.

Output:
```

Example – Few-shot:

```
Classify the review as Positive or Negative.

Review: Amazing quality and fast delivery.
Sentiment: Positive

Review: Very poor product. Not worth the money.
Sentiment: Negative

Review: The product is excellent.
Sentiment:
```

The examples help the model understand the expected input-output pattern.

**Why use few-shot prompting?**

- Improve output consistency.
- Demonstrate the expected format.
- Guide classification.
- Provide domain-specific examples.
- Reduce ambiguity.

#### **C. RAG (Retrieval-Augmented Generation)**

RAG combines information retrieval with LLM generation.

It allows an LLM to answer questions using external documents or knowledge sources.

Problem:

An LLM may not know your company's internal policies, latest documents or private database records.

Solution: RAG.

[Fine-Grained Authorization for RAG: Why FGA Is Non-Negotiable | miniOrange](https://images.openai.com/static-rsc-4/EGCvyLHQNLicviQ_8ZlJEpSdir1v9IlEnjsQDUSnbOah4BLwdoeUeJ0RiJMEqmuM_1bDkj8j5qIUprEuth3WH_iwKcFVXBx-FBrltHCqiBR7y7r87NIXLc-Vye9sU3mq6gVrYZ5YQgQQWKAJvrBlrS8-viNBctOHRpTbzDbVTo8?purpose=inline)

[miniorange.com](https://www.miniorange.com/blog/fine-grained-access-control-for-ai-agents/?utm_source=chatgpt.com)

RAG workflow:

1. Collect documents.
2. Split documents into smaller chunks.
3. Convert chunks into embeddings.
4. Store embeddings in a vector database.
5. Convert the user's question into an embedding.
6. Retrieve relevant chunks.
7. Add retrieved context to the prompt.
8. Generate an answer using the LLM.

Example:

A company uploads its HR policy documents.

User asks:

"How many casual leaves can I take?"

The system retrieves the relevant HR policy and provides it to the LLM, which generates an answer grounded in that document.

**Important:** RAG does not train or modify the underlying model. It supplies relevant external context at inference time.

#### **D. Fine-tuning**

Fine-tuning means taking a pretrained model and training it further on a specialized dataset.

Example:

You have a general-purpose LLM and want it to consistently respond in a particular customer-support style.

You prepare examples:

```
{
  "input": "Where is my shipment?",
  "output": "Please share your tracking ID so I can help you track your shipment."
}
```

You train the model using many examples like these.

Common approaches:

- Full fine-tuning.
- Supervised fine-tuning (SFT).
- LoRA (Low-Rank Adaptation).
- QLoRA (Quantized LoRA).

**RAG vs Fine-tuning**

| RAG                                      | Fine-tuning                            |
| ---------------------------------------- | -------------------------------------- |
| Provides external knowledge              | Changes model parameters               |
| No model training required               | Requires training                      |
| Good for frequently changing information | Good for behavior and task adaptation  |
| Can cite retrieved sources               | Does not inherently provide citations  |
| Updates documents without retraining     | Dataset updates may require retraining |

Example decision:

- Need an AI chatbot to answer from company PDFs? → RAG.
- Need a model to consistently follow a specialized output style? → Fine-tuning.
- Need both? → Combine RAG and fine-tuning where justified.

#### **E. Agentization (AI Agents)**

Agentization means extending an LLM application with tools, actions and decision-making capabilities.

A traditional chatbot responds to questions.

An AI agent can perform actions to achieve a goal.

Example:

User: "Find my shipment status and email me the update."

A shipment-support agent might:

1. Understand the request.
2. Identify the required tools.
3. Call the shipment tracking API.
4. Read the tracking status.
5. Prepare an email.
6. Send it after receiving the required authorization.

[Was macht ein System zu einem Agenten?](https://images.openai.com/static-rsc-4/w-h-p4zQ19pTcNAjBjMVsnG2dKUlF9rElxTK8W1j_NtYsDOX3xNzFplJFuA27I_mq2zhVuVEcP2G4JPkOeq0lObk7JsLc1LkR6DfLTcZaPFwokuwkT6NH99tPHnSWbMaP0zj4iVkXBLfsCDSiY739o6fkDGYR7s0c2CKaLcX8JI?purpose=inline)

[jambitai.com](https://www.jambitai.com/post/what-makes-a-system-an-agent-1?utm_source=chatgpt.com)

Important components:

- LLM: Decision-making component.
- Tools: External capabilities.
- Memory/state: Maintains relevant context.
- Planning: Determines the next steps.
- Execution: Calls tools.
- Observation: Processes tool results.

**Important distinction:**

An LLM does not automatically become an agent simply because it has a prompt. An agent requires an execution loop and the ability to interact with tools or external systems.

## **2. Frontier Models**

Frontier models are highly capable models at the leading edge of AI development.

They generally offer advanced reasoning, coding, multimodal capabilities or other high-performance capabilities.

### **2.1 Closed-source / Proprietary Models**

#### **A. GPT – OpenAI**

[Chatte mit den besten KI-Modellen der Welt.](https://images.openai.com/static-rsc-4/5WMgkKYZPRc8FKemY4U2q-9SgbBfKC6LnjgRJhp12FkyjqYQq4WTU8kliZxAQUobXMJLDXGnT0xo0D9bj1RUhAZeS-AFAyZmL4-OKw_eCN2bGTcubYYvlMYXbichcH6tDbjOAkp088W09tpvel4Hvv9kgFV3iKobqn5tdJksZZU?purpose=inline)

**GPT**

[OpenAI official website](https://openai.com/?utm_source=chatgpt.com)

GPT is a family of models developed by OpenAI.

Common application areas:

- General-purpose assistants.
- Coding.
- Reasoning.
- Data analysis.
- Image and audio understanding.
- AI agents.

#### **B. Claude – Anthropic**

[Claude](https://images.openai.com/static-rsc-4/cLHBfiXuOV35_PSb5wC1jXivsAXbOR_8j6QIuMUVJNmHhvqDTZSAjip3DZXEZE8rrigO3zrBPXPTm3OPFqtXG1oYbfxtfR2epfKwRiaR-r0auw26KWwnnPiRgtOfu6qqeScD6KjrINNkb8STcXPBIHcixXdk1xpiKuwC8UdBT_8?purpose=inline)

**Claude**

[Anthropic official website](https://www.anthropic.com/?utm_source=chatgpt.com)

Claude is a family of LLMs developed by Anthropic.

Common use cases:

- Coding assistance.
- Long-document analysis.
- Complex reasoning.
- Writing and summarization.
- Tool-based workflows.

#### **C. Gemini – Google**

[Gemini – Google’s AI Assistant for Smart Conversations & Productivity – Daidu.ai](https://images.openai.com/static-rsc-4/ptJvxAnbpHSz9oKwhiZCWU9MTvmPl997rGrZd4wqTgvg18xJPt8X3ASwCANnmkTN4cvnMJqTW5csYg-Wx_SyU_pL6waVf_YLfxdwlsLklzd2H22udrktQ6oVGaeLOvjKRl8y4lJCZGtYV2I-4GwcwBjAGawfKX-wZYbv6TzRORU?purpose=inline)

**Gemini**

[Google Gemini](https://gemini.google.com/?utm_source=chatgpt.com)

Gemini is Google's family of multimodal AI models.

Common use cases:

- Text generation.
- Image understanding.
- Audio and video processing.
- Coding.
- Long-context applications.

#### **D. Grok – xAI**

[Sehoon Kim](https://images.openai.com/static-rsc-4/5Uk4bjzlx45byAAy7MG5lvWAb1bC9KVE_YumkgXT_eLidnk3HUwiAKT3iJVU5tUzedSwNeQX_LDsxrfJcdFfREFcY_Cfm6-p0_D3Y2QH99_0nHi5mXBxAgohhUmhaBS3AaMm2jbh0HCDKCBWnhz6IMy4mdwoAUsaYEsbxx12K9I?purpose=inline)

**Grok**

[xAI official website](https://x.ai/?utm_source=chatgpt.com)

Grok is developed by xAI.

Common application areas:

- General-purpose AI assistance.
- Coding.
- Reasoning.
- Information and search-related workflows.
- Multimodal applications, depending on the model.

**Remember:** Frontier models evolve rapidly. Model names, capabilities, context windows and pricing change frequently. Always check the provider's current model documentation before selecting a production model.

## **3. Open-weight Models**

Open-weight models allow developers to download model weights and run inference using compatible infrastructure.

These models are especially useful for learning model deployment, fine-tuning and local inference.

### **3.1 Popular Open-weight Model Families**

[AI Software Testing & QA Automation Services | Mammoth-AI](https://images.openai.com/static-rsc-4/UC7paDq0HxpjIGjb0jcIybRMJRHalhF5nf_c_yHvB6OQ0QnI6BqAcoxDnytrPqRO0otUzugutj6R7IxOFGOZWmeIRYqvuG14n7nJ7Rz4taju8F6Cx1xWi5GU4pWpujECUJu1MQEoIXja3kaN_ppgU8--rxW9VQEvyW4xgkFoJCU?purpose=inline)

**1. Llama – Meta**

General-purpose language models for chat, reasoning and application development.

[Official website](https://www.llama.com/?utm_source=chatgpt.com)

[Mistral AI Icon Logo PNG Vector (SVG) Free Download](https://images.openai.com/static-rsc-4/8QGwQ_uFRnX43oxPCiNazlgM511H04J2bv17oObWJga9UJfaapfxIQly6Od1L8Y61f2HnTez3HhEAac3fquwIF8WRCTUQIWiLR5J5X-IhhZxQqhNUUcv8cKR4JS2D1um10nib_hETEZZJxw0dxmrBR_8QmKefuekm9Xy5cvOIYc?purpose=inline)

**2. Mixtral – Mistral AI**

Known for mixture-of-experts (MoE) architecture.

[Official website](https://mistral.ai/?utm_source=chatgpt.com)

[Alibaba Launches Open Source Qwen Image Edit: A "ChatGPT Moment" for Images](https://images.openai.com/static-rsc-4/OtVKkLJG9OcXw1r1zXC89PVMuFbVS7drqe7sIWDWDYxuXoCRKvkuWs9kJcW2Nr_wW-XSX8Y4jMOVdixpgHT9WkWmU75CEY4o2jUMIwVnu9BNtEw_xfBTQf9FzUclEyNUqtgMqDKJ5TqxbLRwU0Q5P_yWJvX9M395uAipUk53LfM?purpose=inline)

**3. Qwen – Alibaba**

Models for text, coding, reasoning and multimodal applications.

[Official website](https://qwen.ai/?utm_source=chatgpt.com)

[Unveiling the Potential of Gemma as Open Source LLM | by JOAN SANTOSO | Medium](https://images.openai.com/static-rsc-4/6_Yhk3Zv4h4NhQuSP3c1gBJyIZ2cLX04ZyD6T7SkeWVk-UDSHc6-yW-S0Vmmu0dt6FKfvjXmwxxlxHiVBTKtkCJTkXKXgTgTT72iFlAZrwalNci8IDPdmmYZSPgJZmouQrN7nB12f2UoOILp48vPgGiKeqfJOvf3Z90JC3Lfa4w?purpose=inline)

**4. Gemma – Google**

Lightweight models designed for research and application development.

[Official website](https://ai.google.dev/gemma?utm_source=chatgpt.com)

[マイクロソフト最新AIモデル「Phi-4」シリーズ徹底解説：マルチモーダルとミニの技術的特徴と活用シーン](https://images.openai.com/static-rsc-4/7d0XZBHJ65uEQ5JkaHxzKsfk7XhhOeyazPOoUJsvDCh9gsLe-oO_IFdpijzryNAfWkBkknysM9cEvpja8n1QceLeLYDrw-krJ-wJwiTcbL0JmiPlXvrEO1lh8F94NP8DM2kxhPB9EwjjKownAUEWK7AaheHX0UTAIrvwuCfseGA?purpose=inline)

**5. Phi – Microsoft**

Small language models designed for efficient inference and specialized tasks.

[Official website](https://azure.microsoft.com/en-us/products/phi?utm_source=chatgpt.com)

[DeepSeek AI - Guidance for Safe Use | Staff Gateway](https://images.openai.com/static-rsc-4/PmzUdcH1NRFQS50s3q_fRh5sUveTYu38a_vH3GnMZqyv_smXqhc8oko6w8F58qMAMpcN9y1YI2K9cn3b_okSuxjvBMZt0qB_yaB8BqaW0zjQFO1X6XqfBJtaMDd_VDY4UCan8HX7632smW3YTRMI0tDL9sB-dPK3JVJzPrlMKqg?purpose=inline)

**6. DeepSeek – DeepSeek**

Models focused on reasoning, coding and general-purpose tasks.

[Official website](https://www.deepseek.com/?utm_source=chatgpt.com)

[Codeless Factory | Slimme processen. Minder handwerk. Meer groei.](https://images.openai.com/static-rsc-4/hD-YRYka-d9Bao7jPhjOanF-UZPqimUAUhFjY9Bk62oXLufhvgFxOuqU0kF1bm1qABwpJUm2QjCiFViDvAeKPuVuljnu7euHrz7beyTfbvzkpHAK7995X8Rcjs7P1YtIOvjs05Xxcmf6rbi5oGoHgHd2DzVyh0czhjcdO7DaL8A?purpose=inline)

**7. GPT-OSS – OpenAI**

Open-weight models released by OpenAI for local and self-managed inference.

[Official website](https://openai.com/open-models/?utm_source=chatgpt.com)

### **Important concept: Mixture of Experts (MoE)**

MoE is a model architecture where multiple specialized expert networks exist inside the model.

Instead of activating every expert for every token, a routing mechanism selects a subset of experts.

Benefits:

- Efficient computation.
- Specialized expert networks.
- Potentially lower inference computation compared with activating all parameters.

**Important:** Total parameter count and active parameter count are different. A large MoE model may activate only a fraction of its parameters for a particular token.

## **4. Ways to Use AI Models**

There are three major ways to interact with AI models.

### **4.1 Chat Interface**

The easiest way to use an LLM is through its chat interface.

Examples:

- ChatGPT
- Claude
- Gemini
- Grok

[32 Chatbot UI Examples from Product Designers](https://images.openai.com/static-rsc-4/s_yePbjN9tPY5MaRiPMmu29vWpmDC9g-SotRtDx65hDmBKsOi3q5IpqxxHO0JMBUJTdiKDF17uVC7UTouQfaEih9XgLgMZbAVEbvEh2Kn4fDPGBOWxXAg-mrHbYLeNtwKv39GP98PAhOPIVK_y-81Ny7UMORC3t_gZtPzNt1AM8?purpose=inline)

[Google AI Overviews Generate Tens of Millions of False Answers Hourly - The Future Herald](https://images.openai.com/static-rsc-4/cvVzJJBAVrRW7UQ-wEmRfWCXV4i07Kq8ugG_iy51GIgGnOtnA2CZQYHmUgDJJW2j0KhC0wzWeW7Z_2DR5LtPsrahuTQcZ6wyJFV99xCp-5V2bDLGCN8fp-gbL_q406YiAXE2Io4Tit3WTka0_nqyB8Dra4tBrm0oaPKouNi-RBw?purpose=inline)

[How to use preset styles in a chat in Claude.ai - Guideflow Tutorials](https://images.openai.com/static-rsc-4/-M9Fln8eAvJV_6aa1TWqzxLMk4XE8goNKukU7QXRICOpLdJjb-86cA--9R4XrjdaEOroXODyYbf84Hluu4r3kWrfQzvMC5buXd76STOizsAPOqliPu8gc9TI6sGEsmwZsj7uig1r8V80cFqJh8O5coGDaRb7MTqePJTgEFetsrY?purpose=inline)

8

**Advantages:**

- No coding required.
- Easy experimentation.
- Useful for testing prompts.
- Good for learning model capabilities.

**Limitations:**

- Limited application-level customization.
- Difficult to integrate directly into your own product.
- Less control over backend workflows.

### **4.2 Cloud APIs**

You can connect your application to models hosted by AI providers.

Your application sends requests over HTTP and receives model responses.

There are three common approaches.

#### **A. Direct LLM API**

Examples:

- OpenAI API
- Anthropic API
- Google Gemini API
- xAI API

You communicate directly with the model provider.

Example:

```
from openai import OpenAIclient = OpenAI()response = client.responses.create(    model="YOUR_SUPPORTED_OPENAI_MODEL",    input="Explain artificial intelligence")print(response.output_text)
```

#### **B. Frameworks like LangChain**

Instead of implementing provider-specific integrations and workflows yourself, you can use frameworks such as LangChain.

Example:

```
from langchain_openai import ChatOpenAIllm = ChatOpenAI(    model="YOUR_SUPPORTED_MODEL")response = llm.invoke(    "Explain artificial intelligence")print(response.content)
```

LangChain can help you switch between providers, integrate retrievers and build agent workflows.

#### **C. Managed AI Cloud Services**

These services provide infrastructure to deploy, access, manage and scale AI models.

[Enabling AWS Glue Data Quality. In today’s data-driven world… | by Arun Kumar Nagaraj | Medium](https://images.openai.com/static-rsc-4/N8K75h0wAzX3WvXGurcyky_B7bYa7MeBhK5L0prvasTy88EeHydqeWTcLXUzpHS1qlvNHIvmvs9G-qxrUTk8NW4i5-3qLWwWi4vFt6cGTwU3KVDrubANHGbCq_DryCmBvXHTj0oSMhfnNJ3nCmQKOrr_GtdWP2Kc0kmC7j4TQQQ?purpose=inline)

**Amazon Bedrock**

Access supported foundation models through AWS-managed infrastructure.

[Official website](https://aws.amazon.com/bedrock/?utm_source=chatgpt.com)

[Leading Trainers of Prompt Design in Vertex AI Course| Expert Training Program in Prompt Design in Vertex AI | SpringPeople](https://images.openai.com/static-rsc-4/sHRgV85Az6GzCrR9pDqxKEP7bLyppjRnY3dKPe9fqg7CBktK8YHmvh5TVULs-8vrsHDlkOS3iLBN2b40HyTU_mM1s5KoLVppofenVV3CDHPrlsIR-V2Gfl_QteBVbzNP4A_eJqnuhUONtwurFbkv_SUu6UW6YqWxiybZ0WRnkE8?purpose=inline)

**Google Vertex AI**

Build, deploy and manage machine learning and generative AI applications on Google Cloud.

[Official website](https://cloud.google.com/vertex-ai?utm_source=chatgpt.com)

[Microsoft Foundry documentation | Microsoft Learn](https://images.openai.com/static-rsc-4/6E8AhURm47T6kajY8MBwMRvpii-aujKwvHqO9T2AiLlyWWr29bZwCwcjsHLbjN-t2wNuKD2Gjjfk-uGveylGKGPoZe_P7tj7BaIxFCk9p_pPXcroZ4XHyRLfTIG6UdMC4TOaRK8E2hfwlke--VZ8J8Y0PbdsmV9N8eydQMCB2q8?purpose=inline)

**Azure AI Foundry**

Microsoft's AI platform for building, deploying and managing AI applications and models.

[Official website](https://ai.azure.com/?utm_source=chatgpt.com)

Note: Azure Machine Learning and Azure AI Foundry are related but distinct Azure services. Azure Machine Learning focuses on the broader ML lifecycle, while AI Foundry focuses on developing and managing generative AI applications.

### **4.3 Direct Interface – Running Models Locally**

You can run open-weight LLMs on your own computer without sending inference requests to an external model API.

Two important tools:

**A. Hugging Face Transformers**

A Python library for loading and running pretrained models.

```
from transformers import pipelinegenerator = pipeline(    "text-generation",    model="distilgpt2")result = generator(    "The future of AI is",    max_new_tokens=50)print(result)
```

**B. Ollama**

[library](https://images.openai.com/static-rsc-4/iC1pWAxAtGlF4Ppu29pYJyVUYAbL82h0-gEOW2HQi0zMl9OmzSvHrPi1eTJDH-AVbmsne3GGNBazLlCcbxkWQRLQOFsa4cFgyFS1jyYu5fe69eCBdVZE0k1UFHCLXSwVpZTS1U9emNxTbqerTeI9EEnS2WHR7fvgsEfo6fwCP3o?purpose=inline)

**Ollama**

Run and manage LLMs locally

[Official website](https://ollama.com/?utm_source=chatgpt.com)

Ollama simplifies downloading, running and managing local LLMs.

Example commands:

```
# Download and install Ollama from ollama.com first

# Download a model
ollama pull llama3.2

# Run the model
ollama run llama3.2

# List downloaded models
ollama list

# See running models
ollama ps
```

You can interact with the model directly through the terminal.

**Why Ollama is useful:**

- Run models locally.
- Experiment with different models.
- Avoid per-token cloud API charges.
- Build private prototypes.
- Expose a local API for your applications.

**Hugging Face Transformers vs Ollama**

| Feature               | Transformers                    | Ollama                    |
| --------------------- | ------------------------------- | ------------------------- |
| Primary purpose       | Model development and inference | Local model execution     |
| Customization         | Extensive                       | Simpler runtime interface |
| Model loading         | Python code                     | CLI/API                   |
| Fine-tuning           | Supports integrations           | Not its primary purpose   |
| Beginner friendliness | Moderate                        | High                      |

**Important:** Local inference is not automatically free of cost. You still need hardware, memory, electricity and storage. Model performance depends heavily on your CPU, GPU, RAM and model size.

## **5. Calling OpenAI API Manually vs Using the OpenAI Package**

This is an important concept because it teaches you how SDKs work internally.

First understand:

**The OpenAI Python package is an SDK (Software Development Kit).**

It provides convenient Python methods for communicating with the OpenAI API.

Both approaches ultimately send HTTP requests to the same API.

### **5.1 Manual API Call Using Requests**

Your example:

```
import requestsimport osfrom dotenv import load_dotenvload_dotenv(override=True)openai_api_key = os.getenv("OPENAI_API_KEY")url = "https://api.openai.com/v1/chat/completions"headers = {    "Authorization": f"Bearer {openai_api_key}",    "Content-Type": "application/json"}data = {    "model": "YOUR_SUPPORTED_MODEL",    "messages": [        {            "role": "user",            "content": "What is the capital of France?"        }    ]}response = requests.post(    url,    headers=headers,    json=data,    timeout=30)response.raise_for_status()print(    response.json()["choices"][0]["message"]["content"]
```

**How does this work?**

1. `requests` is a Python HTTP library.
2. `url` specifies the API endpoint.
3. `headers` contains authentication and content type.
4. `data` contains the model and user prompt.
5. `requests.post()` sends the HTTP request.
6. The server processes the prompt and returns JSON.
7. We extract the generated text.

The important thing is that you manually manage the HTTP communication.

### **5.2 Using the OpenAI Python Package**

Your original example uses an older SDK interface.

The modern approach is:

**Installation:**

```
pip install openai python-dotenv
```

Create `.env`:

```
OPENAI_API_KEY=your_api_key
```

Python code:

```
import osfrom dotenv import load_dotenvfrom openai import OpenAIload_dotenv()client = OpenAI(    api_key=os.getenv("OPENAI_API_KEY"))response = client.chat.completions.create(    model="YOUR_SUPPORTED_MODEL",    messages=[        {            "role": "user",            "content": "What is the capital of France?"        }    ])print(response.choices[0].message.content)
```

### **5.3 Understanding the Difference**

| Feature            | Requests           | OpenAI SDK                           |
| ------------------ | ------------------ | ------------------------------------ |
| HTTP request       | Manual             | SDK handles it                       |
| Authentication     | Manual headers     | Client configuration                 |
| JSON serialization | Manual             | SDK handles it                       |
| Response parsing   | Manual             | Structured objects                   |
| Error handling     | Manual             | SDK exceptions                       |
| Retries            | Implement yourself | Built-in retry support               |
| Flexibility        | High               | Convenient provider-specific methods |

**Senior engineer insight:**

Learn manual API calling first. It helps you understand HTTP, authentication, endpoints, payloads and responses.

Then use SDKs for real-world applications because they reduce repetitive code.

### **5.4 The Newer OpenAI Responses API**

One important update to your notes:

OpenAI recommends the Responses API for new projects. Chat Completions remains supported, but Responses provides newer capabilities for agentic workflows and multimodal applications.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://developers.openai.com\&sz=32)

OpenAI API+1



Example:

```
from openai import OpenAIclient = OpenAI()response = client.responses.create(    model="YOUR_SUPPORTED_OPENAI_MODEL",    instructions="You are a helpful AI assistant.",    input="What is the capital of France?")print(response.output_text)
```

Compare the response extraction:

| API              | Extracting generated text             |
| ---------------- | ------------------------------------- |
| Chat Completions | `response.choices[0].message.content` |
| Responses        | `response.output_text`                |

Keep this distinction in your notes.

## **6. Using LangChain with OpenAI**

LangChain provides a higher-level abstraction for communicating with LLMs.

Installation:

```
pip install langchain langchain-openai python-dotenv
```

`.env`:

```
OPENAI_API_KEY=your_api_key
```

Python:

```
from dotenv import load_dotenvfrom langchain_openai import ChatOpenAIload_dotenv()llm = ChatOpenAI(    model="YOUR_SUPPORTED_MODEL",    temperature=0.7)response = llm.invoke(    "Tell me a funny joke about programmers.")print(response.content)
```

### **What happens internally?**

**Your Python Application**

**LangChain ChatOpenAI**

Model abstraction and request preparation

**OpenAI Python SDK**

**OpenAI API**

**LLM Response**

LangChain returns an `AIMessage` object. The generated text is available through `response.content`.

Note that LangChain does not replace the provider SDK or API. It adds another abstraction layer.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://reference.langchain.com\&sz=32)

LangChain Reference+1



## **7. Using Multiple LLMs with the OpenAI Library**

This is one of the most interesting concepts in your course.

Different AI providers expose different APIs, but some providers support an OpenAI-compatible API interface.

This means you can use the OpenAI Python SDK to communicate with another provider by changing the `base_url` and API key.

### **7.1 OpenAI Model**

```
from openai import OpenAIimport osfrom dotenv import load_dotenvload_dotenv()client = OpenAI(    api_key=os.getenv("OPENAI_API_KEY"))response = client.chat.completions.create(    model="YOUR_SUPPORTED_OPENAI_MODEL",    messages=[        {            "role": "user",            "content": "What is the capital of France?"        }    ])print(response.choices[0].message.content)
```

### **7.2 Google Gemini Using the OpenAI Library**

Google provides an OpenAI-compatible endpoint for the Gemini Developer API.

Documentation: [Gemini OpenAI compatibility guide](https://ai.google.dev/gemini-api/docs/openai?utm_source=chatgpt.com).

`.env`:

```
GOOGLE_API_KEY=your_google_api_key
```

Python:

```
from openai import OpenAIimport osfrom dotenv import load_dotenvload_dotenv()gemini = OpenAI(    base_url="https://generativelanguage.googleapis.com/v1beta/openai/",    api_key=os.getenv("GOOGLE_API_KEY"))response = gemini.chat.completions.create(    model="YOUR_SUPPORTED_GEMINI_MODEL",    messages=[        {            "role": "user",            "content": "What is the capital of France?"        }    ])print(response.choices[0].message.content)
```

### **7.3 Understanding&#x20;**`base_url`

This is the most important part:

```
gemini = OpenAI(    base_url="https://generativelanguage.googleapis.com/v1beta/openai/",    api_key=os.getenv("GOOGLE_API_KEY"))
```

Normally, the OpenAI SDK sends requests to OpenAI's API.

When you provide a custom `base_url`, the SDK sends requests to the specified provider endpoint instead.

**Same SDK, different providers**

**OpenAI Python SDK**

**OpenAI**

OpenAI endpoint

**Gemini**

Google endpoint

The client interface is similar, but provider-specific features and supported parameters may differ.

### **7.4 Why is this useful?**

Imagine you are building an AI application and want to compare multiple models.

You can create separate clients:

```
openai_client = OpenAI(    api_key=os.getenv("OPENAI_API_KEY"))gemini_client = OpenAI(    base_url="https://generativelanguage.googleapis.com/v1beta/openai/",    api_key=os.getenv("GOOGLE_API_KEY"))
```

Now you can call both providers using similar Python code.

**Important limitation:** OpenAI compatibility does not mean that every OpenAI API feature works with every provider. Each provider supports its own subset of endpoints, models and parameters.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.cloud.google.com\&sz=32)

Google Cloud Documentation+1



## **8. Running Local Ollama LLM Using the OpenAI Library**

This is an important practical exercise because you will learn how to run an LLM without depending on a paid cloud API.

### **8.1 Understand the Architecture**

**Python Application**

**OpenAI Python SDK**

OpenAI-compatible client

**Ollama Local API**

localhost:11434/v1

**Local LLM**

Llama / Qwen / Gemma / GPT-OSS

**Generated Response**

### **8.2 Install Ollama**

1. Visit [Ollama downloads](https://ollama.com/download?utm_source=chatgpt.com).
2. Download the installer for your operating system.
3. Install Ollama.
4. Open your terminal.
5. Verify the installation.

```
ollama --version
```

### **8.3 Download a Model**

For example:

```
ollama pull llama3.2
```

Run it:

```
ollama run llama3.2
```

You can now chat with your local model.

Other models you can explore:

```
ollama pull qwen2.5:3b
ollama pull gemma3:4b
ollama pull gpt-oss:20b
```

These are example model tags; availability and hardware requirements vary.

### **8.4 Run Ollama Through the OpenAI Library**

Install the Python SDK:

```
pip install openai
```

Python code:

```
from openai import OpenAIclient = OpenAI(    base_url="http://localhost:11434/v1/",    api_key="ollama")response = client.chat.completions.create(    model="llama3.2",    messages=[        {            "role": "user",            "content": "Explain artificial intelligence in simple words."        }    ])print(response.choices[0].message.content)
```

Why is the API key `"ollama"`?

The OpenAI SDK expects an API key value. Ollama's local OpenAI-compatible endpoint does not require actual API authentication, so this is a placeholder value and is ignored by the local server.

Ollama documents this compatibility mechanism officially.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



### **8.5 What happens when you execute this code?**

1. Python creates an OpenAI client.
2. The client uses the local Ollama URL.
3. The SDK sends an HTTP request.
4. Ollama receives the request.
5. Ollama loads or uses the selected model.
6. The model generates the answer.
7. Ollama returns the response.
8. Python prints the generated text.

**Cloud API vs Local Ollama**

| Factor         | Cloud LLM                             | Local Ollama                                 |
| -------------- | ------------------------------------- | -------------------------------------------- |
| Infrastructure | Provider's servers                    | Your computer                                |
| API cost       | Usually usage-based                   | No per-request provider API fee              |
| Hardware       | Provider manages inference            | You manage hardware                          |
| Internet       | Generally required                    | Not required for local inference after setup |
| Privacy        | Depends on provider and configuration | Data can remain on your machine              |
| Model choice   | Provider's supported models           | Downloadable compatible models               |
| Scaling        | Provider infrastructure               | Your infrastructure                          |

## **9. Assignment – Build a Joke Teller with Text-to-Speech (TTS)**

Practical assignment

This assignment will help you combine LLM integration, prompt engineering, API communication, local inference and audio generation.

### **9.1 What are you building?**

Build an application that generates a joke using an LLM and reads that joke aloud.

[Why I Tell So Many Dumb Jokes at Work](https://images.openai.com/static-rsc-4/vKjv3I3j-NY8p6-P7Xw9W2VxSRMx03FSelViMQ9YBkNDPhRWLtOcT2-AhaGUmOpuwnq9nO8_wErp-20ySnvucBuQHs8i4hsClR8YrOs4jg39kw0PDDe9lr1iCJJqjmrrOF5pYyD8wCJhbGZUDSQaWBRdcckpp-sKVVrtk_yUkMs?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/why-i-tell-so-many-dumb-jokes-work-chris-brogan-kzb1c?utm_source=chatgpt.com)

**Application workflow:**

**User Input**

"Tell me a programming joke"

**LLM**

Generate a funny joke

**Generated Joke**

Text response

**Text-to-Speech (TTS)**

Convert text into audio

**Audio Output**

Play the generated joke

### **9.2 Version 1 – Cloud LLM + TTS**

**Technology stack:**

- Python
- OpenAI API (or Gemini API)
- OpenAI SDK
- pyttsx3 for local TTS
- dotenv for environment variables

Install dependencies:

```
pip install openai python-dotenv pyttsx3
```

Create `.env`:

```
OPENAI_API_KEY=your_api_key
```

Create `cloud_joke_teller.py`:

```
import osimport pyttsx3from dotenv import load_dotenvfrom openai import OpenAIload_dotenv()# Initialize LLMclient = OpenAI(    api_key=os.getenv("OPENAI_API_KEY"))# Initialize TTSengine = pyttsx3.init()def generate_joke(topic):    response = client.chat.completions.create(        model="YOUR_SUPPORTED_MODEL",        messages=[            {                "role": "system",                "content": "You are a funny comedian. Generate short, clean and original jokes."            },            {                "role": "user",                "content": f"Tell me a funny joke about {topic}."            }        ]    )    return response.choices[0].message.contentdef speak(text):    engine.say(text)    engine.runAndWait()def main():    topic = input("Enter joke topic: ")    joke = generate_joke(topic)    print("\nGenerated Joke:")    print(joke)    speak(joke)if __name__ == "__main__":    main()
```

Expected output:

```
Enter joke topic: Programming

Generated Joke:

Why do programmers prefer dark mode?

Because light attracts bugs!

[Audio playing...]
```

### **9.3 Version 2 – Local LLM + TTS**

Now replace the cloud LLM with Ollama.

**Technology stack:**

- Python
- Ollama
- Llama or Qwen
- OpenAI Python SDK
- pyttsx3

Install dependencies:

```
pip install openai pyttsx3
```

Download your model:

```
ollama pull llama3.2
```

Create `local_joke_teller.py`:

```
import pyttsx3from openai import OpenAI# Connect to local Ollamaclient = OpenAI(    base_url="http://localhost:11434/v1/",    api_key="ollama")# Initialize TTSengine = pyttsx3.init()def generate_joke(topic):    response = client.chat.completions.create(        model="llama3.2",        messages=[            {                "role": "system",                "content": "You are a funny comedian. Generate short, clean and original jokes."            },            {                "role": "user",                "content": f"Tell me a funny joke about {topic}."            }        ]    )    return response.choices[0].message.contentdef speak(text):    engine.say(text)
```

### **9.4 Compare Both Implementations**

| Factor              | Cloud version      | Local version                 |
| ------------------- | ------------------ | ----------------------------- |
| LLM                 | OpenAI API         | Ollama                        |
| Model hosting       | Cloud              | Local                         |
| Internet            | Required           | Not required after setup      |
| API cost            | Usage-based        | No provider inference API fee |
| Hardware dependency | Low locally        | Higher                        |
| Privacy             | Provider-dependent | Can remain local              |
| TTS                 | Local pyttsx3      | Local pyttsx3                 |

Note: `pyttsx3` uses the speech engines available on your operating system. Its voice quality and language support depend on installed system voices.

For a more advanced version, integrate a cloud neural TTS service. OpenAI's existing Speech API supports speech generation, but its `gpt-4o-mini-tts` model is scheduled for shutdown on January 6, 2027; check the current migration guidance before using it in a new long-lived application.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://developers.openai.com\&sz=32)

OpenAI API+1



### **9.5 Assignment Evaluation Checklist**

**Assignment progress**

0/10 completed

Install Ollama and download a local model.

Generate jokes using an OpenAI or Gemini API.

Generate jokes using Ollama.

Integrate text-to-speech.

Allow users to enter different joke topics.

Handle empty inputs and API errors.

Compare cloud and local response times.

Save generated jokes in a text file.

Build a simple Gradio interface.

Add a dropdown to select different models.

Reset checklist

## **10. Important Concepts to Remember**

These are the concepts I want you to understand deeply before moving to RAG, fine-tuning and agents.

| Concept       | Remember this                                           |
| ------------- | ------------------------------------------------------- |
| LLM           | A trained model that understands and generates language |
| Open-weight   | Model weights are available for download                |
| Closed-source | Model internals/weights are not publicly available      |
| Multimodal    | Works with multiple data modalities                     |
| Transformer   | Architecture behind most modern LLMs                    |
| Hugging Face  | Model and ML ecosystem                                  |
| LangChain     | Framework for LLM applications                          |
| Gradio        | Python-based AI interface framework                     |
| W&B           | Experiment tracking                                     |
| API           | Communication interface between applications            |
| Few-shot      | Prompting with multiple examples                        |
| RAG           | Retrieve external information before generation         |
| Fine-tuning   | Further train a pretrained model                        |
| Agent         | LLM application that can use tools and execute tasks    |
| Ollama        | Local LLM runtime                                       |
| TTS           | Convert text into speech                                |

## **11. Senior AI Engineer – My Recommendations**

There are five areas I want you to focus on while studying this module.

**1. Understand APIs before frameworks.**

Learn HTTP requests, authentication, JSON payloads, status codes and error handling. These fundamentals will help you understand every LLM provider.

**2. Don't become dependent on LangChain.**

First understand how to build an LLM application using the provider's SDK. Then learn LangChain to simplify complex workflows.

**3. Experiment with multiple models.**

Use the same prompt with OpenAI, Gemini and Ollama. Compare quality, latency, token usage and cost.

**4. Understand local inference.**

Running a model locally is an important skill for understanding deployment, quantization, memory requirements and model optimization.

**5. Build before moving forward.**

Complete both Joke Teller implementations. Don't just copy the code; understand each line and experiment with it.

### **Recommended learning sequence**

1. **Understand LLM fundamentals**

   Models, architectures, tokens, multimodal models and model selection.
2. **Learn the ecosystem**

   Hugging Face, LangChain, Gradio and W&B.
3. **Master API integration**

   Manual HTTP requests, OpenAI SDK and provider-compatible APIs.
4. **Learn local inference**

   Ollama, model downloads and hardware requirements.
5. **Complete Joke Teller**

   Cloud LLM, local LLM and TTS.
6. **Move to advanced LLM engineering**

   Embeddings, vector databases, RAG, fine-tuning, QLoRA and AI agents.

## **12. Knowledge Check**

Try answering these without looking at the notes.

**LLM Fundamentals Quiz**

0/10 answered

**1. What is the main difference between RAG and fine-tuning?**

RAG changes model weights

RAG retrieves external information; fine-tuning updates model parameters

Both are exactly the same

Fine-tuning only retrieves PDFs

**2. What does base_url do in the OpenAI SDK?**

Changes the model weights

Changes the API destination

Changes the system prompt

Downloads the model

**3. Which tool helps run LLMs locally?**

Gradio

W&B

Ollama

LangChain

**4. What is few-shot prompting?**

Prompting without examples

Prompting with multiple examples

Training a model from scratch

Running a model locally

**5. What does TTS stand for?**

Text Token System

Transformer Training Setup

Text-to-Speech

Token-to-String

**6. What is Hugging Face Transformers mainly used for?**

Managing email

Loading and using pretrained ML models

Creating databases

Monitoring server uptime

**7. Which architecture is common in GPT-style generative LLMs?**

Encoder-only

Decoder-only Transformer

CNN-only

RNN-only

**8. Why use an OpenAI SDK instead of raw requests?**

It eliminates API costs

It simplifies API communication and response handling

It guarantees better model intelligence

It makes every model open-source

**9. What is an AI agent?**

A static prompt

A model with no external capabilities

An LLM application that can use tools and execute actions

A vector database

**10. What is the main purpose of embeddings in RAG?**

Convert information into numerical vectors for similarity retrieval

Convert text into audio

Compress an entire application

Train a model from scratch

Submit answers

**My expectation:** By the end of this module, you should be able to explain how an LLM application works from the frontend request to model inference and final output, without depending on a framework to hide the underlying process.

For your next lesson, we can study **Tokens, Tokenization, Embeddings, Context Windows and Transformer Attention** in the same detailed, practical note-taking format.