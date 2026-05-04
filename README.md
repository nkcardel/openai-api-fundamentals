# Exploring the OpenAI Chat Completions API

A hands-on Jupyter notebook exploring the core parameters of the OpenAI Chat Completions API — from basic setup to streaming and real-world NLP tasks.

## 📌 Project Overview

The OpenAI Chat Completions API is the engine behind many modern AI applications, but understanding *how* to control it is what separates a working prototype from a production-ready tool. This project systematically explores each key parameter — `max_tokens`, `temperature`, `seed`, and `stream` — by isolating them one at a time and observing how changing a single value affects the model's output.

The notebook also applies these concepts to a practical NLP task: **zero-shot sentiment classification**, where GPT-4 is used as an off-the-shelf text classifier with no training data or fine-tuning required.

## 🛠️ Libraries Used

- **API:** `openai`
- **Environment:** `python-dotenv`

## 🚀 Key Implementation Steps

**1. Secure API Setup**
- Loaded the OpenAI API key from a `.env` file using `python-dotenv`, keeping credentials out of source code.
- Initialized a reusable `OpenAI()` client object for all subsequent requests.

**2. System vs. User Roles**
- Demonstrated how the `system` role shapes model persona and tone, independently of the user's input.
- Used a custom dry film critic persona to show how dramatically a system prompt changes the output compared to the default assistant behavior.

**3. Controlling Response Length (`max_tokens`)**
- Compared `max_tokens=250` (natural completion, `finish_reason: stop`) vs. `max_tokens=50` (truncated mid-sentence, `finish_reason: length`).
- Highlighted how `finish_reason` in the response object signals whether the model finished naturally or was cut off.

**4. Tuning Creativity (`temperature`)**
- Ran the same prompt at `temperature=0` (focused, near-deterministic) and `temperature=2` (maximum randomness, often incoherent) to show the full spectrum of the parameter.

**5. Reproducibility (`seed`)**
- Demonstrated how setting a fixed `seed` alongside `temperature=0` produces consistent outputs across runs — useful for testing and research.

**6. Streaming Output (`stream=True`)**
- Enabled token-by-token delivery and iterated over the stream to print content as it arrived, replicating the real-time typing effect used in production chat applications.

**7. Zero-Shot Sentiment Classification**
- Applied all of the above to a practical NLP task: classifying the sentiment of a batch of short texts (positive / neutral / negative) using only a system prompt — no labeled training data required.

## 📊 Sample Results

| Text | Sentiment |
|------|-----------|
| "This new movie is extraordinary!" | positive |
| "This new album is all right." | neutral |
| "This new book could not have been written worse!" | negative |

**Key Observations:**
- `temperature=0` is essential for classification tasks — higher values introduce inconsistency in the labels.
- The system prompt alone is sufficient to turn a general-purpose LLM into a reliable text classifier.
- `stream=True` requires iterating over `chunk.choices[0].delta.content` instead of the standard `message.content`.

## 📂 Repository Structure

```
├── OpenAI Chat Completions API.ipynb     # Main notebook with all implementations
└── README.md                             # Project documentation
```

## 👩‍💻 How to Run

1. Clone this repository
2. Install requirements:
   ```bash
   pip install openai python-dotenv
   ```
3. Create a `.env` file in the project root with your OpenAI API key:
   ```
   OPENAI_API_KEY=sk-...
   ```
4. Open the notebook in Jupyter
5. Run all cells from top to bottom

> **Note:** You will need an active OpenAI account with API access. Calls to `gpt-4` are billed per token — running the full notebook costs only a few cents.

---

**Developed by:**  
Nicole Kaye A. Cardel  
<nkcardel@gmail.com>  
*Software Designer & Developer*
