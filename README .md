# Project Title: Knowledge Graph Constructor with Large Language Models

## Overview
This project aims to build a knowledge graph using textual data processed by large language models (LLMs), specifically OpenAI's models. The application uses Neo4j for graph database management, Dash for web interfacing, and several langchain modules for language processing and graph construction.

## Features

- Extracts structured data from text to build knowledge graphs.
- Provides a web interface to upload documents and visualize the constructed knowledge graph.
- Allows querying the knowledge graph using both structured and unstructured queries.

## Installation

1. Install Dependencies
Ensure Python 3.8+ is installed.
Install the required Python packages.
2. Environment Variables
Set the OpenAI API key.
- OPENAI_API_KEY='your_openai_api_key_here'
3. Neo4j Database
Ensure Neo4j is installed and running locally or configure the connection to a remote Neo4j instance.
Update the connection settings in the script if necessary.
- url = "bolt://localhost:7687"
- username = "neo4j"
- password = "your_password_here"

## Usage

Starting the Dash App by running the main.py script.

- Web Interface
- Access the web interface via http://localhost:8050/.
- Use the upload functionality to upload documents and construct the knowledge graph.
- Use the provided tools to refresh the knowledge graph, query it, or explore components of the knowledge graph.

## Code Structure

- Neo4jGraph: Manages interactions with the Neo4j graph database.
- KnowledgeGraph: Base model for constructing knowledge graphs from extracted data.
- Document: Represents text documents that are processed into knowledge graphs.
- extract_and_store_graph: Function to extract data from documents and store it in the graph.
- initialize_rag: Function to initialize and utilize a Retrieval-Augmented Generation (RAG) system for answering complex queries.

## Troubleshooting

Common Issues
Ensure the Neo4j server is properly configured and running before starting the app.
Check the OpenAI API key if LLM-related features fail.
