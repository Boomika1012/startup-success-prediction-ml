**START-UP** **SUCCESS** **PREDICTION** **USING** **MACHINE**
**LEARNING**

This project aims to predict the success or failure of startups using
advanced machine learning techniques.A hybrid model combining Gradient
Boosting, Artificial Neural Network (ANN), and a Logical Threshold Rule
is developed to enhance prediction accuracy and interpretability.

**PROJECT** **OVERVIEW**

This project predicts the success or failure of startups using a hybrid
model that combines,

> 1\. Gradient Boosting Classifier (GB) – identifies the most important
> startup features.
>
> 2\. Artificial Neural Network (ANN) – captures complex and non-linear
> relationships within the data.
>
> 3\. Logical Threshold Rule – corrects unrealistic predictions for
> startups with very low activity levels.

The model classifies startups as,

> • 1 = Successful (Acquired or IPO)
>
> • 0 = Unsuccessful (Closed or Operating)

The system is deployed through an interactive Gradio web interface,
allowing users to input startup information, generate predictions, and
visualize model performance.

**DATASET** **DETAILS**

**Source:** Kaggle Startup Dataset -
[<u>https://www.kaggle.com/datasets/manishkc06/startup-success-prediction</u>](https://www.kaggle.com/datasets/manishkc06/startup-success-prediction)

**Number** **of** **Attributes:** 15 features were selected based on
Gradient Boosting feature importance to ensure that only the most
relevant factors were included.

**SYSTEM** **REQUIREMENTS**

**Install** **the** **following** **Python** **libraries** **before**
**running** **the** **project:**

!pip install pandas numpy scikit-learn tensorflow gradio matplotlib
seaborn

Libraries used pandas, numpy, scikit-learn, tensorflow keras, gradio,
matplotlib, seaborn.

**HOW** **TO** **RUN** **THE** **PROJECT** **(IN** **GOOGLE** **COLAB)**

> 1\. Open [<u>Google Colab</u>](https://colab.research.google.com/)
>
> 2\. Upload the project code file (.ipynb).
>
> 3\. Upload the dataset CSV file when prompted.
>
> 4\. Run the cells.
>
> 5\. Once training completes, the Gradio interface will launch with a
> public link.
>
> 6\. Click the link to open the Startup Success Prediction Web App.

**NOVELTY** **OFTHE** **PROJECT**

This project introduces a Threshold-Based Rule Logic (Low-Activity
Detection Mechanism) that enhances prediction accuracy by combining
data-driven learning with logical reasoning.

> • Detects startups with very low funding, few or no milestones,
> minimal relationships or collaborations. If these conditions are
> detected, the model logically adjusts the prediction to avoid false
> success outcomes.
>
> • This mechanism makes the system context-aware, improving real-world
> interpretability and reliability. The approach enhances accuracy and
> realism compared to traditional purely data-driven models.

**OUTPUT** **DETAILS**

**1.** **Model** **Performance**

> • **Gradient** **Boosting:**Accuracy - 0.92, F1-Score - 0.91
>
> • **Shallow** **ANN:**Accuracy - 0.91, F1-Score - 0.89
>
> • **Hybrid** **(GB** **+** **ANN):**Accuracy - 0.92, F1-Score - 0.94

The Hybrid model achieved the highest overall performance, combining the
strengths of Gradient Boosting and ANN for more reliable predictions.

**2.** **Visualization** **Outputs**

> • ANN training and validation accuracy/loss curves.
>
> • Accuracy comparison of all models.
>
> • ROC curve for hybrid model performance.
>
> • Confusion matrix of prediction results.

**3.** **Gradio** **Interface** **Tabs**

> • **Home** **Page:** Project overview and description.
>
> • **Prediction** **Tab:** Input fields for startup data and prediction
> output.
>
> • **Visualization** **Tab:** Graphs showing model performance.
>
> • **Insights** **Tab:** Dataset-level insights and key findings.

**SAMPLE** **TEST** **CASES**

> **Test** **Case** Successful Startup
>
> Unsuccessful Startup

**Input** labels: 1, funding_total_usd: 450000, milestones: 3,
relationships: 6, avg_participants: 4, category_code: 3, founded_at:
2016

labels: 0, funding_total_usd: 25000, milestones: 1, relationships: 1,
avg_participants: 1, category_code: 5, founded_at: 2018

> **Predicted** **Class** 1 (Successful)

0 (Unsuccessful)

**Interpretation** Strong financial and operational indicators multiple
milestones, solid funding, and collaborative network. The hybrid model
predicts success with high confidence.

Very low funding and weak activity metrics trigger the Threshold-Based
Rule Logic, marking this startup as unsuccessful.

**FEATURES** **OFTHE** **SYSTEM**

> • Hybrid (Gradient Boosting + ANN) model for improved classification
> performance
>
> • Logical rule layer prevents false positive predictions for inactive
> startups
>
> • Intuitive Gradio-based web interface for user interaction
>
> • Interactive visualizations for better interpretability
>
> • Context-aware, interpretable, and reliable prediction framework

**PROJECT** **CONTRIBUTOR**

**Name:** Boomika S
