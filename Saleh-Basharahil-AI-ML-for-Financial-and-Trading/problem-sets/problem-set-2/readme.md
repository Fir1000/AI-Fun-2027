# Problem Set 2: Foundations, Capabilities, and Limits of AI & Machine Learning

* **Student:** Saleh Basharahil
* **Project Focus:** AI/ML for Financial and Trading

---

## Problem 1: What is AI/ML, and Why Do We Need It?

### 1.1 Define and Distinguish Clearly
Artificial Intelligence (AI) is the general field of building systems that can do tasks that normally take human intelligence, like recognizing patterns, making decisions, or understanding language. Machine Learning (ML) is a branch of AI where a system learns patterns from past data instead of having every single rule coded by hand.

In short, AI is the bigger picture and ML is one of the main ways we build it. For example, an automated trading bot that monitors markets, decides when to act, and manages risk is an AI system, while the model inside it trained on historical price data to estimate short-term price direction is the ML part.

### 1.2 ML vs. Traditional Programming
In **traditional programming**, you give the computer explicit rules and input data, and it processes those rules step by step to produce an output. For instance, you might write a rule saying: if a stock's 20-day moving average crosses above its 50-day moving average and RSI is below 30, generate a buy signal.

In **machine learning**, the workflow flips for the learning stage: you feed historical inputs along with known outcomes (like past market features and whether price went up or down), the algorithm adjusts its internal parameters during training to reduce prediction errors, and the resulting trained model outputs predictions or probabilities on new data.

### 1.3 Why Use ML? Two Real-World Problems
1. **Spotting Fraud in High-Volume Card Transactions:** If you write fixed rules like "flag any payment over $1,500," fraudsters easily bypass it by making smaller purchases, while normal users traveling or buying electronics get blocked unnecessarily. An ML model can look at spending habits, timing, merchant type, and account history together to spot unusual behavior much more accurately.
2. **Reading Market Sentiment Across Thousands of News Headlines:** Writing rigid keyword rules fails because words like "cut," "beat," or "miss" mean very different things depending on context (earnings vs. central bank rates vs. guidance). ML models can learn context from labeled examples and score sentiment or news impact across large volumes of headlines much faster than manual rules.

---

## Problem 2: Capabilities, Strengths, and Limitations of AI/ML

### 2.1 Where AI/ML Excels
1. **Finding Patterns Across Many Variables at Once:** In markets, price moves alongside volume, volatility, interest rates, and related assets. ML models can handle many numerical features together and capture non-linear relationships that are hard to see just by looking at a single chart.
2. **Repetitive Scoring & Forecasting at Scale:** Once trained, an ML model can score hundreds of stocks, loans, or transactions in seconds using the exact same criteria, which is hard to do consistently by hand.
3. **Processing Unstructured Text & Documents:** Models can scan earnings releases, news feeds, or filings and extract useful signals much faster than a person reading everything line by line.

### 2.2 Where AI/ML Fails or Struggles
1. **Cause and Effect (Causal Reasoning):** Most ML models learn correlations from past data, not true cause-and-effect. If a central bank suddenly changes policy or a new market rule starts, a model relying on past correlations can give misleading signals.
2. **Rare Extreme Events:** Market crashes, liquidity freezes, or sudden shocks happen rarely, so there are very few examples in training data. Models struggle when pushed into extreme situations they have barely seen before.
3. **Changing Market Conditions:** Markets shift over time—what works in a calm trend can fail when volatility spikes or market behavior changes. A model trained on old conditions can lose accuracy if the environment shifts.

### 2.3 Task Decomposition: Loan Approval Workflow
If we break down a **loan approval** process into smaller steps:
1. **Basic Eligibility & Document Check:** Check required documents, ID, and strict policy rules (like minimum age or required income proof) using standard checks—not ML.
2. **Data Cleaning & Feature Prep:** Organize income, existing debt, payment history, and account age into clean features while catching missing or messy entries.
3. **Default Risk Estimation:** Use an ML model trained on past loan outcomes to estimate the likelihood of repayment issues.
4. **Final Decision & Exception Review:** Combine the risk score with lending limits and company policy, and send borderline or unusual cases (like irregular self-employed income) to a human reviewer.

---

## Problem 3: Uniquely Human Capabilities in an AI World

### 3.1 The Human Edge
1. **Taking Real Responsibility:** A model only outputs numbers or scores; it cannot be held legally, ethically, or financially accountable when a decision hurts someone. Humans have to own the responsibility for real-world consequences.
2. **Balancing Conflicting Priorities:** In real life, choices often involve trade-offs—like chasing higher returns versus protecting capital, or acting fast versus being cautious. Math and pattern matching optimize a formula, whereas humans weigh competing values and personal goals.
3. **Judging Unusual Contexts:** When something unprecedented happens in the real world, past data patterns may no longer fit. Humans can step back, read the broader situation, and use judgment when the playbook breaks.

### 3.2 Designing Human-AI Collaboration: Financial / Investment Advisor
* **Role:** Investment & Portfolio Advisor.
* **What AI/ML Does:** Gathers market data, tracks indicators and news, flags unusual volatility or anomalies, and runs scenario simulations quickly.
* **What the Human Does:** Talks with the client to understand their real risk comfort, goals, and cash needs; questions model signals during unusual market events; and makes the final call and takes responsibility toward the client.
* **Why Split It This Way:** Letting AI handle heavy data crunching and pattern scanning saves time and reduces blind spots, while keeping humans in charge of client goals, unusual situations, and accountability keeps decisions grounded in reality.
