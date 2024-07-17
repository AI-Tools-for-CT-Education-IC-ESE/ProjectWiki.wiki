# Features
## version 0.1
Models: gpt 4 and text-embedding-ada-002
        llama in local service
* Switch between llm models
* Select course/topics
* User login / Guests
* Stress test
* _FrontEnd: accessing chat history, edit prompt, load resources, log,...._ (We will not focus on FrontEnd at the moment)
* BackEnd: process user input, user management, generate response;
* Connection between FrontEnd and BackEnd
* DB: user metadata and vector store, etc
* Chatbot Agent
* Load documents 
* Q&A
* Summerization
* Dashboard to monitor system performance: i.e. Low latency
* Collecting Data and log for evaluation
* Unit test Framework 
* Stress test

# System Architecture

Flexible and extensible architecture 
1. Support different user interfaces
2. Easy to integrate different tools 


## Context Management

## Personalised Prompt Engineering


Questions to be answered:

_1. Can we use Gpt 4 and text-embedding-3-large in the same project?_

_2. There are some Chat bot platforms (https://medium.com/@Logelite_Pvt_Ltd/exploring-the-top-13-open-source-chatbot-platforms-for-2024-empowering-conversational-ai-057d6e702854), should we use one of them?_

_No, we will not use them at the time being for better flexibility_

_3. which user interface do we want?_
Flexible UI interface/connection between UI and backend service; 

_4. What is the embedding model? and How to use the embedding model to generate the embedding of imported document?_

_5. 

References:
1. https://medium.com/@woyera/9-components-you-need-to-build-a-custom-ai-chat-bot-on-your-own-data-7a3e212ca2d3
2. A good tutorial to create a chatbot (frontend and backend) https://realpython.com/build-llm-rag-chatbot-with-langchain/#demo-an-llm-rag-chatbot-with-langchain-and-neo4j
  