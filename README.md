# Decision Tree Classification Lab

This project demonstrates a **basic implementation of a Decision Tree classifier** using Python and `scikit-learn`. It focuses on training a model from categorical data, visualizing the trained decision tree, and making predictions on new input data.

The lab is designed for **learning and experimentation**, particularly for students studying **Machine Learning, Data Science, or Artificial Intelligence**.

---

## 📌 Project Overview

The script:

* Loads a small tab-separated dataset (`tennis.txt`)
* Converts categorical features into numerical values
* Trains a **Decision Tree Classifier** using **entropy** as the splitting criterion
* Visualizes the trained decision tree and exports it as a **PDF**
* Runs a prediction on a sample test vector

This project is adapted from a Google Colab notebook and saved as a standalone Python script for local execution.

---

## 🧠 Concepts Covered

* Decision Trees
* Entropy and Information Gain
* Categorical data encoding
* Model training and prediction
* Model visualization using Graphviz

---

## 🛠️ Technologies Used

* **Python 3**
* **Pandas** – data handling
* **NumPy** – numerical operations
* **scikit-learn** – Decision Tree implementation
* **pydotplus** – tree visualization
* **Graphviz** – rendering decision tree diagrams

---

## 📂 Project Structure

```
.
├── decision_tree_lab.py      # Main script
├── tennis.txt                # Dataset (tab-separated)
├── tennis.pdf                # Generated decision tree visualization
└── README.md                 # Project documentation
```

---

## 📊 Dataset Description

The dataset (`tennis.txt`) represents weather conditions and whether a game of tennis should be played.

Each row consists of:

1. Outlook
2. Temperature
3. Humidity
4. Wind
5. Play Tennis (Label)

All values are categorical and are automatically encoded before training.

---

## ⚙️ How It Works

### 1. Data Vectorization

Categorical values are converted into numeric codes using Pandas `Categorical` encoding.

### 2. Model Training

A Decision Tree Classifier is trained using:

* **Criterion:** Entropy

### 3. Tree Visualization

The trained model is exported to Graphviz format and saved as a **PDF** (`tennis.pdf`).

### 4. Prediction

A test vector representing weather conditions is passed to the model to predict whether tennis can be played.

---

## ▶️ How to Run the Project

You can run this project **either locally** or **directly in Google Colab**.

---

### 🟡 Option 1: Run Using Google Colab (.ipynb)

This project was originally developed in **Google Colab**, and you can run it easily without any local setup.

**Steps:**

1. Open the `.ipynb` file in **Google Colab**.
2. **Upload the dataset file (`tennis.txt`) first**:

   * In Colab, click the **Files** panel (📁)
   * Upload `tennis.txt` to the session storage
3. Ensure the dataset path matches the notebook code (e.g. `/content/tennis.txt`).
4. Run all cells in order.

After execution:

* The decision tree will be generated
* A `tennis.pdf` file will be created in the Colab environment
* The prediction result will be printed below the final cell

> ⚠️ Remember: Colab sessions reset, so re-upload the dataset if the session restarts.

---

### 🟢 Option 2: Run Locally (Python Script)

### Prerequisites

Ensure you have Python installed, then install the required libraries:

```bash
pip install pandas numpy scikit-learn pydotplus graphviz
```

> ⚠️ Make sure **Graphviz** is installed and added to your system PATH.

### Run the Script

```bash
python decision_tree_lab.py
```

After execution:

* A `tennis.pdf` file will be generated showing the decision tree
* A prediction result will be printed in the terminal

---

## 🧪 Example Test Case

```python
testVec = [0, 0, 1, 1]
```

This represents:

* Sunny outlook
* Low temperature
* High humidity
* Strong wind

The model predicts whether tennis should be played under these conditions.

---

## 📜 License

This project is intended for **educational use**. Feel free to modify and expand it for learning or portfolio purposes.

---

## ✍️ Author

Created as part of AI & Machine learning lab for Huawei ICT Competition 2025-2026.
