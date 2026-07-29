# Foundational AI Notes
AI = Artificial Intelligence

## Table of Contents

## 2020s' Generative AI Trends & Predictions

- **Low-level** work is being replaced by AI.
- Some **Mid-level** work is being replaced by AI.
- **High-level** work is being enhanced by AI.
- AI is a knowledge multiplier.
- Big Data & Data Analysis accessible to all Businesses.
- 1 employee can now do the work of 5 employees.
- AI is changing the economics of running a business.
- AI will change every business process.
- AI will change the way businesses access information and use it.
- AI will become invisible and embedded.
- New hires are expected to be AI-savvy.
- **Competetive advantage will shift from the most staff to those who can leverage AI the best.**
- Productivity GAP between AI adopters & non-adopters will grow.
- AI will improve exponentially.
- The next big thing will be custom models using your own business data.

## Essential AI Concepts Overview

1. Large Language Models (LLMs)
2. Generative AI
3. General AI
4. Narrow AI
5. Task-Specific AI Tools
   1. Text Generation
   2. Image Generation & Design Tools
   3. Audio/Speech Generation Tools
   4. Video Generation
6. AI Functions in Existing Apps
7. Retrieval Augmented Generation (RAG)
8. AI Agents
9. Prompt Engineering
10. Fine Tuning
11. Automation & AI Workflows

## LLMs
[Intro to LLM](https://github.com/l-newbould/intro-to-llms-365) 
1. What are LLMs?
2. What can they do?
3. How does it work?

### What are LLMs?
Treat it as a machine that has great general knowledge. It can talk to you about what it knows and you can ask questions or give it LANGUAGE BASED tasks to do.

#### What are Language Based Tasks?
| **Task** | **Language-based?** |
|----------|----------|
| Summarize a meeting transcript | ✅ Yes |
| Translate English to Japanese | ✅ Yes |
| Write Python code from a description | ✅ Yes |
| Identify emotions in a review | ✅ Yes |
| Calculate complex mathematical problems | ❌ Primary a Mathematical Task |
| Detect objects in an image | ❌ Primary a Vision task |

### Main features of LLMs
1. LLMs are larger compared to other models: 
   - LLMs have more parameters (billions) than other models (millions).
   - LLMs are trained on more data than other models.
   - LLMs are trained for longer than other models.

2. General Purpose: LLMs are general-purpose models that can be used for a wide range of tasks.
   
3. Ability to be pre-trained and fine-tuned: LLMs can be pre-trained on a large amount of text and then fine-tuned for specific tasks.

### How large is an LLM?
Size of LLMs : Measured by number of parameters.
- Parameters are tiny bits of information that help the model understand and generate language.
- The more parameters a model has, the better it can understand and generate language.
- Usually LLMs contains Millions to Billions to Trillions of parameters.

LLMs are trained on MASSIVE amounts of `TEXT` data, this includes:
1. Books
2. Websites
3. Wikipedia
4. Conversations
5. Scientific papers

LLMs use these data to learn patterns, grammar and vocabulary of human language.

### General Purpose LLMs
General Purpose means:
1. The Model has been trained on a wide variety of text data from the Internet.
2. Designed to understand and generate human language in a broad and versatile manner.
3. Multi-talented language tool that can assist with many different jobs.

> Gives a general understanding of knowledge. (Can be fine-tuned for specific tasks later.)

### Pre-training and Fine-tuning
#### Pre-training phase:
- The model is exposed to a large amount of text data from the internet.
- The model will learn the basic patterns, grammar etc. Just General Knowledge basically.

#### Fine-tuning phase:
- The model is trained on a smaller, more specialised dataset related to a specific task.
- ❗Sometimes LLMs have been pre-trained so much that they can often do well on any tasks with specific data.
- Some Fine-tuning methods include:
   > **Few-shot** : Where we use minimal data to train a model. (Giving a few examples or data.)

   > **Zero-shot** : Where the model can recognize things that it has not been explicity trained on. (No examples or data given.)

### What can LLMs be used for?
1 LLM model can be used for a variety of tasks, including:

| Task                        | What it can do |
|-----------------------------|-----------------------|
| **Content Creation**        | Write articles, blog posts, and stories. |
| **Translation**             | Translate text from one language to another, often in real time. |
| **Answering Questions**     | Answer questions on many topics, from history to math. |
| **Chatbots**                | Power chatbots and virtual assistants that handle common queries and basic tasks. |
| **Sentiment Analysis**      | Analyze text to detect whether it is positive, negative, or neutral. |
| **Summarization**           | Turn long articles or documents into concise summaries. |
| **Content Recommendations** | Suggest movies, books, articles, or products based on user preferences and past interactions. |
| **Generating Code**         | Generate code snippets, help with debugging, and explain complex programming concepts. |
| **Medical Diagnosis**       | Assist doctors by analyzing medical records, suggesting possible diagnoses, and keeping up with medical research. |
| **Legal Document Review**   | Review documents, contracts, and case histories to identify relevant information and provide quick summaries. |
| **Personalized Marketing**  | Create personalized marketing campaigns and recommend products or services. |