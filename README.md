# RAG-Based-AI-Teaching-Assisstant
An intelligent RAG (Retrieval-Augmented Generation) based AI Teaching Assistant that converts educational videos into searchable knowledge and answers user questions using LLM-powered contextual retrieval.
This project automates the pipeline from video → audio → text → embeddings → semantic search → LLM response, enabling learners to query lecture content in natural language and receive accurate, context-aware explanations.

#Tech Stack
Python, Pandas, Numpy, OpenAI Whisper, FFmpeg, Ollama– bge-m3, Joblib, Cosine Similarity, Scikit-learn, LLM

# How to use this RAG AI Teaching assistant on your own data
## Step 1 - Collect your videos
Move all your video files to the videos folder

## Step 2 - Convert to mp3
Convert all the video files to mp3 by running "video_to_mp3".

## Step 3 - Convert mp3 to json 
Convert all the mp3 files to json by running "mp3_to_json"

## Step 4 - Convert the json files to Vectors
Use the file "preprocess_json" to convert the json files to a dataframe with Embeddings and save it as a "joblib" pickle

## Step 5 - Prompt generation and feeding to LLM

Read the "joblib file" and load it into the memory. Then create a relevant prompt as per the user query and use the file "process_incoming" feed it to the LLM
and take "response.txt"

This project demonstrates practical implementation of RAG architecture, semantic search, and LLM integration for real-world educational applications.
