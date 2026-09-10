# Detecting Malicious LLM Prompts: A Classifier for Prompt Injection and Jailbreak Attacks


> 💡 **Note for the team:** This is just a template. Update the above title with your AI Studio Challenge Project name. Remove all guidance notes and example text in this template and populate this README with your own content. You can work on this README throughout AI Studio, and get feedback from your AI Studio Coach and Challenge Advisor before finalizing it.  

---

### 👥 **Team Members**

**Example:**

| Name             | GitHub Handle | Contribution                                                             |
|------------------|---------------|--------------------------------------------------------------------------|
| Dipsha Budhathoki  | @rhaeg4r | Data exploration, visualization, overall project coordination            |
| Bryan Pineda   | @BryanPineda21     | Data collection, exploratory data analysis (EDA), dataset documentation  |

---

## 🎯 **Project Highlights (Initial Draft)**

- Building a classifier to detect malicious LLM prompts, including prompt injection and jailbreak attacks.
- Using TF‑IDF and neural embeddings as feature representations for classical ML models and a feedforward neural network.
- Exploring patterns in benign vs. adversarial prompts to understand how attacks are constructed.
- Creating a lightweight guardrail-style demo to show how the classifier could intercept malicious prompts before reaching an LLM.


---

## 👩🏽‍💻 **Setup and Installation**

**Provide step-by-step instructions so someone else can run your code and reproduce your results. Depending on your setup, include:**

* How to clone the repository
* How to install dependencies
* How to set up the environment
* How to access the dataset(s)
* How to run the notebook or scripts

---

## 🏗️ **Project Overview**

**Describe:**

- This project is part of the Break Through Tech AI Studio program in collaboration with FinTech.  
The objective is to investigate security risks in LLM-powered applications by detecting malicious user prompts before they reach production systems.
- Prompt injection and jailbreak attacks can cause LLMs to leak sensitive data, override safety rules, or execute unintended instructions.  
Our team is developing a supervised machine learning classifier that uses NLP text vectorization techniques to identify these attacks reliably.
- The project spans four months, covering threat modeling, feature engineering, baseline models, neural models, and final evaluation.

---

## 📊 **Data Exploration (Initial Draft)**

### Dataset
We are using the PromptGame dataset, which contains:
- Benign prompts
- Adversarial prompts designed to test LLM security
- Multiple attack types (e.g., direct injection, jailbreak attempts, role-play attacks, encoding-based attacks)

### Format
The dataset is provided in CSV, TSV, and JSON formats.

### Planned EDA
Before modeling, we will:
- Inspect label distribution (benign vs. malicious)
- Examine text length patterns
- Identify common tokens and structures in adversarial prompts
- Check for inconsistencies or duplicate entries
- Document any preprocessing needs (e.g., cleaning, normalization)

These insights will guide feature engineering and preprocessing.


---

## 🧠 **Model Development (Initial Draft)**

### Planned Models
- Classical ML models using TF‑IDF features (e.g., Logistic Regression, SVM)
- A feedforward neural network using dense embeddings

### Planned Training Setup
- Train/validation split
- Evaluation using precision, recall, and F1 score
- Special attention to false negatives due to security implications

### Planned Feature Engineering
- TF‑IDF vectorization
- Optionally: pretrained sentence embeddings (e.g., Sentence-Transformers)

---

## 📈 **Results & Key Findings**

*To be completed once models are trained and evaluated.*


**Potential visualizations to include:**

* Confusion matrix, precision-recall curve, feature importance plot, prediction distribution, outputs from fairness or explainability tools

---

## 🚀 **Next Steps**

- Complete EDA and preprocessing pipeline
- Train baseline classical models
- Train neural network model
- Compare performance across models
- Conduct error analysis and fairness review
- Prepare final documentation and presentation


---

## 📝 **License**

Specify how your project can be used by others. Choose an appropriate license and link it here (e.g., MIT, Apache 2.0). Make sure your Challenge Advisor approves of the selected license type. 

**Example:**
This project is licensed under the MIT License.

---

## 📄 **References** (Optional but encouraged)

Cite relevant papers, articles, or resources that supported your project.

---

## 🙏 **Acknowledgements** 

We thank our Challenge Advisor, AI Studio Coach, and Break Through Tech staff for their guidance and support.
