## 🛠 Feature Overview
This feature warns users if their password has been leaked in data breaches. We use the Have I Been Pwned (HIBP) API to verify password security.

## 🚀 How It Works
* The password’s SHA-1 hash is calculated.
* The first 5 characters of the hash are sent to the HIBP API (ensuring privacy).
* The API returns a list of matching password hashes.
* If the password is found, the app warns the user and provides the number of times it has been exposed.

1️⃣ Create a Feature Branch
```
git checkout -b feature-breach-check
```
2️⃣ Implement the Functionality

We added this function in src/utils.py:
```
import hashlib
import requests

def check_password_breach(password):
    """Checks if the password has been exposed in data breaches using Have I Been Pwned API."""
    sha1_hash = hashlib.sha1(password.encode()).hexdigest().upper()
    prefix, suffix = sha1_hash[:5], sha1_hash[5:]

    url = f"https://api.pwnedpasswords.com/range/{prefix}"
    response = requests.get(url)

    if response.status_code != 200:
        return "Error: Could not check password breach status."

    hashes = (line.split(':') for line in response.text.splitlines())
    for h, count in hashes:
        if h == suffix:
            return f"⚠️ Your password has been leaked **{count} times**! Consider using a different one."

    return "✅ Your password has not been found in breaches."
```
3️⃣ Integrate into the App

In src/app.py, we call check_password_breach() when a user enters a password:
```
breach_message = check_password_breach(password)
if "leaked" in breach_message:
    st.error(breach_message)
else:
    st.success(breach_message)
```
4️⃣ Testing the Feature

Try entering "password123" and see if it gets flagged:
```
streamlit run src/app.py
```
