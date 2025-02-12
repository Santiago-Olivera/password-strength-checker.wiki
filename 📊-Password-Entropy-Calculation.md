### 🔹 What is Entropy?
Entropy measures how difficult it is to brute-force a password by estimating the number of guesses needed to crack it. The higher the entropy, the stronger the password.

### 🔍 How Entropy is Calculated
```
Entropy = log2(Possible Combinations)
```
** What are the Possible Combinations?**

The number of possible passwords depends on two factors:

* ✅ **Character Set Size** - The number of unique characters that can be used.
* ✅ **Password Length** - The total number of characters in the password.

Since every character in the password can be any of the available characters in the set, the total number of possible combinations is:

`Combinations = (Character Set Size)^(Password Length)`

For example, if a password is 4 characters long and only contains lowercase letters (26 characters in the set), then:

`Combinations = 26⁴ = 456,976`

Now, to compute entropy, we take the base-2 logarithm of this value:

`Entropy = log₂(26⁴)`

Using logarithm properties:

` log₂(26⁴) = 4 × log₂(26) `

Thus, entropy can be rewritten as:

`Entropy = Password Length × log₂(Character Set Size)`

### Character set sizes :
These numbers are based on how many characters exist in each category:

| Character Type             | Count |
|--------------------------|-------|
| Lowercase (a-z)          | 26    |
| Uppercase (A-Z)          | 26    |
| Digits (0-9)             | 10    |
| Symbols (!@#$%^&*...)     | 32 (varies by keyboard) |

If a password only contains **lowercase letters**, it has 26 possible choices per character.

If it includes **lowercase + uppercase**, it has 52 choices per character.

If it includes **lowercase + uppercase + digits**, it has 62 choices per character.

### 🔹 Password Strength Based on Entropy
| Entropy Score | Strength      | Time to Crack     |
|---------------|---------------|-------------------|
| < 28 bits     | ❌ Very Weak  | Instantly breakable |
| 28-35 bits   | ⚠️ Weak       | Seconds to crack  |
| 36-59 bits   | 🔸 Moderate   | Minutes to hours  |
| 60-79 bits   | ✅ Strong     | Years to crack    |
| 80+ bits     | 💪 Very Strong | Nearly impossible |


### 🛠 Implementation Steps
1️⃣ Create a Feature Branch
```
git checkout -b feature-entropy-calculation
```
2️⃣ Implement Entropy Calculation

We added this function in src/utils.py:
```
import math
import string

def calculate_entropy(password):
    """Calculates password entropy based on its length and character diversity."""
    if not password:
        return 0, "⚠️ Password is empty."

    charset_size = 0
    if any(c.islower() for c in password):
        charset_size += 26
    if any(c.isupper() for c in password):
        charset_size += 26
    if any(c.isdigit() for c in password):
        charset_size += 10
    if any(c in string.punctuation for c in password):
        charset_size += len(string.punctuation)

    entropy = len(password) * math.log2(charset_size)

    # Provide feedback
    if entropy < 28:
        strength = "❌ Very Weak (Easy to crack)"
    elif entropy < 36:
        strength = "⚠️ Weak (Crackable in seconds)"
    elif entropy < 60:
        strength = "🔸 Moderate (Better, but still risky)"
    elif entropy < 80:
        strength = "✅ Strong (Difficult to crack)"
    else:
        strength = "💪 Very Strong (Highly secure)"

    return round(entropy, 2), strength
```

3️⃣ Testing the Feature
```
streamlit run src/app.py
```

