#### Content
1. [AI Concepts](#ai-concepts)
2. [How AI Works](#how-artificial-intelligence-ai-works)
3. [Types of AI Learning](#types-of-ai-learning)
4. [Deep Learning](#deep-learning)
5. [NLP](#natural-language-processing-nlp)
6. [LLM](#large-language-model-llm)
7. [Complete Diagram](#the-complete-relationship-diagram)

# AI Concepts
In 1950, the computer is about full of room with vacuum tubes and these tubes can only perform +, - and *. 



## 1. Artificial Intelligence (AI)
AI is the broader field of making machines perform tasks that normally require human intelligence.
Examples of human intelligence:

-   Understanding language
-   Recognizing images
-   Making decisions
-   Solving problems
-   Planning
-   Reasoning
```
Input → AI system → Decision
Image → AI → "This is a cat"
```

## 2. Machine Learning (ML)
Machine Learning is a subset of AI where machines learn patterns from data instead of being explicitly programmed for every rule.
Traditional programming:
```
Rules + Data → Program → Output
```
Machine Learning:
```
Data + Expected Output → ML Model → Learned Rules/Patterns
```
### Example
Suppose we want to detect spam emails.
We give the ML model thousands of examples:

```
Email 1 → Spam
Email 2 → Not Spam
Email 3 → Spam
Email 4 → Not Spam
...
```


The model learns patterns and can then classify a new email.

```
New Email
    ↓
ML Model
    ↓
Spam / Not Spam
```
> http://teachablemachine.withgoogle.com/ : to train a model 
## 3.  Deep Learning (DL)
**Deep Learning is a subset of Machine Learning that uses neural networks with many layers to learn complex patterns.**

These networks are called **Deep Neural Networks (DNNs)**.

```
Input
  ↓
Neural Network
  ↓
Multiple Layers
  ↓
Output
```

### Example: Image Recognition

For a normal image, instead of manually telling the system:

> "Look for ears, eyes, nose, whiskers..."

A deep learning model can learn these features from many training images.

```
Thousands of images
        ↓
Deep Learning Model
        ↓
Learns patterns/features
        ↓
New image
        ↓
"Cat"
```

## 4. Generative AI (GenAI)
Generative AI is AI that can generate new content based on patterns learned from existing data.
It can generate:

-   Text
-   Images
-   Audio
-   Video
-   Code
-   Music

### Examples
**Text:**
```
Prompt:
"Explain cloud computing"
        ↓
GenAI Model
        ↓
Generated explanation
```
**Image:**
```
Prompt:
"A futuristic city"
        ↓
GenAI Model
        ↓
Generated image
```

**Code:**

```
Prompt:
"Write Python code to reverse a string"
        ↓
GenAI Model
        ↓
Generated Python code
```

### Examples of GenAI models
-   GPT
-   Gemini
-   Claude
-   Llama
-   DALL-E
-   Stable Diffusion

## Simple Comparison
| Technology | Simple Meaning                        | Example                 |
|------------|----------------------------------------|--------------------------|
| **AI**     | Machines performing intelligent tasks | Chess AI                |
| **ML**     | Machines learn patterns from data     | Spam detection           |
| **DL**     | ML using deep neural networks         | Image recognition        |
| **GenAI**  | AI that generates new content         | ChatGPT generating text  |

```
┌───────────────────────────────────────────────────────────────┐
│                    AI (Artificial Intelligence)               │
│                                                               │
│    ┌─────────────────────────────────────────────────────┐    │
│    │              ML (Machine Learning)                 │    │
│    │                                                     │    │
│    │     ┌─────────────────────────────────────────┐     │    │
│    │     │          DL (Deep Learning)             │     │    │
│    │     │                                         │     │    │
│    │     │      ┌───────────────────────────┐      │     │    │
│    │     │      │     Generative AI         │      │     │    │
│    │     │      │         (GenAI)           │      │     │    │
│    │     │      └───────────────────────────┘      │     │    │
│    │     │                                         │     │    │
│    │     └─────────────────────────────────────────┘     │    │
│    │                                                     │    │
│    └─────────────────────────────────────────────────────┘    │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

>


# How Artificial Intelligence (AI) Works
Artificial Intelligence (AI) is a technology that enables machines and computers to perform tasks that normally require human intelligence, such as learning, reasoning, problem-solving, understanding language, recognizing images, and making decisions.

AI works by collecting data, identifying patterns, learning from those patterns, and using what it has learned to make predictions or generate responses.

1. How Does AI Work?
AI generally works through the following process:- 

        1. Data Collection: AI collects data such as text, images, videos, audio, and numerical information.
        
        2. Data Processing: The collected data is cleaned, organized, and converted into a format that an AI model can understand.

        3. Training: AI algorithms analyze the data and identify patterns and relationships.
        
        4. Learning: The model adjusts its internal parameters to reduce errors and improve its performance.
        
        5. Inference: Once trained, the model receives new input and uses what it has learned to generate predictions or responses.
        
        6. Output: AI produces an answer, prediction, recommendation, classification, or generated content.

2. AI Working Flow Diagram

![](./images/AI_concepts/how_ai_works.png)

3. Real-World Example: How ChatGPT Works

![](./images/AI_concepts/LLM.png)

Suppose you ask ChatGPT:

**"Explain what a computer is."**

Here is what happens behind the scenes:


| Step | What happens |
|--|--|
| 1. Input | You enter a question. |
| 2. Tokenization | Your text is converted into smaller units called tokens. |
| 3. Processing | The model processes tokens using its neural network. |
| 4. Context understanding | It uses relationships between tokens and the conversation context. |
| 5. Prediction | It predicts the next token based on learned patterns. |
| 6. Generation | It generates tokens sequentially to construct an answer. |
| 7. Output | You receive the final response. |

> **Important:** ChatGPT does not search a database of predefined answers for every question. A language model generates responses based on patterns and relationships learned during training and the context provided.

## **4. Main Components Behind AI**
| Component | Explanation |
|--|--|
| Data | Information used to train AI models. |
| Algorithm | Mathematical instructions used to learn patterns. |
| Machine Learning | Enables systems to learn from data. |
| Neural Networks | Computing structures inspired by interconnected neurons. |
| Model | The trained system that makes predictions or generates outputs. |
| Training | The process of teaching a model using data. |
| Inference | Using a trained model to produce an output. |


# **Types of AI Learning**
Artificial Intelligence systems can learn in different ways depending on the type of data available, the learning method, and the feedback they receive.
These learning approaches are mainly part of **Machine Learning (ML)**, a subset of Artificial Intelligence.
There are four major learning approaches:
1.  Supervised Learning
2.  Unsupervised Learning
3.  Semi-Supervised Learning
4.  Reinforcement Learning

![](./images/AI_concepts/ml_types.png)

## 1. **Supervised Learning (Labeled Data)**

Supervised Learning is a type of Machine Learning in which an AI model learns using labeled data.

Labeled data means that each training example has an input along with its correct answer (output).

The model learns the relationship between input and output and uses that knowledge to predict answers for new data.

How it works:
1. Provide input data with correct labels.
2. The model analyzes the data.
3. It makes predictions.
4. Compare predictions with actual answers.
5. Calculate errors and update model parameters.
6. Repeat until the model learns useful patterns.
Example: Spam Email Detection

> FLOW : Labeled training data --> AI model --> Learn patterns --> Trained 	model --> New Email --> Prediction --> Spam/Not Spam

###  **Types of Supervised Learning followed by Algorithms :**

1.  **Classification:** Predicts categories or classes.
		Example: Spam / Not Spam, Fraud / Not Fraud.
	-  **Logistic Regression**: Predicts probability of belonging to a class. _Example: Will a customer buy (Yes/No)?_

	-  **Decision Trees**: Splits data using yes/no questions to reach a decision. _Example: Should I play tennis? (Check weather → humidity → wind)_

	-  **Random Forest**: Combines many decision trees for better accuracy. _Example: Is this tumor benign or malignant?_

	-  **Support Vector Machines (SVM)**: Finds the best boundary line to separate classes. _Example: Classifying handwritten digits (0-9)._

	-  **K-Nearest Neighbors (KNN)**: Classifies based on similarity to nearby data points. _Example: Recommending movies based on what similar users liked._

	-  **Naive Bayes**: Uses probability rules to classify items. _Example: Sentiment analysis (Positive/Negative review)._

	-  **Neural Networks**: Mimics brain neurons to learn complex patterns. _Example: Face recognition in photos._

	-  **Gradient Boosting (XGBoost/LightGBM)**: Builds models sequentially to correct previous errors. _Example: Credit scoring for loan approval.

2. **Regression:** Predicts continuous numerical values.
		Example: House prices, temperature, salary prediction.

	-   **Linear Regression**: Fits a straight line to predict values. _Example: Predicting salary based on years of experience._
	-   **Polynomial Regression**: Fits a curved line for non-linear relationships. _Example: Growth rate of bacteria over time._
	-   **Ridge & Lasso Regression**: Linear regression with penalty to prevent overfitting. _Example: Predicting house prices with many features (size, location, age)._
	-   **Decision Tree Regression**: Uses tree splits to predict continuous values. _Example: Estimating car resale value._
	-   **Random Forest Regression**: Averages predictions from multiple trees. _Example: Forecasting electricity demand._
	-   **Support Vector Regression (SVR)**: Finds a line that fits most data points within a margin. _Example: Predicting stock prices.


## 2. **UnSupervised Learning (Unlabeled Data)**

Unsupervised Learning is a type of Machine Learning in which the model learns from data without predefined labels or correct answers.

The model independently identifies hidden patterns, similarities, relationships, or groups within the dataset.

How it works:
1. Provide unlabeled data.
2. The model analyzes the dataset.
3. It identifies similarities and differences.
4. It groups similar data or discovers patterns.
5. It produces meaningful clusters or relationships.
Example: Customer Segmentation

An e-commerce company has thousands of customers but no predefined customer categories.

The AI model analyzes purchasing behavior and groups customers into categories:
- Group A: Frequent buyers.
- Group B: Occasional buyers.
- Group C: High-value customers.

> FLOW : Unlabeled data --> AI model --> Identify Patterns --> Group similar data --> Cluster/categories



###  **Common Algorithms of Unsupervised Learning:**

1. **Clustering:** Groups similar data points.
	Example: Customer segmentation using K-Means.

	-   **K-Means Clustering**: Groups data into K distinct clusters based on distance. _Example: Segmenting customers into groups (budget, premium, luxury)._
	-   **Hierarchical Clustering**: Creates a tree-like structure of clusters. _Example: Organizing species into biological families._
	-   **DBSCAN**: Groups dense areas of data, ignoring noise. _Example: Identifying crime hotspots on a city map._
	-   **Gaussian Mixture Models (GMM)**: Assumes data comes from multiple probability distributions. _Example: Separating overlapping voice signals.


2. **Association:** Finds relationships between different items.
		Example: Customers who purchase laptops also frequently purchase laptop bags.

	-   **Apriori Algorithm**: Finds items that frequently occur together. _Example: "People who buy bread also buy butter."_
	-   **FP-Growth**: Efficiently finds frequent item sets without candidate generation. _Example: Market basket analysis for supermarket layouts.


3. **Dimensionality Reduction:** Reduces the number of features while preserving important information.
		Example: PCA (Principal Component Analysis).

	-   **Principal Component Analysis (PCA)**: Reduces many variables into fewer key components. _Example: Compressing image data while keeping important features._
	-   **t-SNE**: Visualizes high-dimensional data in 2D/3D. _Example: Visualizing clusters of similar words in NLP._
	-   **UMAP**: Faster alternative to t-SNE for visualization. _Example: Mapping genetic data to find disease patterns._
	-   **Autoencoders**: Neural networks that compress and reconstruct data. _Example: Removing noise from images.


## 3. **Semi-Supervised Learning (Labeled + Unlabeled Data)**
Semi-Supervised Learning combines supervised and unsupervised learning.
The model is trained using a small amount of labeled data and a much larger amount of unlabeled data.
This approach is useful when labeling large datasets is expensive, difficult, or time-consuming.
**How it works:**
1.  Collect a large dataset.
2.  Label a small portion of the data.
3.  Keep the remaining data unlabeled.
4.  The model learns from both datasets.
5.  It improves its ability to recognize patterns.
   
**Example: Image Recognition**
Suppose a company has 100,000 animal images:
-   1,000 images are labeled as Cat, Dog, or Bird.
-   99,000 images have no labels.
The model uses the labeled examples along with information from the unlabeled images to improve its classification.

> FLOW : Datasets --> Labeled data 1,000 images / Unlabeled data 99,000 images  --> Semi-Supervised model --> Improved trained model --> Image classification 

**Real-world applications:**
-   Image recognition.
-   Speech recognition.
-   Medical image analysis.
-   Web content classification.


###  **Common Algorithms of Semi-Supervised Learning:**

-   **Self-training**: Uses labeled data to train, then labels unlabeled data confidently. _Example: Classifying web pages when only a few are labeled._
-   **Co-training**: Uses two different views of data to improve learning. _Example: Classifying videos using both audio and visual features._
-   **Graph-based Methods**: Uses connections between data points to spread labels. _Example: Detecting fake accounts in social networks.



## 4. **Reinforcement Learning (Rewards & Penalties)**
Reinforcement Learning is a type of Machine Learning in which an AI agent learns by interacting with an environment.
The agent performs actions and receives rewards or penalties based on its behavior.
Its objective is to learn a strategy (called a policy) that maximizes the total expected reward over time.

**How it works:**
1.  Agent observes the environment.
2.  Agent selects an action.
3.  Environment responds to that action.
4.  Agent receives a reward or penalty.
5.  Agent learns from the feedback.
6.  The process repeats to improve its decisions.
    
**Example: Self-Learning Game AI**
Imagine an AI agent learning to play a game.
-   It makes a correct move and receives a reward.
-   It makes a bad move and receives a penalty.
-   It learns which actions produce better outcomes.
-   Over time, it develops a better playing strategy.

> FLOW :   Environment --> (State/Observation) / (Rewards/Penalties) / (Action) --> AI agent --> Learn better strategy. 

**Real-world applications:**
-   Robotics.
-   Autonomous systems.
-   Game-playing AI.
-   Resource optimization.


###  **Common Algorithms of Reinforcement  Learning:**

-   **Q-Learning**: Learns the value of actions in states to maximize reward. _Example: Teaching a robot to navigate a maze._
-   **Deep Q-Networks (DQN)**: Combines Q-learning with neural networks for complex tasks. _Example: Playing Atari games at human level._
-   **Policy Gradient Methods**: Directly learns the best action strategy. _Example: Training a drone to fly smoothly._
-   **Actor-Critic Methods**: Uses two networks—one to act, one to evaluate. _Example: Autonomous driving decisions._
-   **Proximal Policy Optimization (PPO)**: Stable policy optimization for complex environments. _Example: Training AI agents in video games like Dota 2._
-   **SARSA**: Similar to Q-learning but uses actual next action taken. _Example: Real-time traffic light control.


--- 
---


# **Training vs Inference in AI**
Training and inference are two fundamental stages of an Artificial Intelligence (AI) model's lifecycle.
-   **Training:** The process of teaching an AI model to learn patterns from data.
-   **Inference:** The process of using an already-trained AI model to make predictions or generate outputs from new input data.

In simple terms:-

**Training = Learning**

**Inference = Applying what has been learned**

## **1. Training in AI**

Training is the process in which an AI model learns from a large dataset.

During training, the model:
1.  Receives training data.
2.  Processes the input data.
3.  Makes an initial prediction.
4.  Compares its prediction with the expected answer.
5.  Calculates the error (loss).
6.  Adjusts its internal parameters (weights and biases).
7.  Repeats the process until its performance improves.

**Example: Email Spam Detection**
Suppose we provide an AI model with 10,000 emails.
-   5,000 emails are labeled Spam.
-   5,000 emails are labeled Not Spam.

The model analyzes patterns such as suspicious links, keywords, sender information, and email structure.
Over multiple training iterations, it learns to distinguish spam emails from legitimate emails.

### Diagram

![](./images/AI_concepts/training_in_AI.png)

Important terms:
- Weights: Numerical values that determine the strength of connections in a neural network.
- Biases: Additional numerical values that help the model adjust its predictions.
- Loss: A measurement of how far the model's prediction is from the expected result.
- Backpropagation: A method used to calculate how model parameters should change to reduce errors.
- Epoch: One complete pass through the entire training dataset.



## **2. Inference in AI**

Inference happens after the model has been trained.
During inference, the model receives new input data and generates an output using the patterns it learned during training.
Unlike training, normal inference does not involve updating model weights.

**Example: Email Spam Detection**

Now suppose a new email arrives.

The trained AI model:

1.  Receives the new email.
2.  Processes its content.
3.  Analyzes learned patterns.
4.  Predicts whether it is Spam or Not Spam.
5.  Returns the result.

### Diagram

![](./images/AI_concepts/Inference_in_AI.png)

![](./images/AI_concepts/training_vs_Inference.png)


# **Deep Learning**
Deep Learning is a specialized subset of Machine Learning inspired by the structure of the human brain. While traditional ML often requires humans to manually identify features (like "edges" or "shapes" in an image), Deep Learning uses multi-layered algorithms to automatically learn these features from raw data.

Deep Learning (DL) is a subfield of Machine Learning (ML) that enables computers to learn complex patterns from large amounts of data using structures called Artificial Neural Networks (ANNs).

These networks are inspired by the way biological neurons in the human brain communicate, although artificial neural networks are mathematical and computational systems, not actual brains.

Deep Learning is widely used in:
- ChatGPT and other AI chatbots.
- Face recognition.
- Self-driving cars.
- Voice assistants.
- Image and video generation.
- Medical image analysis.
- Language translation.


## **What Is a Neural Network?**

An Artificial Neural Network (ANN) is a computing model consisting of interconnected artificial neurons arranged in layers. Each neuron receives input, performs mathematical calculations, and passes its output to other neurons.

![](./images/AI_concepts/artificial_neural_network.png)


#### **How it Works (The Process):**

1.  **Input Layer**: Receives raw data (e.g., pixels of an image).
2.  **Hidden Layers**: The "brain" of the network. Each layer processes the information from the previous one:
    -   **Weights**: Determine the importance of each input.
    -   **Biases**: Adjust the output to fit the data better.
    -   **Activation Functions**: Decide if a "neuron" should fire (pass information) or not.
3.  **Output Layer**: Produces the final prediction (e.g., "This is a cat").

#### **The Learning Process (Backpropagation):**

-   The network makes a guess.
-   It compares the guess to the actual answer (the label).
-   It calculates the **error** (loss).
-   It goes backward through the layers to adjust the **weights** and **biases** to reduce that error next time.


### **Simple Analogy**

Imagine you are teaching a child to recognize a dog:

-   **Traditional ML**: You tell the child, "Look for pointy ears, a tail, and four legs." (Manual feature extraction).
-   **Deep Learning (Neural Networks)**: You show the child 1,000 photos of dogs and 1,000 photos of cats. The child's brain (the neural network) eventually figures out on its own what makes a dog a dog, without you explicitly listing the rules.

> **Example: Cat and Dog Classification**
> - Traditional ML: Humans may need to identify features such as ears, eyes, and shapes and provide them to the algorithm.
> - Deep Learning: A CNN can learn useful visual features directly from training images.


## **Types of Deep Learning Neural Networks**

**1. Artificial Neural Network (ANN / MLP)**
A general-purpose network where neurons in one layer connect to neurons in the next layer.
Example: House price prediction, customer classification.

**2. Convolutional Neural Network (CNN)**
Designed mainly for image and visual data. It learns features such as edges, shapes, textures, and objects.
Example: Face recognition, medical image analysis.

**3. Recurrent Neural Network (RNN)**
Designed for sequential data. It maintains information from previous steps to help process the current input.
Example: Time-series forecasting, speech processing.

**4. Long Short-Term Memory (LSTM)**
A special type of RNN designed to capture longer-term dependencies using memory cells and gates.
Example: Language processing, time-series forecasting.

**5. Transformers**
Use an attention mechanism to identify relationships between different parts of input data. Transformers are the foundation of many modern Large Language Models (LLMs).
Example: ChatGPT, Claude, Gemini, language translation.

**6. Generative Adversarial Networks (GANs)**
Use two competing neural networks: a Generator and a Discriminator that compete against each other.
Example: Synthetic image generation.

**7. Autoencoders**
Learn to compress data into a smaller representation and reconstruct the original data.
Example: Noise removal, anomaly detection, data compression.

**8. Graph Neural Networks (GNNs)**
Designed to learn from graph-structured data consisting of nodes and connections (edges).
Example: Fraud detection networks, social networks, drug discovery.

![](./images/AI_concepts/Deep_Learning%20Concept_Map.png)

---
---

# Natural Language Processing (NLP)
It is a field of AI that enables computers to understand, interpret, process, and generate human language.

Examples:
- ChatGPT understanding your questions.
- Google Translate translating languages.
- Email spam detection.
- Voice assistants understanding commands.
- Sentiment analysis of customer reviews.
- Text summarization.


## **How Is Deep Learning Used in NLP?**

Earlier NLP systems commonly used manually designed rules and traditional ML algorithms.

Modern NLP uses Deep Learning architectures, particularly Transformers.

Example: When you ask ChatGPT:

"What is a database?"

The system performs several operations:
1.  Tokenization – Breaks text into tokens.
2.  Embedding – Converts tokens into numerical representations.
3.  Transformer processing – Uses attention to understand relationships between tokens.
4.  Prediction – Predicts the next token.
5.  Generation – Produces a complete response.

---
---
# **Large Language Model (LLM)**


**NLP is the technology that helps computers work with human language, while an LLM is a powerful type of AI model that can understand and generate human-like text.**

LLMs have made NLP significantly more powerful. They are behind many modern AI applications, including ChatGPT, Gemini, Claude, and coding assistants.

An LLM is an AI model trained on enormous amounts of text and other language data to learn patterns, relationships, context, and structures in human language.
An LLM is a large-scale Deep Learning model, generally based on Transformer architecture, trained on massive datasets to understand and generate human language.

### **1. Why Is It Called a Large Language Model?**

**Large** : Uses a large number of model parameters and substantial training data and computational resources.
**Language** : Primarily works with human language, such as English, Hindi, French, etc.
**Model** : A mathematical system trained to learn patterns from data.

### **2. What are parameters?**

Parameters are numerical values (weights and biases) that a model learns during training.
They help determine how the model processes input and generates output.

For example:

-   A smaller model might have 1 billion parameters.  
-   A larger model might have 70 billion parameters.
-   Some models have hundreds of billions of parameters.
    
More parameters do not automatically mean a better model. Training data quality, architecture, training methods, and inference capabilities also matter.

### **3. How Much Data Is Used to Train an LLM?**

Modern LLMs can be trained on enormous datasets containing billions or trillions of tokens.

But first, understand the difference between data and tokens.
**What is a token?**
A token is a small unit of text processed by a language model. It can be:
-   A complete word.
-   Part of a word.
-   A punctuation mark.
-   A number or other text symbol.

For example:
**Input sentence:**

"Artificial Intelligence is changing the world."

**Illustrative token breakdown:**

`Artificial`  `Intelligence` `is` `changing` `the` `world`

Actual tokenization depends on the model's tokenizer. A word may be split into multiple tokens.`

### **4. What does one trillion tokens mean?**
It represents an enormous amount of text data, potentially collected from many different sources.

LLM training datasets may contain information from sources such as:
-   Books.
-   Websites.
-   Research papers.
-   Technical documentation.
-   Public code repositories.
-   Educational material.
-   Other licensed or specially curated datasets.

> **Important distinction:** One trillion tokens does not mean one trillion words, documents, or files. Tokens are smaller units of text, and the dataset may contain repeated, filtered, or processed material.

**Complete LLM training work Flow :-**
> Massive training dataset --> Data cleaning & processing --> Tokenization --> Pretraining --> Base LLM --> Fine-Tuning --> Instruction Tuning & Alignment --> Final Assistant Model --> Inference --> User Response.

### **5. How Does an LLM Actually Generate an Answer?**
Let's say you ask an LLM:

"What is a database?"

The process looks like this:
![](./images/AI_concepts/How_Does%20_LLM_%20Generate_Answer.png)


### **6. Trillion Tokens vs Billion Parameters**

1. **Tokens** : Amount of text processed during training  : 1 trillion tokens

2. **Parameters** : Numbers learned by the model during training : 70 billion parameters
Think of it this way:

-   Tokens = Learning material.
    
-   Parameters = What the model learns internally.


### 7. **How Do Large Language Models Work?**
**Step 1: Tokenization**  
The LLM breaks down text into manageable units called tokens. It handles words, subwords, or characters using techniques like BPE, WordPiece, or SentencePiece. This process transforms natural language into token IDs that the model can process, with special tokens marking the beginning, end, or special functions within the text. Vocabulary size and token compression techniques are crucial for efficient processing.  
  
**Step 2: Embedding**  
This layer transforms discrete token IDs into rich vector representations in a high-dimensional semantic space. It combines word vectors with positional encoding to preserve sequence information. The embedding matrix captures semantic relationships between words, allowing similar concepts to exist near each other in the vector space.  
  
**Step 3: Attention**  
The heart of modern LLMs, attention determines which parts of the input to focus on when generating each output token. Using query, key, and value vectors, it computes relevance scores between all tokens in the sequence. Multi-head attention processes information in parallel across different representation subspaces, capturing various relationships simultaneously. Self-attention allows the model to consider the entire context when processing each token.  
  
**Step 4: Feed-Forward**  
This component transforms each token's representation independently through a multi-layer perceptron (MLP). It applies non-linear activation functions like GELU or ReLU to introduce complexity that captures subtle patterns in the data. The feed-forward network increases the model's capacity to represent complex functions and relationships. It processes token representations individually, complementing the contextual processing of the attention mechanism.  
  
**Step 5: Normalisation**  
Layer normalisation standardises inputs across features, while residual connections allow information to flow directly through the network. Pre-norm and post-norm architectures offer different stability-performance tradeoffs. Dropout prevents overfitting by randomly deactivating neurons during training, forcing the model to develop redundant representations.  
  
**Step 6: Prediction**  
The final step transforms the processed representations into probabilities over the vocabulary. It generates logits (raw scores) for each possible next token, which are converted to probabilities using the softmax function. Temperature sampling controls randomness in generation, with lower temperatures producing more deterministic outputs. Decoding strategies like greedy, beam search, or nucleus sampling determine how the model selects tokens during generation.  
  
What makes LLMs different from traditional language processing systems is their autoregressive nature. This creates a step-by-step generation process rather than producing entire responses at once.

![](./images/AI_concepts/how_LLM_works.gif)


### **8. Types of LLMs**

**1. Proprietary / Closed-weight LLMs**

These are models whose underlying weights are not publicly available for unrestricted download.

Examples:

-   GPT models – OpenAI.
-   Claude models – Anthropic.
-   Gemini models – Google.
-   Grok models – xAI.
    
You generally access them through websites, applications, or APIs.

**2. Open-weight LLMs**

These models make their trained weights available for download under specified licenses.

Developers can potentially:

-   Download the model.
-   Run it on their own infrastructure.
-   Fine-tune it.
-   Build custom AI applications.
-   Integrate it into their software.
    

Examples:

-   Llama – Meta.
-   Qwen – Alibaba.
-   DeepSeek – DeepSeek.
-   Gemma – Google.
-   Mistral – Mistral AI.
-   GPT-OSS – OpenAI.

### **9.Complete LLM Concept Diagram**

![](./images/AI_concepts/Complete_LLM_Concept_Diagram.png)



---
---
## The complete relationship diagram

![](./images/AI_concepts/complete_relationship_diagram.png)

