# Classroom activity: “Data is the Fuel for AI – But How Do We Use It?”

### **Classroom Laboratory Exercise: Understanding AI Data Types**

#### **Lab Theme:** _“Data is the Fuel for AI – But How Do We Use It?”_

---

## **🚀 Part 1: Lab Setup & Submission Guidelines**

### **🔹 Step 1.1: Create a New Jupyter/Colab Notebook**

1. **Open Google Colab**: [Google ColabLinks to an external site.](https://colab.research.google.com/)
2. **Sign in** with your Google account if prompted.
3. **Create a New Notebook**
4. **Save the File:**
    - Rename it as:
        
        CopyEdit
        
        `L02_Your_Name_ITAI_2377.ipynb`
        
    - Replace `"Your_Name"` with your **full name** (e.g., `L02_John_Doe_ITAI_2377.ipynb`).
    - Ensure the file name is **correct before submitting**.

---

## **📂 Part 2: Accessing the Dataset**

Before working with AI models, you must retrieve the required datasets.

### **🔹 Option 1: Open the Notebook from GitHub**

If you prefer, you can open the dataset directly from GitHub in Google Colab:

1. Click on **`File` > `Open notebook`**.
2. Select the **`GitHub`** tab.
3. Enter the repository URL or your GitHub username and repository name:
    
    bash
    
    CopyEdit
    
    `patitimoner/itai2377-datasets`
    
4. Select the appropriate notebook file to open.

### **🔹 Option 2: Clone the Entire Repository in Colab**

If you need access to all dataset files, clone the entire repository:

python

CopyEdit

`!git clone https://github.com/patitimoner/itai2377-datasets.git %cd itai2377-datasets !ls`

👉 **Conceptual Question:**

- Why is it beneficial to use a shared dataset repository rather than each student downloading datasets manually?

---

## **📊 Part 3: Understanding Structured Data (Tabular Data)**

Structured data is widely used in finance, healthcare, and recommendation systems.

### **🔹 Step 3.1: Load the Customer Dataset**

💡 _Hint: Use Pandas to load `customer_data.csv` from GitHub (if cloned) or use the direct link from the UCI Repository._

python

CopyEdit

`import pandas as pd # Load structured dataset df = pd.read_csv("data/structured/customer_data.csv") # Display first few rows df.head()`

👉 **Conceptual Question:**

- If an AI system were built to predict customer purchases, what kind of patterns would it need to detect?

---

## **🖼️ Part 4: Understanding Image Data (Computer Vision)**

Unlike structured or text data, image data requires different processing.

💡 **DO NOT use GitHub for CIFAR-10!** Load it **directly from TensorFlow/Keras or PyTorch**.

### **🔹 Option 1: Load CIFAR-10 Using TensorFlow/Keras**

python

CopyEdit

`from tensorflow.keras.datasets import cifar10 # Load CIFAR-10 dataset (x_train, y_train), (x_test, y_test) = cifar10.load_data() # Select only 10 images per class # ✨ TIP: How can you filter specific images based on class labels?`

### **🔹 Option 2: Load CIFAR-10 Using PyTorch (TorchVision)**

python

CopyEdit

`import torchvision import torchvision.transforms as transforms # Load CIFAR-10 dataset from TorchVision dataset = torchvision.datasets.CIFAR10(root="./data", train=True, download=True, transform=transforms.ToTensor()) # Extract a subset of 10 images per class # ✨ TIP: What function in PyTorch DataLoader allows sampling specific indices?`

👉 **Conceptual Question:**

- Why does AI need millions of images to accurately classify objects, while humans can recognize patterns with just a few examples?

---

## **📝 Part 5: Understanding Text Data (Natural Language Processing)**

Text is challenging because it carries **context and ambiguity**.

### **🔹 Step 5.1: Read a Sample Text File**

💡 _Hint: Open and analyze a sample BBC News article from GitHub (`data/text/bbc_news/`) or Kaggle alternative._

python

CopyEdit

`# Load and display a sample news article # ✨ TIP: What Python function allows you to read a file?`

👉 **Conceptual Question:**

- Why do AI models struggle to understand sarcasm and context in text processing?

---

## **🧠 Discussion Questions (Answer in Markdown Cells)**

1. How does AI process **structured, image, and text data** differently?
2. What real-world AI applications **combine multiple types of data** (structured, image, text)?
3. Imagine you're building an AI **personal assistant**. What type of data would it need?

---

## **📌 What happens when you are done!**

## **Your notebook must be structured properly**:

1. - **Markdown cells** for explanations & questions
    - **Code cells** for implementations
    - **Each task in a separate cell**
2. **Save your file as**:
    
    CopyEdit
    
    `L02_Your_Name_ITAI_2377.ipynb`
    

---

## **💡 Takeaway: AI Needs the Right Data**

AI is only as good as the **data** it is trained on. Structured, image, and text data each require different approaches. Understanding these fundamentals is essential for building AI systems that can **see, read, and analyze** the world around them. 🚀

**Open Question. Do I need to submit classroom activity for grading?**

No, you don't need to. Graded assignments are separate and have due dates.