# Basic overview
VerifAI is a Retrieval-Augmented Generation-based system designed to perform referenced QA in the biomedical domain. It consists of three main components. 
* The Information Retrieval component, based on hybrid semantic and lexical search, retrieves relevant documents and provides a context for the generative LLM. 
* Generative component, based on large language model, either self-hosted, or called using available API (e.g. OpenAI).
* Verification system, that uses encoder transformer model to cross-check generated answer with sources based on which answer was given and verify and flag any potential hallucinations 

Schematically system can be explained using the following image:
![image](https://github.com/user-attachments/assets/847ec5e4-59d7-4242-a257-86fcec1f4552)


# Search

# Generative question answering engine

# Verification approaches

# User interface