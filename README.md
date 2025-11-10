
---

# 📘 **README – Project 2: AI Mood Detector**

```markdown
# 💬 AI Mood Detector

### 🎯 Project Overview
**AI Mood Detector** is an interactive Python project that uses **Natural Language Processing (NLP)** to detect emotions from text!  
Type in any sentence — and the AI will instantly tell if it’s **Positive 😊**, **Negative 😞**, or **Neutral 😐**.  

It’s a beginner-friendly introduction to **sentiment analysis**, helping you understand how chatbots and AI assistants interpret emotions in human language.

---

### 🧩 Features
- 💬 Real-time mood detection.
- 🤖 Uses **TextBlob** for sentiment analysis.
- 🔁 Continuous conversation loop (runs until user types ‘exit’).
- 🧠 Shows how AI interprets text polarity.
- 🌈 Engaging output with emojis.

---

### 💡 What You’ll Learn
- Basics of **Natural Language Processing (NLP)**.
- Working with the **TextBlob** library.
- Understanding **sentiment polarity** values.
- Building interactive Python programs with loops.

---

### 🧠 How It Works
1. The user types a sentence.  
2. TextBlob analyzes its *sentiment polarity* (ranging from -1 to +1).  
3. The AI then prints whether the mood is:
   - **Positive (😊)** → polarity > 0  
   - **Negative (😞)** → polarity < 0  
   - **Neutral (😐)** → polarity = 0  

---

### ⚙️ How to Run

```bash
# Clone this repository
git clone https://github.com/<your-username>/AI-Mood-Detector.git

# Navigate into the folder
cd AI-Mood-Detector

# Install dependencies
pip install textblob

# Run the program
python ai_mood_detector.py

