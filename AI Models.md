Your understanding of frontend and backend applications is largely correct. You already have a good foundation. The missing piece is understanding that an AI model is not necessarily an application in itself. It is more like a trained mathematical engine that an application can use.

Let's build on your existing understanding of frontend, backend, cloud, APIs, and databases.

I'll explain this from a software engineer's perspective, using mental models and architecture diagrams.

# 1. First, let's correct your understanding of frontend and backend

Before introducing AI, let's make sure the foundation is accurate.

## 1.1 Frontend application

Your understanding is correct.

A typical frontend application works like this:

Week 9 - More JS in the Browser · GitBook

[codeyourfuture.github.io](<https://codeyourfuture.github.io/syllabus-london/js-core-2/week-3/lesson.html?utm_source=chatgpt.com>)

1. You develop the application using React, Angular, Vue, or plain JavaScript.
2. A build tool (Vite, Webpack, Angular CLI, etc.) compiles and bundles your application.
3. The output typically contains:
   - `index.html`
   - JavaScript bundles or chunks.
   - CSS files.
   - Images, fonts, and other assets.
4. These files are deployed to a hosting service such as AWS S3 + CloudFront, Azure Static Web Apps, or another CDN.
5. When a user opens the URL, the browser downloads the HTML and its referenced assets.
6. The browser executes JavaScript, constructs the DOM, applies CSS, and renders the UI.
7. JavaScript makes HTTP requests to backend APIs to retrieve or update data.

One small correction:

The browser doesn't necessarily download all JavaScript files sequentially. It can download multiple resources concurrently, and modern applications often load some JavaScript chunks only when needed (lazy loading).

Mental model:

Think of the frontend as a restaurant's dining area.

- It displays the menu.
- It accepts customer orders.
- It communicates with the kitchen.
- It displays the prepared food.

It doesn't need to know how the kitchen prepares the food.

## 1.2 Backend application

Your understanding is also correct, with a few additional details.

Building Scalable Cloud Architecture: A Visual Guide

[draft1.ai](<https://www.draft1.ai/blog/building-scalable-cloud-architecture-a-visual-approachbuilding-scalable-cloud-architecture-a-visual-approach?utm_source=chatgpt.com>)

A typical backend application works like this:

1. You write application code using Java Spring Boot, C# ASP.NET Core, Node.js, Python, etc.
2. You compile or publish the application.
3. You package it into a Docker image (although Docker is optional).
4. You deploy it to infrastructure such as:
   - AWS ECS / EKS / EC2.
   - Azure App Service / AKS.
   - Kubernetes.
   - Serverless platforms.
5. The application runs on cloud infrastructure.
6. Clients send HTTP requests to its API endpoints.
7. The backend:
   - Authenticates and authorizes the request.
   - Validates input.
   - Executes business logic.
   - Reads or writes data in a database.
   - Returns an HTTP response.

One important correction:

A backend doesn't always run in Docker. Docker is a packaging and deployment technology, not a requirement for backend applications.

Also, the backend doesn't necessarily run continuously. For example, serverless functions can start when requests arrive.

Mental model:

Think of the backend as the restaurant kitchen.

The frontend takes the order, the backend processes it, retrieves ingredients, applies the recipe, and returns the result.

Now let's introduce AI.

# 2. What exactly is an AI model?

This is the most important concept to understand.

An AI model is essentially a mathematical function that has learned patterns from data.

Consider a normal backend application.

Suppose you want to calculate whether a customer is eligible for a loan.

You might write:

java

```java
public boolean isEligible(Customer customer) {
    return customer.getSalary() > 50000
        && customer.getCreditScore() > 700;
}
```

Here, you explicitly tell the computer the rules.

The computer follows the rules you wrote.

Now imagine you want to predict whether a customer is likely to default on a loan.

You may not know the exact rules.

You have historical customer data:

| Salary | Credit score | Existing loans | Defaulted? |
| --- | --- | --- | --- |
| 80,000 | 780 | 1 | No |
| 25,000 | 520 | 4 | Yes |
| 65,000 | 720 | 1 | No |
| 30,000 | 580 | 3 | Yes |

Instead of manually writing all the rules, you give thousands or millions of examples to a machine learning algorithm.

The algorithm learns patterns from these examples.

It produces a trained model.

That model can now receive a new customer's information and predict the likelihood of default.

For example:

json

```json
{
  "salary": 45000,
  "creditScore": 650,
  "existingLoans": 2
}
```

The model might return:

json

```json
{
  "defaultProbability": 0.72
}
```

This means the model estimates a 72% probability of default, according to its learned patterns. It isn't a guarantee.

The fundamental difference:

- Traditional programming: Humans write the rules; computers execute them.
- Machine learning: Humans provide data and a learning algorithm; the algorithm learns patterns and produces a model.
- AI inference: The trained model uses those learned patterns to generate predictions or outputs for new inputs.

Future Electronics — Machine Learning | Futureelectronics NorthAmerica Site

[futureelectronics.com](<https://www.futureelectronics.com/resources/ftm/intelligent-lighting/future-electronics-machine-learning?utm_source=chatgpt.com>)

This is the first big mental shift:

A traditional application is primarily built by writing instructions. An ML model is built by learning patterns from examples.

# 3. Where does an AI model actually run?

This is where your frontend/backend knowledge becomes very useful.

An AI model can run in several places. It doesn't have to run in a separate AI application or on a separate cloud platform.

There are three common deployment approaches.

## Approach 1: AI model runs inside the backend application

Imagine you have a Spring Boot application and want to predict whether a customer will default on a loan.

You can integrate a trained ML model directly into your backend.

My full stack App using FastAPI as my backend and Streamlit as my frontend, Containerization with Docker. | by Victor Anim | Medium

[medium.com](<https://medium.com/%40victor.nyarko/my-full-stack-app-using-fastapi-as-my-backend-and-streamlit-as-my-frontend-containerization-with-14ea216914ec?utm_source=chatgpt.com>)

Architecture:

text

```text
             Browser
                |
                | HTTP Request
                v
       Spring Boot Backend
                |
                | Input data
                v
          ML Model
                |
                | Prediction
                v
       Spring Boot Backend
                |
                | HTTP Response
                v
             Browser
```

In this architecture:

- Your backend handles HTTP requests.
- Your backend performs authentication and business logic.
- Your backend passes relevant data to the ML model.
- The model makes a prediction.
- Your backend returns the prediction to the frontend.

The model can be loaded into the backend process using an appropriate ML runtime or library.

For example:

- Java: DJL, ONNX Runtime, Tribuo.
- C#: ML.NET, ONNX Runtime.

You can package the entire application, including the model file, into a Docker image.

So the model runs on the same infrastructure as your backend.

When is this useful?

- Fraud detection.
- Loan risk prediction.
- Product recommendations.
- Customer churn prediction.
- Simple classification and regression problems.

## Approach 2: AI model runs as a separate application/service

This is a very important architecture, especially in enterprise applications.

Suppose your company has:

- A Java Spring Boot backend.
- A React frontend.
- A Python-based ML model.

Instead of integrating the ML model directly into Spring Boot, you deploy it as an independent service.

Predicting Movie Success Using Machine Learning | by Shreyas Naphad | Activated Thinker | Jan, 2026 | Medium

[medium.com](<https://medium.com/activated-thinker/predicting-movie-success-using-machine-learning-b804bb5e7908?utm_source=chatgpt.com>)

Architecture:

text

```text
             React Frontend
                   |
                   | HTTP
                   v
           Spring Boot Backend
                   |
                   | HTTP / gRPC
                   v
             Python AI Service
                   |
                   v
               ML Model
                   |
                   v
             Prediction
                   |
                   v
           Spring Boot Backend
                   |
                   v
             React Frontend
```

Let's understand what happens.

1. The user submits information through React.
2. React calls the Spring Boot API.
3. Spring Boot performs authentication and business validation.
4. Spring Boot calls the Python AI service.
5. The Python service sends input data to the trained model.
6. The model performs inference (prediction).
7. The Python service returns the result.
8. Spring Boot processes the result and returns a response to React.

Here is something important:

The Python AI service is itself a backend application.

It can have REST APIs, authentication, logging, monitoring, Docker containers, and cloud deployment just like your Spring Boot application.

The difference is its primary responsibility: serving predictions from AI models.

For example, a Python service might expose:

http

```http
POST /predict
```

Request:

json

```json
{
  "age": 35,
  "salary": 75000,
  "creditScore": 720
}
```

Response:

json

```json
{
  "defaultProbability": 0.15
}
```

You can deploy this service separately using:

- AWS ECS / EKS.
- Azure Kubernetes Service.
- AWS SageMaker endpoints.
- Azure Machine Learning managed online endpoints.
- Other model-serving platforms.

This architecture is particularly useful when multiple backend applications need to consume the same AI model.

## Approach 3: AI model runs on a third-party AI provider's infrastructure

This is probably the most common approach when using modern Generative AI models such as ChatGPT.

Suppose you are building an application with an AI chatbot.

You don't necessarily need to download, train, deploy, or host an AI model yourself.

You can consume a model through an API.

For example, your application can call an AI provider's API.

How to Embed ChatGPT in Your Website: 5 Methods Compared \[2026 Guide\] - DEV Community

[dev.to](<https://dev.to/alakkadshaw/how-to-embed-chatgpt-in-your-website-5-methods-compared-2026-guide-5hk8?utm_source=chatgpt.com>)

Architecture:

text

```text
             React Frontend
                   |
                   | HTTP
                   v
           Spring Boot Backend
                   |
                   | HTTPS API request
                   v
          External AI Provider
                   |
                   v
              AI Model
                   |
                   v
          Generated Response
                   |
                   v
           Spring Boot Backend
                   |
                   v
             React Frontend
```

For example:

A user asks:

"Explain the difference between Java and C#."

Your Spring Boot application sends the question to an AI provider.

The provider's infrastructure runs the model and generates a response.

Your backend receives the generated response and sends it to the frontend.

Here is the important distinction:

Your application does not own or host the AI model. It consumes the model as a service.

This is similar to consuming a payment gateway API or an email service API.

You don't host the payment gateway's infrastructure. You call its API.

Likewise, you don't need to host an AI model to use its intelligence.

# 4. What is the difference between AI training and AI inference?

This is probably the most important distinction in understanding the AI ecosystem.

There are two separate activities:

1. Training a model.
2. Using a trained model (inference).

Let's understand both.

## 4.1 Training a model

Imagine you want to create an AI model that predicts house prices.

You collect historical data:

| Area (sq ft) | Bedrooms | Location score | House price |
| --- | --- | --- | --- |
| 1,000 | 2 | 8 | 50 lakhs |
| 1,500 | 3 | 9 | 85 lakhs |
| 2,000 | 4 | 7 | 90 lakhs |
| 900 | 2 | 5 | 30 lakhs |

You give this data to a machine learning algorithm.

The algorithm starts learning relationships between the input features and the house price.

For example, it discovers that:

- Larger houses generally cost more.
- More bedrooms can increase the price.
- Location has a significant impact.

But how does it actually learn?

It uses mathematical calculations to adjust internal values called parameters.

Let's simplify the process.

Training a Model Explained | Label Studio

[labelstud.io](<https://labelstud.io/learningcenter/training-a-model-how-ai-systems-learn/?utm_source=chatgpt.com>)

The training process looks like this:

1. Give input data to the model.
2. The model makes a prediction.
3. Compare the prediction with the actual answer.
4. Calculate the error (called loss).
5. Adjust the model's parameters to reduce the error.
6. Repeat this process many times.

For example:

- Actual house price: 50 lakhs.
- Model prediction: 40 lakhs.
- Error: 10 lakhs.

The training algorithm adjusts the model's parameters to improve future predictions.

After repeating this process across lots of examples, the model hopefully becomes good at predicting house prices.

The resulting trained model is saved.

It might be saved as a file such as:

- `.pkl`
- `.joblib`
- `.onnx`
- `.pt`
- `.safetensors`

The format depends on the model and framework.

Mental model:

Training is like teaching a student using thousands of solved examples.

The student learns the patterns instead of memorizing a single answer.

## 4.2 Inference (using the trained model)

Once the model has been trained, you don't need to train it every time a user makes a request.

You load the trained model and use it to make predictions.

For example:

text

```text
Input:
Area = 1200 sq ft
Bedrooms = 2
Location score = 8

       |
       v

   Trained ML Model

       |
       v

Output:
Predicted house price = 58 lakhs
```

This process is called inference.

In your software architecture:

- Training is generally a separate process.
- Inference happens when your application needs an AI prediction.

This distinction is critical.

| Training | Inference |
| --- | --- |
| Teaches the model | Uses the trained model |
| Requires training data | Requires new input data |
| Adjusts model parameters | Uses existing parameters |
| Often computationally expensive | Usually cheaper and faster |
| May take hours, days, or longer | May take milliseconds to seconds |
| Usually performed occasionally | Happens whenever users request predictions |

One important clarification: Some systems continuously update or fine-tune models, but normal production inference doesn't automatically retrain the model.

# 5. How are modern AI models like ChatGPT trained?

Now let's move from traditional machine learning to Generative AI and Large Language Models (LLMs).

Examples include:

- GPT.
- Claude.
- Gemini.
- Llama.

These models are much more complex than the house-price prediction model.

However, the underlying idea is still learning patterns from data.

## 5.1 What does an LLM actually learn?

Imagine you give a model these sentences:

- Java is a programming language.
- Spring Boot is a Java framework.
- React is a JavaScript library.
- Python is a programming language.

The model learns relationships between words, concepts, and their contexts.

For example, it learns that:

- Java is related to programming.
- Spring Boot is related to Java.
- React is related to JavaScript.

It doesn't simply store these sentences as a database of answers.

It learns numerical representations and patterns through a neural network.

An LLM typically has billions of parameters (learnable numerical values).

These parameters collectively determine how the model processes input and generates output.

## 5.2 How is an LLM trained?

How Large Language Models Work: AI Training Explained

[intelligenttools.co](<https://intelligenttools.co/blog/demystifying-large-language-models?utm_source=chatgpt.com>)

Let's simplify the process.

Step 1: Collect training data

Large datasets containing text from various sources are prepared.

Examples include:

- Books.
- Websites.
- Articles.
- Code.
- Other licensed or appropriately sourced text.

Step 2: Convert text into tokens

The text is converted into smaller units called tokens.

For example:

text

```text
"Java is powerful"
```

Might be represented by tokens resembling:

text

```text
["Java", " is", " powerful"]
```

The exact tokenization depends on the tokenizer.

Step 3: Feed tokens into a neural network

The model processes these tokens using an architecture called a Transformer.

The Transformer uses a mechanism called attention to learn relationships between tokens and their context.

Step 4: Predict the next token

Suppose the training input is:

text

```text
Java is a
```

The model tries to predict the next token.

It might predict:

text

```text
programming
```

The actual next token is compared with the predicted token.

The difference is used to calculate a loss.

Step 5: Adjust parameters

The training algorithm adjusts the model's parameters to reduce prediction errors.

This process is repeated over enormous amounts of data.

Eventually, the model becomes very good at predicting and generating sequences of tokens.

This is the fundamental idea behind the pretraining of many modern LLMs.

## 5.3 How does ChatGPT become conversational?

Predicting the next token alone doesn't automatically produce a helpful assistant.

Additional training and alignment stages are used.

A simplified view:

1. Pretraining: Learn general language patterns from large datasets.
2. Supervised fine-tuning: Train using examples of desired instructions and responses.
3. Preference/alignment training: Improve responses based on human or other feedback about which responses are more useful, safe, and appropriate.

The exact techniques vary between models.

After these stages, the model can respond to instructions, answer questions, summarize content, generate code, and perform many other language tasks.

# 6. Where does the training happen? Does it happen in the cloud?

Yes. Training usually happens on specialized computing infrastructure.

Training large AI models is computationally expensive.

A normal application backend might run on a CPU-based virtual machine.

But training a large neural network typically requires GPUs or other specialized accelerators.

AI Cluster Solutions for Scalable Compute | Hypertec

How BRIA AI used distributed training in Amazon SageMaker to train latent diffusion foundation models for commercial use | AWS Machine Learning Blog

LLM Fine-Tuning: LoRA, QLoRA & Cloud Infrastructure

Think about the infrastructure in two separate stages.

## Stage A: Model training infrastructure

A company building an AI model might use:

- Thousands of GPUs.
- Large storage systems containing training data.
- Distributed computing infrastructure.
- Machine learning frameworks.
- High-speed networking between machines.

For example, training a large language model can involve many GPUs working together.

The training infrastructure is generally separate from the infrastructure used to serve the finished model.

## Stage B: Model inference infrastructure

After training is complete, the trained model is deployed somewhere so applications can use it.

It might run on:

- GPU-powered cloud servers.
- CPU-powered servers for smaller models.
- Dedicated AI inference hardware.
- Edge devices.
- A third-party AI provider's infrastructure.

For example:

text

```text
          TRAINING ENVIRONMENT

        Training Dataset
               |
               v
       Python Training Code
               |
               v
       ML Framework (PyTorch)
               |
               v
         GPU Infrastructure
               |
               v
          Trained Model
               |
               v
        Save Model Weights
               |
               |
       ----------------------
               |
               v

          INFERENCE ENVIRONMENT

          Load Model Weights
               |
               v
          AI Model Server
               |
               v
          HTTP API Endpoint
               |
               v
        Backend Applications
```

Notice something important:

The infrastructure that trains the model and the infrastructure that runs the model can be completely different.

You don't need thousands of GPUs just to make predictions with a model that was trained using thousands of GPUs.

# 7. Which programming languages and frameworks are used for AI?

This is where things become interesting from your Java/C# background.

The most popular programming language in AI and machine learning development is Python.

However, AI isn't limited to Python.

Let's look at the ecosystem.

## 7.1 Programming languages

| Language | Typical AI usage |
| --- | --- |
| Python | Training, data processing, inference, AI APIs |
| C++ | High-performance ML computation and inference engines |
| Java | Integrating and running ML models in enterprise applications |
| C# | ML.NET, ONNX inference, enterprise AI integration |
| JavaScript / TypeScript | Browser-based AI, frontend integration, Node.js AI services |
| R | Statistics, data analysis, machine learning |
| Julia | Scientific computing and numerical ML |

## 7.2 Popular AI frameworks and libraries

Intro to PyTorch: Part 1. A brief introduction to the PyTorch… | by Tony Flores | TDS Archive | Medium

PyTorch

A widely used framework for building, training, and running neural networks. Very popular in modern deep learning and LLM research.

TensorFlow Logo PNG, Vector (AI, EPS, CDR, PDF, SVG) - iconLogoVector

TensorFlow

A machine learning framework used for developing and deploying ML models.

Learn Logo PNG Vectors Free Download

Scikit-learn

A Python library for traditional machine learning, such as classification, regression, and clustering.

Hugging Face Logo Png | Hugging Face Logo Vector - freepng

Hugging Face Transformers

A popular library for working with pretrained language models and other Transformer-based models.

Simple Keras Challenge - Nextjournal

Keras

A high-level API that makes building neural networks easier.

Open Neural Network Exchange - ONNX Logo PNG Vector (SVG) Free Download

ONNX Runtime

A cross-platform inference engine that can execute supported trained models across different programming-language environments.

## 7.3 What about frameworks for serving AI models?

Remember the Python AI service we discussed earlier?

You need a way to expose the model through an API.

Python has frameworks for this too.

| Framework | Purpose |
| --- | --- |
| FastAPI | Build REST APIs around AI models |
| Flask | Build lightweight Python APIs |
| Django | Build full-featured Python backend applications |
| vLLM | Efficiently serve large language models |
| NVIDIA Triton Inference Server | Serve ML models at scale |
| BentoML | Package and deploy ML models |

For example, you might use FastAPI to expose your trained model:

python

```python
from fastapi import FastAPI

app = FastAPI()

@app.post("/predict")
def predict(data: dict):

    # Pass input to your trained model
    prediction = model.predict(data)

    return {
        "prediction": prediction
    }
```

This is conceptually similar to creating a REST controller in Spring Boot.

The difference is that the Python service is responsible for model inference.

# 8. How does an actual enterprise application use AI?

Let's put everything together with a practical example.

Imagine you're building an e-commerce application.

Your technology stack:

- Frontend: React.
- Main backend: Java Spring Boot.
- Database: PostgreSQL.
- AI model: LLM.
- AI provider: External AI API.

You want to add an AI chatbot that can answer customer questions about orders.

For example, a customer asks:

"Where is my order?"

The architecture could look like this:

Design and Evaluation of a Retrieval-Augmented Generation LLM Chatbot with Structured Database Access

[mdpi.com](<https://www.mdpi.com/2076-3417/16/7/3147?utm_source=chatgpt.com>)

Let's follow the complete request.

Step 1: User interacts with React

The user enters:

text

```text
Where is my order #12345?
```

React sends a request:

http

```http
POST /api/chat
```

Step 2: Spring Boot receives the request

Your backend receives:

json

```json
{
  "message": "Where is my order #12345?"
}
```

Spring Boot authenticates the user and verifies that the user owns order `12345`.

Step 3: Spring Boot retrieves the order information

Your backend queries PostgreSQL:

sql

```sql
SELECT *
FROM orders
WHERE order_id = 12345;
```

It gets:

json

```json
{
  "orderId": 12345,
  "status": "SHIPPED",
  "expectedDelivery": "2026-11-24"
}
```

Step 4: Spring Boot calls the AI model

Your backend sends the customer's question and the relevant order information to the AI provider.

Conceptually:

text

```text
System instruction:

You are an e-commerce customer support assistant.
Answer using the order information provided.

Customer question:

Where is my order #12345?

Order information:

Status: SHIPPED
Expected delivery: 24 November 2026
```

Step 5: The AI model generates a response

The AI model processes the input and generates something like:

text

```text
Your order #12345 has been shipped!

It is expected to be delivered
on 24 November 2026.
```

Step 6: Spring Boot returns the response

Your backend sends the generated answer to React.

Step 7: React displays the answer

The customer sees the chatbot response.

Notice something important here:

The AI model did not directly connect to your PostgreSQL database.

Your Spring Boot application retrieved the information and provided the relevant context to the AI model.

This is an important enterprise architecture pattern.

## 8.1 What is RAG?

You will frequently hear the term RAG (Retrieval-Augmented Generation) when working with Generative AI.

Let's say you have a company with 10,000 PDF documents containing:

- Product documentation.
- Company policies.
- Customer support guides.
- Technical documentation.

You want an AI chatbot that answers questions using those documents.

You generally don't want to retrain an entire LLM every time a document changes.

Instead, you can use RAG.

What is a Vector Database? Essential Guide for GenAI Developers

[psitrontech.com](<https://psitrontech.com/blog/vector-store-for-generative-ai?utm_source=chatgpt.com>)

The process:

1. Convert documents into text.
2. Split the text into smaller chunks.
3. Convert each chunk into a numerical representation called an embedding.
4. Store those embeddings in a vector database.
5. When a user asks a question, convert the question into an embedding.
6. Search for relevant document chunks using similarity search.
7. Send the question and retrieved chunks to the LLM.
8. The LLM generates an answer using the retrieved information.

Some technologies used here:

- Embeddings: OpenAI embedding models, Sentence Transformers.
- Vector databases: Pinecone, Weaviate, Milvus, PostgreSQL with pgvector.
- Orchestration: LangChain, LlamaIndex.

Mental model:

Think of an LLM as an intelligent employee.

RAG is like giving that employee access to your company's documentation before answering a question.

The model itself doesn't need to memorize every company document.

One important point: RAG does not retrain the model. It provides relevant external information at inference time.

# 9. How is an AI model different from a frontend or backend application?

Let's compare them directly.

| Concept | Frontend | Backend | AI model |
| --- | --- | --- | --- |
| Primary purpose | Display UI | Business logic | Learn patterns and generate predictions |
| Typical languages | JS, TS | Java, C#, Python | Python, C++, etc. |
| Frameworks | React, Angular | Spring Boot, .NET | PyTorch, TensorFlow |
| Output | HTML, CSS, JS assets | Executable application | Model weights and configuration |
| Deployment | CDN, static hosting | Servers, containers | Model-serving infrastructure |
| Execution | Browser | Cloud/server | CPU, GPU, or specialized hardware |
| Communication | HTTP APIs | HTTP, databases, messaging | Called through code or APIs |
| Development | Write UI code | Write business rules | Train or fine-tune using data |

There is one particularly important difference.

A traditional backend application has explicit instructions written by developers.

For example:

java

```java
if (salary > 50000) {
    return "Eligible";
}
```

An ML model has learned parameters that determine its predictions.

text

```text
Input data
    |
    v
Trained model
    |
    v
Prediction
```

An AI model generally doesn't replace your backend.

It becomes another capability that your backend can use.

# 10. Can an AI model run in the frontend/browser?

Yes\!

This is another interesting possibility.

Not all AI models need to run in the cloud.

Some models can run directly inside the browser.

For example:

- Image classification.
- Object detection.
- Speech recognition.
- Text classification.
- Smaller language models.

Technologies include:

- TensorFlow.js.
- ONNX Runtime Web.
- Transformers.js.

Architecture:

text

```text
       Browser
          |
          v
     React App
          |
          v
   JavaScript AI Runtime
          |
          v
      AI Model
          |
          v
   Prediction / Output
```

In this architecture, the browser downloads the model and executes it locally.

Advantages:

- No need to send every input to the backend.
- Lower network latency for supported tasks.
- Some privacy benefits because input can stay on the device.
- Can work offline after assets are downloaded.

Disadvantages:

- Browser/device resources are limited.
- Large models are difficult to download.
- Performance depends on the user's device.
- Model updates and distribution need to be managed.

This is why large LLMs typically run on dedicated server infrastructure rather than inside an ordinary browser.

# 11. The complete picture: How frontend, backend, AI, and database work together

Let's bring everything together.

Imagine a modern enterprise application with these components:

## Complete application architecture

Frontend application

React / Angular · Browser

HTTP / HTTPS

Backend application

Java Spring Boot / C# .NET · Cloud

Authentication · Business logic · API orchestration

Database queries

Database

PostgreSQL / MySQL

API request

AI service

Python / FastAPI

Trained model

Cloud infrastructure

AWS / Azure · Containers · GPUs · Networking

Hosts and connects the services

Conceptual architecture. The AI service and database are separate dependencies of the backend; cloud infrastructure hosts the relevant components.

The important thing to understand is that all these components have different responsibilities.

- Frontend: Handles user interaction.
- Backend: Handles application logic and coordinates services.
- Database: Stores application data.
- AI model: Performs predictions, classification, or generation.
- AI service: Makes the model accessible to other applications.
- Cloud: Provides the infrastructure to run everything.

# 12. What should you learn to understand this ecosystem?

Given your understanding of Java Spring Boot, C#, frontend applications, REST APIs, and cloud deployment, I would approach AI in this order.

## Suggested learning roadmap

1. Understand Machine Learning fundamentals
   Learn:
   - Supervised and unsupervised learning.
   - Classification and regression.
   - Training vs inference.
   - Model parameters and evaluation.
   Goal: Understand how a model learns from data.
2. Learn Python fundamentals
   Learn:
   - Python syntax.
   - NumPy and Pandas.
   - Scikit-learn.
   - Basic data processing.
   Goal: Be able to experiment with simple ML models.
3. Understand Deep Learning and LLMs
   Learn:
   - Neural networks.
   - Transformers.
   - Tokens and embeddings.
   - Pretraining and fine-tuning.
   - Inference.
   Goal: Understand how models like ChatGPT work conceptually.
4. Learn how to integrate AI into applications
   Learn:
   - AI provider APIs.
   - Prompt engineering.
   - Structured outputs.
   - Function/tool calling.
   - Streaming responses.
   Goal: Build an AI feature in your existing Spring Boot application.
5. Learn RAG and enterprise AI architecture
   Learn:
   - Embeddings.
   - Vector databases.
   - Document chunking.
   - Retrieval.
   - RAG pipelines.
   Goal: Build an AI assistant that can answer questions using company data.
6. Learn AI deployment and infrastructure
   Learn:
   - Docker-based model serving.
   - GPU vs CPU inference.
   - Model monitoring.
   - Scaling and performance.
   - Cloud AI services.
   Goal: Understand how production AI systems are deployed and maintained.

# 13. The five things I want you to remember

1. An AI model is not necessarily an application. It is a trained mathematical model that can be embedded in an application or exposed through a separate service.

2. Python is commonly used to build and train AI models. Java and C# applications can consume those models without being rewritten in Python.

3. Training and inference are different. Training teaches a model using data; inference uses the already-trained model to produce results.

4. AI models can run anywhere. In the browser, inside a backend process, in a separate cloud service, or on a third-party provider's infrastructure.

5. AI doesn't replace traditional software architecture. Frontend, backend, databases, APIs, authentication, and cloud infrastructure are still essential. AI adds another capability to that architecture.

My biggest recommendation: Don't think of AI as an entirely different world from software engineering. Think of it as another component in a software architecture, just like a database, payment gateway, or messaging service.

Once you understand that mental model, modern AI application architectures become much easier to understand.
