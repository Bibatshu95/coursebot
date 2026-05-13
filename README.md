# Hybrid NLP Chatbot

## Project Overview

This project is a hybrid chatbot application developed using Python, Natural Language Processing (NLP), and machine learning techniques. The chatbot combines rule-based responses, intent classification using NLTK, and an optional local language model to simulate conversational interaction without relying on external APIs.

The application supports both a graphical user interface (GUI) using Tkinter and a command-line interface (CLI). The chatbot is capable of recognising greetings, help requests, jokes, emotional statements, simple conversational prompts, and memory-based follow-up questions.

The project was developed as part of an academic AI/NLP coursework project to explore conversational AI systems and offline chatbot architectures.

---

# Features

* Natural Language Processing using NLTK
* Intent classification with Naive Bayes
* Rule-based response generation
* Optional local transformer language model
* Short-term conversation memory
* Tkinter desktop GUI
* Command-line chatbot mode
* Offline-friendly design
* No external APIs required

---

# Technologies Used

* Python 3
* NLTK
* Tkinter
* Hugging Face Transformers
* PyTorch

---

# Project Structure

| File              | Description                            |
| ----------------- | -------------------------------------- |
| run_chatbot.py    | Starts the chatbot application         |
| hybrid_chatbot.py | Main chatbot logic and intent handling |
| local_llm.py      | Local transformer model integration    |
| chatbot_base.py   | Base chatbot framework                 |
| requirements.txt  | Project dependencies                   |

---

# Installation

## 1. Clone the Repository

```bash
git clone https://github.com/yourusername/chatbot_presentation.git
cd chatbot_presentation
```

## 2. Create Virtual Environment

### Windows (PowerShell)

```powershell
python -m venv venv
venv\Scripts\activate
```

### macOS/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

---

# Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Running the Application

## GUI Version

```bash
python run_chatbot.py
```

## Command-Line Version

```bash
python run_chatbot.py --cli
```

---

# Optional: Run Without Local Language Model

This disables the transformer model and uses only the NLTK intent classifier and rule-based responses.

### PowerShell

```powershell
$env:CHATBOT_NO_LLM="1"; python run_chatbot.py
```

---

# Example Questions

* hello
* what can you do
* tell me a joke
* how are you
* what did i just say
* i feel stressed
* goodbye

---

# Learning Objectives

The project demonstrates:

* NLP tokenization
* Intent classification
* Rule-based AI systems
* Hybrid AI architecture
* Local language model integration
* Dialogue memory handling
* Desktop application development

---

# Limitations

* Limited training dataset
* Small transformer model may generate inconsistent responses
* No live internet/API access
* Short-term memory only

---

# Future Improvements

* Improved GUI styling
* More intents and training examples
* Voice recognition support
* Persistent conversation memory
* More advanced local language models

---

# Author

bibatshu Acharya

---

# License

This project was developed for educational purposes.




   
