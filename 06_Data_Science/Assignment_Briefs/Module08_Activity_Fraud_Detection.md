**Scenario**  
You are a data scientist at a major bank investigating suspicious credit card transactions. The bank believes that fraud is slipping through existing rules and wants a model that flags risky transactions in real time without overwhelming analysts with false alerts.

Use this dataset:  
[https://www.kaggle.com/datasets/mlg-ulb/creditcardfraudLinks to an external site.](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

Focus on how metric choice and optimization techniques (cross-validation, regularization, tuning, thresholds) change your model’s decisions and how you explain those choices to non‑technical stakeholders.

**Group tasks**

1. From a business and data perspective, what story does this dataset tell? What did you learn from your exploratory data analysis?
2. What model did you design to help the bank automatically flag suspicious transactions, and why is this approach appropriate for this business problem?
3. What baseline performance did you obtain (report accuracy, precision, recall, and F1), and how would you explain these numbers to a business stakeholder who asks, “Is 98% accuracy on this fraud dataset actually good for us?”
4. The bank wants fewer missed frauds without drowning analysts in false alerts. What specific changes did you make over the baseline (e.g., cross-validation, regularization, hyperparameter tuning, decision threshold), and how did each change affect your metrics and the trade‑off between false negatives and false positives?
5. Your manager asks: “How would you improve this model if it started to overfit?” Answer using the changes you actually tried in this project.
6. Imagine you are in a stakeholder meeting and someone says: “Walk me through how you chose your evaluation metrics and tuned your model for this fraud problem.” Based on your work in this activity, give a 3–5 sentence answer that you would be comfortable using in a real interview.