# Three-Class Document Classification

## Project Description
This project implements a simple document classification model to categorize news articles into three specific topics: **Technology**, **Sports**, and **Politics**. It is designed as a lightweight machine learning task avoiding deep learning or transformers.

### Dataset
* **Source:** [AG News (Hugging Face)](https://huggingface.co/datasets/fancyzhx/ag_news)
* **Filtering:** The original dataset contains 4 classes. For this task, "Business" was removed, and the remaining classes were mapped as follows:
    * `Sci/Tech` -> `Technology`
    * `Sports` -> `Sports`
    * `World` -> `Politics`

### Chosen Model
* **Algorithm:** Logistic Regression
* **Feature Extraction:** TF-IDF (Term Frequency-Inverse Document Frequency)
* **Reasoning:** Logistic Regression is efficient, interpretable, and performs exceptionally well on text classification tasks where the feature space (vocabulary) is large but sparse.

## Setup Instructions

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/dongayanaka/ag-news-classification](https://github.com/dongayanaka/ag-news-classification)
    cd ag-news-classification
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Run the Notebook:**
    ```bash
    jupyter notebook notebook.ipynb
    ```

## Results Summary
* **Final Accuracy:** ~92-94% (Typical range for this subset)
* **Key Observations:** * The model distinguishes "Sports" very well due to unique vocabulary (score, team, win).
    * There is slight confusion between "Technology" and "Politics" when articles discuss tech policy or international cyber relations.
