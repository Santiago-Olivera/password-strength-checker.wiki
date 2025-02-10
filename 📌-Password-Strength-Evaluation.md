## 🛠 Feature Overview
The Password Strength Evaluation feature checks if a password follows security best practices. It evaluates:
* ✅ Length – Minimum 12 characters.
* ✅ Uppercase & Lowercase Letters – To increase complexity.
* ✅ Numbers – At least one digit.
* ✅ Special Characters – Symbols like !@#$%^&*().

The app provides a strength score (0 to 5) and feedback to help users create stronger passwords.

## 🚀 Implementation Steps
1️⃣ Create a Feature Branch
As per our branching strategy, we created a new feature branch for this functionality:


```
git checkout -b feature-password-strength
```
2️⃣ Implement the Password Strength Function
We added a function in src/utils.py to check for length, uppercase, lowercase, numbers, and special characters:

```
import re

def evaluate_password(password):
    """Evaluates password strength based on security criteria."""
    criteria = {
        "length": len(password) >= 12,
        "uppercase": bool(re.search(r"[A-Z]", password)),
        "lowercase": bool(re.search(r"[a-z]", password)),
        "numbers": bool(re.search(r"\d", password)),
        "special_chars": bool(re.search(r"[!@#$%^&*(),.?\":{}|<>]", password))
    }
    
    score = sum(criteria.values())  # Count how many criteria the password meets
    return score, criteria

```
3️⃣ Integrate into the Streamlit App
We modified src/app.py to call evaluate_password() when a user inputs a password:
```
import streamlit as st
from utils import evaluate_password

st.title("🔐 Password Strength Checker")
st.write("Enter a password to evaluate its security.")

password = st.text_input("🔑 Enter your password:", type="password")

if password:
    score, criteria = evaluate_password(password)
    
    st.subheader("Password Strength Evaluation")
    st.write(f"✅ Strength Score: **{score}/5**")

    st.write("🔍 **Criteria Breakdown:**")
    for key, value in criteria.items():
        st.write(f"- {'✅' if value else '❌'} {key.replace('_', ' ').capitalize()}")

    if score < 3:
        st.warning("⚠️ Your password is weak! Consider using more characters, numbers, and special symbols.")
    elif score < 5:
        st.info("ℹ️ Your password is decent but could be stronger.")
    else:
        st.success("🎉 Your password is strong!")

```

4️⃣ Test the Feature
To test the feature, run:
```
streamlit run src/app.py

```