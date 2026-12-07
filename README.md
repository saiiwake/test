# final
**Freshman | Bioscience Student | Python Beginner**

Hello! I am Amy. I am interested in biology, animals, and learning how Python can help us understand biological data.

---

## 🐘 My First Python Data Story

### Do Larger Animals Live Longer?

### 1. My Question

I wanted to know whether animals with larger body weight tend to have longer lifespans.

### 2. My Dataset

I used a small practice dataset containing information about animal species.

The dataset contains:

- Animal name
- Body weight
- Average lifespan

📁 Dataset: [`data/animals.csv`](data/animals.csv)

### 3. Python Tools I Used

I completed the analysis in **Google Colab**.

Python packages:

- `pandas`
- `matplotlib`

Example code:

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("animals.csv")

print(df.head())
print(df["Lifespan"].mean())

plt.scatter(df["Weight"], df["Lifespan"])
plt.xlabel("Body Weight (kg)")
plt.ylabel("Lifespan (years)")
plt.title("Body Weight and Lifespan")
plt.show()
```

### 4. My Results

The scatter plot below compares players' **Opening Attempts (%)** and **Round Swing (%)** during the **BLAST.tv Austin Major 2025**.

[![Austin Major 2025 Opening Attempts vs Round Swing](images/austin_major_scatter.png)](https://saiiwake.github.io/test/)

👉 **[點擊這裡開啟互動式數據圖表網頁 (GitHub Pages)](https://saiiwake.github.io/test/)**  
*(移至圖表圓點上可查看各選手詳細數據與戰隊篩選)*

### 5. Three Pieces of Code I Can Explain

#### A. Reading the dataset

```python
df = pd.read_csv("animals.csv")
```

This command reads the CSV file and stores the table in a pandas DataFrame called `df`.

#### B. Calculating the average

```python
df["Lifespan"].mean()
```

`df["Lifespan"]` selects the Lifespan column, and `.mean()` calculates its average.

#### C. Making a scatter plot

```python
plt.scatter(df["Weight"], df["Lifespan"])
```

This places body weight on the x-axis and lifespan on the y-axis. Each point represents one animal.

### 6. How I Used Generative AI

I used generative AI as a learning assistant.

I asked AI to help me understand an error in my plotting code and to explain how `plt.scatter()` works. I checked the suggested code and modified it myself.

**Example prompt:**

> Why does my matplotlib graph not show the x-axis label?

**What I learned:**

I learned that `plt.xlabel()` must be used before `plt.show()`.

### 7. What I Learned

Through this project, I learned how to:

- Store and read data with Python
- Use a pandas DataFrame
- Select a column
- Calculate an average
- Create a scatter plot
- Explain my own Python code
- Upload my project to GitHub
- Write a project page using Markdown

---

## 📓 My Colab Notebook

The submitted notebook is available here:

[`notebook/animal_data_story.ipynb`](notebook/animal_data_story.ipynb)

Students may also add a public **Open in Colab** link here after uploading their notebook to GitHub.

---

## 🙋 About Me

I am a first-year bioscience student. This is my first Python data-analysis project.

My next goal is to learn how Python can be used to analyze biological data such as DNA and protein sequences.

---

*Introduction to Python - Final Project - 2026*
