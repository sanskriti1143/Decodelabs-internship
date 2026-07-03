# Decodelabs-internship
# PROJECT 1
# AI Chatbot with Memory

## Overview

A conversational AI chatbot built using the Groq API and Llama 3.1 that maintains conversation history to enable context-aware responses.

## Features

* AI-powered conversations
* Session-based memory
* Multi-turn chat support
* Conversation history management
* Built in Google Colab

## Technologies

* Python
* Groq API
* Llama 3.1
* Google Colab

## Example

User: My name is Sanskriti

Bot: Nice to meet you, Sanskriti.

User: What is my name?

Bot: Your name is Sanskriti.

## How It Works

The chatbot stores user and assistant messages in a list and sends the complete conversation history with every API request to preserve context.
# PROJECT 2
# 🚀 Automated Copywriting & Tone Transformer

An AI-powered marketing content generator built using **Python** and the **Groq API**. This project generates platform-specific marketing copy based on user inputs such as product name, product description, platform, and writing tone.

## 📌 Project Overview

This project automates the process of writing marketing content using Generative AI. Users provide product details, choose the target platform and writing tone, and the application generates engaging marketing copy.

The project demonstrates the use of **dynamic prompt engineering**, **LLM inference**, and **parameter tuning** using **Temperature** and **Top-P**.

---

## ✨ Features

* Generate AI-powered marketing content
* Dynamic prompt generation using user inputs
* Supports multiple platforms:

  * LinkedIn
  * Instagram
  * Email
* Supports different writing tones:

  * Professional
  * Friendly
  * Funny
  * Persuasive
* Adjustable AI creativity using Temperature and Top-P
* Simple and beginner-friendly implementation

---

## 🛠️ Technologies Used

* Python
* Google Colab
* Groq API
* Llama 3.3 70B Versatile Model

---

## 📂 Project Workflow

1. User enters the product name.
2. User enters the product description.
3. User selects the platform.
4. User selects the writing tone.
5. A dynamic prompt is created.
6. The prompt is sent to the Groq AI model.
7. The AI generates marketing content.
8. The generated content is displayed to the user.

---

## 📸 Example

### Input

**Product Name:** Smart Water Bottle

**Product Description:** Tracks daily water intake and reminds users to stay hydrated.

**Platform:** Instagram

**Tone:** Friendly

### Output

> 💧 Stay hydrated with the Smart Water Bottle!
> Track your daily water intake, receive smart reminders, and build healthier habits. Perfect for your active lifestyle. Grab yours today!

---

## 📁 Project Structure

```text
Automated-Copywriting-Tone-Transformer/
│
├── Copywriting_Project.ipynb
├── README.md
└── requirements.txt
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Automated-Copywriting-Tone-Transformer.git
```

Install the required package:

```bash
pip install groq
```

Add your Groq API key inside the notebook:

```python
client = Groq(api_key="YOUR_API_KEY")
```

Run all cells in Google Colab.

---

## 🎯 Learning Outcomes

This project helped me understand:

* Prompt Engineering
* Dynamic Prompt Templates
* Generative AI APIs
* Large Language Models (LLMs)
* Temperature and Top-P parameter tuning
* AI-based marketing content generation

---

## 🚀 Future Improvements

* Build a Streamlit web application
* Add support for more social media platforms
* Generate hashtags automatically
* Export generated content as PDF or Word
* Maintain conversation history
* Support multiple AI models

---

## 👨‍💻 Author

**Sanskriti**

Generative AI | Machine Learning | Python | C++ | Java

---

## 📄 License

This project is created for learning and educational purposes.

