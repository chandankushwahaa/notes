#### Content
1. [AI Concepts](#ai-concepts)
2. [How AI Works](#how-artificial-intelligence-ai-works)
3. [Types of AI Learning](#types-of-ai-learning)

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
-   **SARSA**: Similar to Q-learning but uses actual next action taken. _Example: Real-time traffic light control._

