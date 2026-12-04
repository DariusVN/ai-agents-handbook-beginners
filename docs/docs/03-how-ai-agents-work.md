# 03 - How AI Agents Work Under the Hood

You do not need to write code to understand how an AI Agent operates. Almost every modern AI Agent follows a simple, repeatable loop built from five core components.

## The 5 Building Blocks of an AI Agent

### 1. The Brain (LLM)
The Large Language Model (such as Claude) acts as the reasoning engine. It reads your goal, interprets instructions, and decides what action makes the most sense next.

### 2. Planning & Reasoning
Instead of answering immediately, an agent breaks a complex goal into smaller steps:
- *"First, I need to check what files exist."*
- *"Next, I should compare two sources."*
- *"Then, I can draft the final summary."*

### 3. Tools (Hands and Eyes)
On its own, an LLM can only generate text. **Tools** give an agent the ability to interact with the real world—for example:
- Searching the web for current information
- Reading or writing documents
- Checking a calendar or sending an email draft

### 4. Memory & Context
An agent keeps track of what it has already tried during a task (short-term context) and can sometimes reference saved notes or preferences (long-term memory) so it does not repeat the same work.

### 5. Observation & Iteration (The Loop)
Unlike a one-shot prompt, an agent works in a loop:
> **Think → Choose a Tool → Observe the Result → Adjust & Repeat**

If a search returns no useful information, a well-designed agent notices the gap and tries a better query instead of guessing.

## Why "Human-in-the-Loop" Matters

Because agents can take real actions (like editing files, sending messages, or making changes in apps), **human oversight** is essential—especially for beginners:
- **Ask before irreversible actions:** An agent should ask for your confirmation before sending an email, deleting a file, or publishing something publicly.
- **Verify final outputs:** Even a smart agent can misread a source or miss a nuance. Reviewing the result keeps you in control.

## Key Takeaway

An AI Agent is not magic—it is an **LLM + Planning + Tools + Feedback Loop**, guided by clear goals and human review.
