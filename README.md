Senior-AI-Engineer

✨ AI-Powered Review Trend Discovery

Overview

This project delivers an agent-driven AI pipeline that analyzes Google Play Store reviews across multiple days and reveals recurring themes, complaints, and requests. Instead of treating every review as unique text, the system identifies semantically equivalent feedback and merges it into consistent topics. The result is a clean, time-based trend report that product teams can act on.

Why This Matters

User feedback is messy:

🚚 Different phrases for the same complaint

🗣 Informal language

🔁 Repeated ideas in new wording

For example:

“Delivery guy was rude”
“Delivery partner behaved badly”
“Delivery person was impolite”

All of these should belong to one topic.
Traditional topic models (like LDA) miss these relationships.
This system instead uses semantic embeddings + agent logic to group related ideas reliably.

Core Capabilities

📆 Processes reviews per day

🧩 Extracts and normalizes review meaning

🧠 Merges similar topics via embeddings

📊 Builds a Topics × Dates trend matrix

🔌 Works both offline and LLM-assisted

💸 Offline mode avoids API cost

How It Works
Daily Reviews
   ↓
Understanding Agent
   ↓
Topic Similarity + Merge
   ↓
Topic Memory
   ↓
Trend Builder
   ↓
CSV Report

Agent Roles
🧠 Review Interpreter

Summarizes each review into a short topic phrase
Example:

Input → “Delivery partner behaved badly”
Output → “rude delivery partner”

Works in:

offline mode (rules)

online mode (LLM)

🔗 Topic Merger

Converts text to embeddings

Compares similarity

Threshold ≈ 0.85 cosine similarity

Close = same topic
Far = new topic

📈 Trend Engine

Counts topic frequency per day
Fills missing cells with zero

Input Example

data/reviews.json

{
  "2024-06-01": [
    "Delivery was late and food was cold",
    "Delivery guy was rude",
    "App crashes while tracking order"
  ],
  "2024-06-02": [
    "Food was stale",
    "Delivery partner behaved badly"
  ]
}

Output Example

output/trend_report.csv

Topic	2024-06-01	2024-06-02
delivery issue	1	0
delivery partner rude	1	1
food stale	0	1
Tech Stack

⚙ Python 3.10+
📦 pandas
🧬 sentence-transformers
📊 scikit-learn
☁ Optional: OpenAI API

Installation
git clone <repository-url>
cd Senior-AI-Engineer

python3 -m venv venv
source venv/bin/activate

pip install -r requirements.txt

Run The System
python3 src/main.py


Results:

📄 CSV written to output/trend_report.csv

📺 Trend table shown in console
