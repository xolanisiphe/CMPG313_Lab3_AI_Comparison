# CMPG313_Lab3_AI_Comparison
A comparison between rule-based AI (ELIZA) and modern generative AI (LLM) for CMPG 313 at North-West University.
# CMPG 313 - Artificial Intelligence Lab 3
## AI: The Past and the Present

### Project Overview
This project explores the evolution of AI by comparing a classic rule-based chatbot (ELIZA) with a modern Large Language Model (Qwen2.5-1.5B-Instruct). The goal is to observe the differences in pattern matching versus contextual understanding.

### Requirements
* Python 3.x
* NLTK (`pip install nltk`)
* Transformers (`pip install transformers torch accelerate`)

### Files Included
1. **eliza.py**: A rule-based chatbot using NLTK with 5+ custom modified rules.
2. **LLM.py**: A modern AI implementation using a Hugging Face instruction-tuned model.
3. **chat_comparison.py**: A Tkinter GUI that allows side-by-side comparison of both systems.

### Experimental Prompts Used
The following prompts were used to test both systems:
* hello
* my name is Xolani
* I feel stressed
* I am tired
* Because I have exams

### Observations
* **ELIZA**: Relies on specific keywords and pre-defined patterns to generate responses.
* **LLM**: Demonstrates an understanding of context and provides more human-like, varied responses.

### Student Details
* **Module**: CMPG 313 (Artificial Intelligence)
* **Institution**: North-West University (Mahikeng Campus)
