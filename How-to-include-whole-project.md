# Overview
There are multiple ways to access an entire project. 

# RAG
I chose Retrieval Augmented Generation (RAG) for the following reasons:
1. RAG allows us to access the specific files we want to create tests for, instead of the whole project as context. This enables us to stay within all necessary character limits for queries.
2. The database can be modified easily, which is necessary for creating tests for continually changing code in development.

# RAG works like this:
### Fill database:
* The project is uploaded into an external database with the use of embedding. 
* The data is separated into chunks and then sent to an embedding model. 
* This generates a vector location for each chunk and stores it in a vector database. 
* If the database is not deleted, it is possible to add features like update the data when changes are made to the original files. It is also possible to not compare whether certain files already exist in a database and only add the "new" ones. These features are not jet present in the proof of concept.

### Prompt:
* Each user prompt is also sent to a RAG retriever. 
* This RAG retriever takes the prompt and sends it to the same embedding model, which performs a similarity search and returns the most relevant chunks that are likely to have the information necessary for the user's prompt. It is very important, that the same embedding model is used, otherwise the wrong chunks may be sent back as context.
* The information from these chunks can now be put into the context window of the LLM. 