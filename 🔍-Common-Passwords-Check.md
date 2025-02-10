## 🛠 Feature Overview
Weak passwords are a major security risk. This feature warns users when they enter a password that is commonly used.

## 🚀 How It Works
We maintain a list of commonly used passwords.

If the user enters one, the app displays a warning to choose a stronger password.

1️⃣ Create a Feature Branch
```
git checkout -b feature-common-passwords
```
2️⃣ Implement the Functionality

We added a function in src/utils.py:

```
def is_common_password(password):
    """Checks if the password is in a common passwords list."""
    common_passwords = { "123456", "password", "qwerty", "12345", "password1", "letmein", "admin", "sunshine", ... }
    return password in common_passwords
```
3️⃣ Integrate into the App

In src/app.py, we call is_common_password() when a user inputs a password:
```
if is_common_password(password):
    st.error("🚨 Your password is **too common**! Choose a more secure password.")
```
4️⃣ Testing the Feature

Run the app and try entering "password", "123456"... to see if it gets flagged:
```
streamlit run src/app.py
```
5️⃣ Commit, Push & Merge
After verifying everything, we committed and pushed the feature, then merged it into main.
```
git add .
git commit -m "Added common password check"
git push origin feature-common-passwords

```