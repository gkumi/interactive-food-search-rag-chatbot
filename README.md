# Interactive Food Search RAG Chatbot

An AI-powered food recommendation application built with **ChromaDB**, **Sentence Transformers**, **IBM watsonx.ai**, **IBM Granite**, and **Gradio**.

The application uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant food records from a vector database and provide natural-language recommendations grounded in the retrieved data.

## Project Overview

The chatbot allows users to describe what kind of food they are looking for using natural language.

Example queries:

```text
I want something spicy and healthy for dinner.

What Italian dishes do you recommend under 400 calories?

Suggest some protein-rich breakfast options.

I'm craving comfort food for a cold evening.
```

The application converts the user's request into a semantic search query, retrieves the most relevant food records from ChromaDB, adds those records to the LLM prompt, and uses **IBM Granite** to generate a contextual recommendation.

## Features

* Natural-language food recommendation chatbot
* Retrieval-Augmented Generation
* Semantic similarity search
* Vector embeddings using Sentence Transformers
* ChromaDB vector database
* IBM Granite LLM integration
* IBM watsonx.ai inference
* Gradio web interface
* Command-line interface
* Top retrieved food matches
* Similarity scores
* Cuisine information
* Calorie information
* AI-powered food preference comparison
* Fallback responses if LLM generation fails

## Technologies

* **Python**
* **ChromaDB**
* **Sentence Transformers**
* **IBM watsonx.ai**
* **IBM Granite**
* **Gradio**
* **NumPy**
* **SciPy**

## Project Architecture

```text
                         ┌─────────────────────┐
                         │      User Query     │
                         │                     │
                         │ "Spicy healthy      │
                         │  dinner under 400   │
                         │  calories"          │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │   Gradio / CLI UI   │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │ Enhanced RAG        │
                         │ Chatbot             │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │ Semantic Retrieval  │
                         │ Query               │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │ Sentence Transformer│
                         │ all-MiniLM-L6-v2    │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │      ChromaDB       │
                         │   Vector Database   │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │ Top Relevant Food   │
                         │ Records Retrieved   │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │ Prompt Augmentation │
                         │                     │
                         │ User Query +        │
                         │ Retrieved Context   │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │    IBM Granite      │
                         │   via watsonx.ai    │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │ AI-Generated Food   │
                         │ Recommendation      │
                         └──────────┬──────────┘
                                    │
                           ┌────────┴────────┐
                           ▼                 ▼
                    ┌─────────────┐   ┌─────────────┐
                    │   Gradio    │   │     CLI     │
                    │ Web Output  │   │   Output    │
                    └─────────────┘   └─────────────┘
```

## RAG Workflow

The application follows a standard Retrieval-Augmented Generation workflow.

### 1. Data Loading

Food records are loaded from:

```text
FoodDataSet.json
```

Each food item contains information such as:

* Food name
* Description
* Ingredients
* Cuisine
* Calories
* Cooking method
* Health benefits
* Taste characteristics

The data is normalized before being added to the vector database.

### 2. Embedding Generation

The application uses:

```text
all-MiniLM-L6-v2
```

through Sentence Transformers.

Each food record is transformed into a numerical vector representation.

These embeddings capture the semantic meaning of the food descriptions instead of relying only on exact keyword matching.

### 3. Vector Storage

The generated embeddings are stored in **ChromaDB**.

ChromaDB stores:

```text
Embedding
+
Food Metadata
+
Food Description
+
Unique Food ID
```

### 4. Semantic Retrieval

When a user enters a question such as:

```text
I want something spicy and healthy for dinner
```

the query is converted into an embedding.

ChromaDB compares the query embedding with the stored food embeddings and returns the most semantically similar records.

### 5. Context Preparation

The retrieved food records are converted into structured context containing information such as:

```text
Food name
Description
Cuisine
Calories
Ingredients
Health benefits
Cooking method
Taste profile
Similarity score
```

### 6. Prompt Augmentation

The retrieved food information is inserted into the prompt sent to IBM Granite.

Conceptually:

```text
User Query
     +
Retrieved Food Context
     +
Instructions
     ↓
Augmented Prompt
```

This is the **Augmented** part of Retrieval-Augmented Generation.

### 7. IBM Granite Generation

The augmented prompt is sent to the IBM Granite model using IBM watsonx.ai.

Granite generates a response that:

* Recommends relevant food items
* Explains why the foods match the request
* Includes useful details such as calories and cuisine
* Uses the retrieved database information as context

### 8. User Interface

The response is displayed through either:

```text
Gradio Web Interface
```

or:

```text
Command-Line Interface
```

## Project Structure

```text
interactive-food-search-rag-chatbot/
│
├── FoodDataSet.json
├── shared_functions.py
├── enhanced_rag_chatbot.py
├── requirements.txt
├── README.md
└── .gitignore
```

### `FoodDataSet.json`

Contains the food records used by the recommendation system.

### `shared_functions.py`

Contains reusable functionality for:

* Loading food data
* Normalizing food records
* Creating ChromaDB collections
* Generating embeddings
* Populating the vector database
* Similarity search
* Metadata filtering

### `enhanced_rag_chatbot.py`

Main application.

Handles:

* IBM Granite configuration
* RAG context creation
* Prompt augmentation
* LLM response generation
* Recommendation comparison
* CLI interface
* Gradio interface

## Installation

Clone the repository:

```bash
git clone https://github.com/gkumi/interactive-food-search-rag-chatbot.git
```

Enter the project directory:

```bash
cd interactive-food-search-rag-chatbot
```

Create a virtual environment:

```bash
python3 -m venv .venv
```

Activate the virtual environment:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Running the Application

### Gradio Web Interface

Gradio is the default interface.

Run:

```bash
python enhanced_rag_chatbot.py
```

or:

```bash
python enhanced_rag_chatbot.py --mode gradio
```

The application will start a Gradio server.

Example:

```text
Running on local URL:

http://127.0.0.1:7860
```

### Remote Development Environments

If the application is running inside a remote environment such as Theia, the local Gradio address may not be directly accessible from your browser.

Create a temporary public Gradio URL using:

```bash
python enhanced_rag_chatbot.py --mode gradio --share
```

Gradio will provide a URL similar to:

```text
https://xxxxxxxx.gradio.live
```

## Running the CLI Version

The command-line interface is also available:

```bash
python enhanced_rag_chatbot.py --mode cli
```

Example:

```text
🤖 ENHANCED RAG FOOD RECOMMENDATION CHATBOT

You: I want something spicy and healthy for dinner

Searching vector database...

Found relevant matches

Generating AI-powered response...

Bot: Based on your preferences, I recommend...
```

## Gradio Interface

The Gradio application currently contains two primary features.

### Food Recommendation Chatbot

Users can enter natural-language food requests and receive AI-generated recommendations.

The response also displays the food records retrieved from ChromaDB, including:

* Food name
* Cuisine
* Calories
* Similarity score

This makes it possible to see the retrieval step that grounded the generated answer.

### Food Preference Comparison

Users can compare two different food requests.

Example:

```text
Preference 1:
Healthy Italian dinner

Preference 2:
Spicy high-protein dinner
```

The application retrieves relevant foods for both requests and uses IBM Granite to compare the recommendations.

## Example RAG Query

User:

```text
I want a light Italian meal under 400 calories.
```

The system performs:

```text
User Query
   ↓
Embedding
   ↓
ChromaDB Search
   ↓
Top Food Matches
   ↓
Context Construction
   ↓
IBM Granite
   ↓
Natural-Language Recommendation
```

A response may contain:

```text
For a lighter Italian meal, I recommend...

1. Food A
2. Food B
3. Food C

These options match your request because...
```

The Gradio interface also displays the retrieved food records and similarity scores used to generate the recommendation.

## Why RAG?

A normal LLM generates responses based primarily on knowledge learned during training.

This project instead provides the LLM with information retrieved directly from the food dataset.

Without RAG:

```text
User
  ↓
LLM
  ↓
Response
```

With RAG:

```text
User
  ↓
Vector Search
  ↓
Relevant Database Records
  ↓
LLM
  ↓
Grounded Response
```

This allows the chatbot to generate answers using information from the application's own dataset.

## Future Improvements

Planned improvements include:

* Conversation-aware RAG
* Use chat history during follow-up questions
* Dietary restriction filters
* Ingredient exclusions
* Vegetarian and vegan filters
* Allergy-aware filtering
* Improved metadata filtering
* Persistent ChromaDB storage
* Improved recommendation ranking
* Streaming LLM responses
* Enhanced Gradio interface
* Application deployment
* Automated testing
* Improved logging and error handling

## Future Conversation-Aware RAG

A planned enhancement is allowing the chatbot to understand follow-up questions.

Example:

```text
User:
Recommend three healthy Italian meals.

Assistant:
Here are three recommendations...

User:
Which of those has the fewest calories?
```

The application will use conversation history so that the LLM understands that **"those"** refers to the previous recommendations.

## Learning Objectives

This project demonstrates practical implementation of:

* Vector databases
* Vector embeddings
* Semantic similarity search
* Sentence Transformers
* ChromaDB
* Prompt engineering
* Prompt augmentation
* Retrieval-Augmented Generation
* Large Language Models
* IBM watsonx.ai
* IBM Granite
* Gradio
* AI application architecture
* Python application development

## Project Goal

The goal of this project is to demonstrate how semantic search, vector databases, and Large Language Models can work together to create an intelligent recommendation application.

The final architecture combines:

```text
Structured Dataset
       +
Vector Embeddings
       +
Semantic Retrieval
       +
Prompt Augmentation
       +
Large Language Model
       +
Interactive Web Interface
```

to create a complete **Retrieval-Augmented Generation food recommendation chatbot**.
