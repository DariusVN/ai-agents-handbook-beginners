# 01 - What Are AI and Large Language Models?

Before understanding what an **AI Agent** is, it helps to understand the engine powering most modern AI tools today: **Large Language Models (LLMs)**—such as Claude, ChatGPT, or Gemini.

## AI vs. Large Language Models (In Plain Language)

- **Artificial Intelligence (AI)** is the broad umbrella for computer systems designed to perform tasks that usually require human intelligence, such as recognizing images, translating languages, or making recommendations.
- **Large Language Models (LLMs)** are a specific type of AI trained on massive amounts of text so they can understand instructions and generate human-like responses.

**Everyday analogy:**  
Think of an LLM like a very well-read research assistant who has read millions of books, articles, and guides. When you ask a question, the assistant predicts the most helpful and coherent continuation based on patterns it learned during training.

## Three Core Concepts You Should Know

### 1. Tokens (How AI Reads Text)
AI models do not read word-by-word the exact way humans do. Instead, they break text into small chunks called **tokens** (roughly three-quarters of an English word, or shorter pieces for other languages).  
- Longer prompts and longer replies use more tokens.

### 2. Context Window (The AI's Working Desk)
The **context window** is the maximum amount of text an AI model can "hold in mind" during a single conversation—including your prompt, uploaded documents, and its own earlier replies.  
- **Analogy:** Imagine a desk. A larger context window is a bigger desk where you can spread out more reference pages at once without things falling off the edge.

### 3. Hallucinations (Why AI Can Sound Confident While Wrong)
Because LLMs generate text by predicting plausible patterns rather than checking a live database of verified facts, they can sometimes invent citations, numbers, or details that sound completely convincing.  
- **Key rule for beginners:** Treat AI as a drafting and thinking partner, never as an automatic source of truth. Always verify important facts, dates, and technical numbers.

## Key Takeaway

An LLM on its own is **reactive**: it waits for your message, generates a reply, and stops. In the next chapter, we will look at how **Prompts**, **Workflows**, and **AI Agents** build on top of LLMs to take multi-step action.
