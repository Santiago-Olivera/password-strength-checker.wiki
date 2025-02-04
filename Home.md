# 📌 Password Strength Checker - Project Setup

## 🚀 Project Overview
The **Password Strength Checker** evaluates password security based on different factors:
- ✅ **Length & Complexity** – Checks if the password follows best practices (e.g., 12+ characters, mix of symbols, numbers, uppercase & lowercase).
- ✅ **Common Passwords Check** – Compares against a database of commonly used passwords.
- ✅ **Data Breach Lookup** – Uses an API like *Have I Been Pwned* to check if the password has been exposed in breaches.
- ✅ **Entropy Calculation** – Estimates the time required to brute-force the password.
- ✅ **User Feedback & Recommendations** – Suggests improvements for weak passwords.

---

## 🌱 Branching Strategy
We are following a **feature branch workflow**, which means:
1. **Each feature/task has its own branch** (e.g., `setup-streamlit`, `feature-password-strength`).
2. **Changes are committed to the feature branch** before merging into `main`.
3. **Pull Requests (PRs) are created** to merge changes into `main`.

### Example Workflow
```bash
# Create a new feature branch
 git checkout -b feature-branch-name

# Work on the feature, commit changes
 git add .
 git commit -m "Added feature X"

# Push branch to remote
 git push origin feature-branch-name

# Create a Pull Request on GitHub and merge after review
```

---

## 🛠️ Setting Up the Project
Follow these steps to get the project running locally.

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Santiago-Olivera/password-strength-checker.git
cd password-strength-checker
```

### 2️⃣ Create a Virtual Environment
This isolates dependencies to avoid conflicts.
```bash
python -m venv venv
venv\Scripts\activate  # For Windows
# source venv/bin/activate  (For Mac/Linux)
```

### 3️⃣ Install Dependencies
```bash
pip install streamlit
pip freeze > requirements.txt
```

### 4️⃣ Set Up Project Structure
Run the following to create the necessary files and folders:
```bash
mkdir src
cd src
echo. > app.py
echo. > utils.py
cd ..
echo. > .gitignore
echo. > README.md
```
Then, update `.gitignore` with:
```
venv/
__pycache__/
.env
```

### 5️⃣ Create the First Streamlit App
Edit `src/app.py` and add:
```python
import streamlit as st

st.title("🔐 Password Strength Checker")
st.write("Introduce a password to check its security.")
```

### 6️⃣ Run the Streamlit App
```bash
streamlit run src/app.py
```
Your browser should open with the basic UI. 🎉

---

## 🔄 Committing & Pushing Changes
After setting up, commit the changes and push the feature branch.
```bash
git add .
git commit -m "Setup Streamlit project"
git push origin setup-streamlit
```

Then, create a **Pull Request** to merge it into `main`. 🚀

