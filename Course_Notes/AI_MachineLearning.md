# 59a. AI & Machine Learning

### <ins>What is AI?</ins>

<ins>Artificial Intelligence (AI)</ins> uses computers to simulate intelligence, allowing them to exhibit behaviors typically associated with humans, such as recognizing patterns, learning, making decisions, and solving problems.

- Although ChatGPT is on everyone’s mind these days, the field of AI is much wider.

Some examples:

- <ins>Virtual Assistants</ins>: Siri, Alexa, Google Assitant
- <ins>Recommendation Systems</ins>: Netflix, YouTube, Amazon product recommendations.
- <ins>Self-driving cars and robotics</ins>: Tesla FSD, Waymo
- <ins>Chatbots</ins>: ChatGPT, virtual concierges
- <ins>Game play and analysis</ins>: Stockfish (Chess), AlphaGo (Go)
- … and many more

AI is growing in importance, driven by increased computing power, availability of big data, and breakthroughs in AI research (ie: the AI boom since ChatGPT’s release).

---

### <ins>What is ML?</ins>

<ins>Machine learning (ML)</ins> is a subset of AI that focuses on enabling computers to learn from data and improve without the need for explicit programming.

- Instead of hard-coded instructions (programmed by a human), ML algorithms identify patterns in data and make predictions or decisions based on those patterns.

<img width="760" height="311" alt="image" src="https://github.com/user-attachments/assets/50555600-0466-41e3-9e6f-3116333f6de8" />

---

### <ins>Types of ML</ins>

<ins>Supervised learning</ins>

- The model is trained on labeled data, where the correct answers are provided, to make predictions or classifications on new data

<ins>Unsupervised learning</ins>

- The model is given unlabeled data and tasked with finding patterns, relationships, or groupings within the data.

<ins>Reinforcement learning</ins>

- The model learns by interacting with an environment, receiving rewards or penalties based on its actions to maximize its performance over time.

<ins>Deep learning</ins>

- A specialized subset of ML that uses multi-layered neural networks to handle large datasets and perform complex tasks like image recognition and natural language processing.

<img width="490" height="223" alt="image" src="https://github.com/user-attachments/assets/4db73cb5-d5a4-495a-943e-70010413f96b" />

---

### <ins>Supervised Learning</ins>

Supervised learning trains the model on a labeled dataset.

Each input provided to the model for training for a corresponding label.

By examining these labelled examples, the mode learns the relationship between the data and the given label.

<img width="870" height="241" alt="image" src="https://github.com/user-attachments/assets/20ced9e4-72f8-4159-a240-70bbc40175ea" />

By training on labeled examples, the model learns to classify new, unseen data with high accuracy.

<ins>Advantages</ins>:

- Highly accurate labeled data is available.
- Straightforward to understand and implement.

<ins>Disadvantages</ins>:

- Requires large, labeled datasets, which can be expensive and time-consuming to create.’
- Output is limited to the labels in the training data.

---

### <ins>Unsupervised learning</ins>

<ins>Unsupervised learning</ins> trains the model on an unlabeled dataset.

- No predefined labels are provided.
- The model can discover patterns, structures, or relationships within the data (without human supervision).
- It groups (clusters) similar data points based on shared features.

<img width="867" height="271" alt="image" src="https://github.com/user-attachments/assets/c0bb02a0-be6a-4d07-8a41-1ba3d0b1236e" />

<ins>Advantages:</ins>

- No need for labeled data.
- Reveals hidden patterns.

<ins>Disadvantages</ins>:

- Interpretation and labeling of the results is required.
- Less accurate.

---

### <ins>Reinforcement learning</ins>

Reinforcement learning trains a model by rewarding or penalizing its actions in a given environment to maximize its performance over time.

- The model learns to take actions that achieve the highest reward or best outcome.

<ins>How it works</ins>:

- The model (called an agent) interacts with an environment.
- It takes an action and receives feedback (reward or penalty).
- Over time, it learns which actions lead to the best results.

<img width="343" height="230" alt="image" src="https://github.com/user-attachments/assets/6dd84acf-00b6-4c41-8dc1-cf80a04c50ee" />

Applications include:

- <ins>Self-driving cars</ins>: Learning how to navigate safely by trial and error.
- <ins>Game AI</ins>: Mastering strategies in games like Chess, Go, or video games.
- <ins>Robotics</ins>: Teaching robots how to walk, pick up objects, or perform tasks.

<ins>Advantages:</ins>

- Capable of learning complex behaviors.
- Adapts to dynamic environments.

<ins>Disadvantages</ins>:

- Resource intensive.
- Risk of suboptimal learning if the reward system isn’t properly designed.

---

### <ins>Deep Learning</ins>

<ins>Deep learning</ins> uses artificial neural networks to process and learn from large and complex datasets.

- An artificial neural network is a computational model inspired by how biological neural networks, like the human brain, process information.
- Data is passed through multiple layers of nodes (neurons), with each layer extracting increasingly abstract features.
- The neural network can be trained using supervised, unsupervised, and/or reinforcement methods.

<img width="738" height="218" alt="image" src="https://github.com/user-attachments/assets/6aa4579f-416e-4461-9623-63230c886795" />

<ins>Advantages</ins>:

- Deep learning excels at handling large, unstructured datasets like images, audio, and text.
- Achieves state-of-the-art performance in tasks like image recognition, natural language processing (NLP), and autonomous driving.

<ins>Disadvantages</ins>:

- Resource intensive.
- The model can be a “black box”, making it difficult to interpret how it arrives at its decisions.

---

### <ins>Predictive and Generative AI</ins>

<ins>Predictive AI:</ins>

- Uses machine learning to analyze historical data and predict future outcomes or trends.
    - Security anomaly detection, weather forecasting.

<ins>Generative AI</ins>:

- Uses machine learning to learn patterns from existing data and create new content, such as text, images, or audio.
    - ChatGPT, Gemini, Midjourney, DALL-E, etc.

<img width="501" height="239" alt="image" src="https://github.com/user-attachments/assets/2caa7ac2-8c2e-4f93-902c-f7ecfe92c4f8" />

---

### <ins>Predictive AI</ins>

<ins>Predictive AI</ins> analyzes historical data to forecast future outcomes, trends, or events.

- The model identifies patterns and correlations in past data.
- The learned patterns are applied to make predictions.

<ins>Applications</ins>:

- <ins>Healthcare</ins>: Predicting patient outcomes or disease progression.
- <ins>Network security</ins>: Detecting anomalies that might indicate a potential threat or failure.
- <ins>Traffic management</ins>: Predicting congestion based on historical and real-time traffic data.
- <ins>Business forecasting</ins>: Predicting sales trends or customer behavior.
- <ins>Weather forecasting</ins>: Analyzing meteorological data to predict weather conditions.

<ins>Advantages</ins>:

- Improves decision-making by providing actionable insights.
- Detects potential problems before they occur (eg: network issues or severe weather)

<ins>Disadvantages</ins>:

- Requires high-quality, relevant historical data.
- Accuracy depends on how well the patterns in past data generalize to new scenarios.

---

### <ins>Generative AI</ins>

<ins>Generative AI</ins> learns patterns from existing data and creates new content, such as text, images, and audio.

- It focuses on producing outputs that resemble the input that it was trained on.

<img width="688" height="222" alt="image" src="https://github.com/user-attachments/assets/dfa2a4a7-1253-4922-84e1-ca700585c719" />

<ins>Applications</ins>:

- <ins>Text generation</ins>: ChatGPT, Gemini, Copilot (LLMs)
- <ins>Image generation</ins>: Midjourney, DALL-E
- <ins>Video generation</ins>: Sora (OpenAI), Veo 2 (Google)

<ins>Advantages</ins>:

- Great for creative tasks where human input is limited or time-consuming.
- Enables automation of content creation across various fields.

<ins>Disadvantages</ins>:

- Risks of misuse (eg: deepfakes, plagiarism).
- Generated content is only as good as the quality of the training material.
- Hallucinations

---

### <ins>Predictive & Generative AI in Networks</ins>

<ins>Predictive AI</ins>:

- <ins>Traffic forecasting</ins>: Predict network traffic patterns to optimize bandwidth allocation and prevent congestion.
- <ins>Security threat detection</ins>: Identify anomalies or suspicious patterns in real-time to mitigate potential security threats.
- <ins>Predictive maintenance</ins>: Anticipate hardware failures by analyzing historical and current performance data, reducing downtime.

<ins>Generative AI</ins>:

- <ins>Network documentation</ins>: Generate documentation about network configurations, policies, etc.
- <ins>Configuration generation</ins>: Automatically generate configurations for network devices based on desired policies and requirements.
- <ins>Network design</ins>: Suggest optimized network layouts or modifications tailored to specific business needs and workloads.
- <ins>Troubleshooting</ins>: Produce solutions or diagnostics based on log files or error messages to resolve issues efficiently.
- <ins>Script generation</ins>: Automatically generate network automation scripts (eg: Python scripts to configure network devices).

---

## <ins>AI in Cisco Catalyst Center</ins> (This material is NOT on the CCNA 1.1 exam)

([jitl.jp/cat-ai](jitl.jp/cat-ai) for a Cisco video going into more detail)

Cisco Catalyst Center (formerly DNA Center) features a variety of AI-enable features to identify issues before they impact users, reduce the time required to resolve issues, and increase the performance and security of the network.

Features include…

- <ins>AI Network Analytics</ins>
    - Uses AI to establish the baseline behavior of the network.
    - Provides insights and recommendations for optimizing network performance.
    - Continuously monitors the network to predict and detect anomalies.
    
- <ins>Machine Reasoning Engine (MRE)</ins>
    - Uses AI to perform root-cause analysis when network issues arise.
    - Suggest resolutions or takes automated corrective actions without requiring manual intervention.
    - Reduces downtime by identifying and resolving issues faster than traditional methods.
    
- <ins>AI Endpoint Analytics</ins>
    - Identifies and classifies devices on the network, providing detailed visibility.
    - Detects unauthorized devices or unusual behavior.
    - Simplifies device onboarding by automating profiling and segmentation.
    
- <ins>AI-Enhanced Radio Resource Management (RRM)</ins>
    - Optimizes wireless network performance by dynamically adjusting radio settings.
    - Uses AI to balance load, reduce interference, and improve coverage across wireless access points.

---

## <ins>SUMMARY</ins>

<ins>Artificial Intelligence (AI)</ins> uses computers to simulate intelligence (pattern recognition, learning, problem solving, etc.)

<ins>Machine Learning (ML)</ins> is a subset of AI that focuses on enabling computers to automatically learn from data and improve without the need for explicit programming.

- <ins>Supervised learning</ins>: The model is trained on labeled data to make predictions or classifications on new data.
- <ins>Unsupervised learning</ins>: The model is trained on unlabeled data to find patterns, relationships, or groupings in the data.
- <ins>Reinforcement learning</ins>: The model learns by interacting with an environment, receiving penalties, or rewards based on its actions.
- <ins>Deep learning</ins>: A specialized subset of ML that uses multi-layered neural networks to handle large datasets and perform complex tasks.

<ins>Predictive AI</ins> uses machine learning to analyze historical data and predict future outcomes or trends.

- Network traffic forecasting, threat detection, predictive maintenance.

<ins>Generative AI</ins> uses machine learning to learn patterns from existing data and create new content, such as text and images.

- Configuration generation, troubleshooting, script generation.

<img width="442" height="202" alt="image" src="https://github.com/user-attachments/assets/4ac0411b-3d45-46a0-9788-36e1f49872dd" />

<ins>Cisco Catalyst Center</ins> includes several AI-enabled features:

- AI Network Analytics
- Machine Reasoning Engine (MRE)
- AI Endpoint Analytics
- AI-Enhanced Radio Resource Management (RRM)
