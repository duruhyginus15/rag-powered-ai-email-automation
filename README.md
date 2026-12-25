RAG-Powered AI Email Automation System

Project Overview

An AI-powered email automation system built with n8n, Pinecone, Google Drive and Gmail. The system uses Retrieval-Augmented Generation (RAG) to provide context-aware email responses based on information stored in a knowledge base.

It combines document processing, email classification and AI-powered response generation to streamline email management.

Problem It Solves

Businesses receive many emails requiring classification, information retrieval and responses. Handling these tasks manually can consume valuable time.

This system automates email processing and uses a knowledge base to help generate relevant responses.

Tools and Technologies

- n8n – Workflow automation and orchestration.
- Google Drive – Knowledge-base document storage.
- Pinecone – Vector database for storing and retrieving document information.
- Embeddings – Converts document content into vector representations.
- Gmail – Receives incoming emails and handles email responses.
- AI Agent – Processes enquiries and generates context-aware responses.
- Text Classifier – Categorises incoming email messages.
- JavaScript – Processes and prepares data within the workflow.

Key Features

- Automated document ingestion from Google Drive.
- Document processing and vector storage.
- Knowledge retrieval using Pinecone.
- Automated Gmail message processing.
- AI-powered email classification.
- Context-aware response generation using RAG.
- Automated email response workflow.

Workflow Summary

Knowledge-Base Ingestion

1. Google Drive monitors for new documents.
2. n8n downloads the selected documents.
3. Document content is processed and converted into embeddings.
4. Pinecone stores the vector representations for future retrieval.

Email Automation

1. Gmail receives an incoming email.
2. n8n processes the email content.
3. A text classifier categorises the message.
4. The AI Agent processes the enquiry.
5. Relevant information is retrieved from Pinecone.
6. The system uses the retrieved information to generate a response.
7. Gmail handles the automated response.

Project Objective

To demonstrate how RAG can be integrated with email automation to improve information retrieval, reduce repetitive email handling and support more efficient business communication.

Developer

Emmanuel Chibuike Duru

Junior AI Automation Developer

The system uses two connected automation processes:

### 1. Knowledge-Base Ingestion
- *Google Drive:* Provides the source documents.
- *n8n:* Monitors and processes documents.
- *Embeddings:* Converts document content into vector representations.
- *Pinecone:* Stores the vectors for future retrieval.

### 2. AI Email Automation
- *Gmail:* Receives incoming customer emails.
- *n8n:* Coordinates the email automation process.
- *JavaScript:* Processes incoming email data.
- *Text Classifier:* Categorises incoming messages.
- *AI Agent:* Understands enquiries and generates responses.
- *Pinecone:* Retrieves relevant information from the knowledge base.
- *Gmail:* Handles the automated email response.

### How the Components Work Together

The knowledge-base workflow prepares information for retrieval, while the email workflow uses that information to generate relevant, context-aware responses.
## Workflow Screenshot

![RAG-Powered AI Email Automation Workflow](rag-powered-ai-email-automation.png)
## Project Architecture


