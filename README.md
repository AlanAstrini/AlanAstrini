# ♻️ E-Waste Awareness Website

This is a complete project made by a 9th grade student.  
It is a small website built in **Python (Flask)** that explains **what e-waste is, why it matters, and how to reduce it**.  
It also has a simple **quiz** to test knowledge about e-waste.  

---

## 🌍 Why E-Waste?
- E-waste means old phones, computers, TVs, and batteries.  
- If not recycled, it can pollute soil, air, and water.  
- Recycling e-waste saves valuable metals and protects the planet.  

---

## 🛠️ Features
- Home page with quick facts about e-waste.  
- Page explaining **what e-waste is**.  
- Page explaining **why it matters**.  
- Tips page with actions to **reduce e-waste**.  
- A small **quiz** to test knowledge.  

---

## 📁 Project Structure

---

## 🚀 How to Run
```bash
# 1) Create virtual environment
python -m venv .venv

# 2) Activate it
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

# 3) Install dependencies
pip install -r requirements.txt

# 4) Run the app
python app.py

# 5) Open the site
http://127.0.0.1:5000
from flask import Flask, render_template, request

app = Flask(__name__)

@app.route("/")
def home():
    return render_template("index.html")

@app.route("/what-is")
def what_is():
    return render_template("what_is.html")

@app.route("/why-it-matters")
def why_it_matters():
    return render_template("why_it_matters.html")

@app.route("/tips")
def tips():
    return render_template("tips.html")

@app.route("/quiz", methods=["GET", "POST"])
def quiz():
    score = None
    if request.method == "POST":
        answers = {
            "q1": request.form.get("q1"),
            "q2": request.form.get("q2"),
            "q3": request.form.get("q3"),
        }
        correct = {"q1": "c", "q2": "b", "q3": "a"}
        score = sum(1 for k in correct if answers.get(k) == correct[k])
    return render_template("quiz.html", score=score)

if __name__ == "__main__":
    app.run(debug=True)
flask>=3.0.0
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>E-Waste Awareness</title>
  <link rel="stylesheet" href="/static/styles.css" />
</head>
<body>
  <header>
    <h1>♻️ E-Waste Awareness</h1>
    <nav>
      <a href="/">Home</a>
      <a href="/what-is">What is E-Waste?</a>
      <a href="/why-it-matters">Why it Matters</a>
      <a href="/tips">Tips</a>
      <a href="/quiz">Quiz</a>
    </nav>
  </header>

  <main>
    {% block content %}{% endblock %}
  </main>

  <footer>
    <p>Made with ❤️ in Python & Flask — 9th grade project</p>
  </footer>
</body>
</html>
{% extends "base.html" %}
{% block content %}
<h2>Welcome!</h2>
<p>
  E-waste is one of the fastest growing waste problems in the world.
  Learn what it is and how you can make a difference.
</p>
{% endblock %}
{% extends "base.html" %}
{% block content %}
<h2>What is E-Waste?</h2>
<p>
  E-waste includes discarded electronic devices: phones, computers,
  TVs, chargers, and batteries. Some parts can be recycled if handled
  correctly.
</p>
{% endblock %}
{% extends "base.html" %}
{% block content %}
<h2>Why E-Waste Matters</h2>
<ul>
  <li>Improper disposal pollutes soil and water.</li>
  <li>Recycling saves valuable metals.</li>
  <li>Repair and reuse reduce waste.</li>
</ul>
{% endblock %}
{% extends "base.html" %}
{% block content %}
<h2>Tips to Reduce E-Waste</h2>
<ol>
  <li>Repair before replacing.</li>
  <li>Donate working devices to schools or charities.</li>
  <li>Recycle at certified e-waste collection points.</li>
  <li>Buy durable devices and use protective cases.</li>
</ol>
{% endblock %}
{% extends "base.html" %}
{% block content %}
<h2>E-Waste Quiz</h2>
<form method="POST">
  <p>1) Which of these is e-waste?</p>
  <label><input type="radio" name="q1" value="a" required> Banana peel</label><br>
  <label><input type="radio" name="q1" value="b"> Paper</label><br>
  <label><input type="radio" name="q1" value="c"> Old smartphone</label><br>

  <p>2) Why should we recycle e-waste?</p>
  <label><input type="radio" name="q2" value="a" required> For fun</label><br>
  <label><input type="radio" name="q2" value="b"> To recover materials and protect nature</label><br>
  <label><input type="radio" name="q2" value="c"> To make devices heavier</label><br>

  <p>3) What is the best first step if your phone is slow?</p>
  <label><input type="radio" name="q3" value="a" required> Restart or clear storage</label><br>
  <label><input type="radio" name="q3" value="b"> Throw it away</label><br>
  <label><input type="radio" name="q3" value="c"> Buy the newest model instantly</label><br>

  <button type="submit">Submit</button>
</form>

{% if score is not none %}
  <h3>Your Score: {{ score }}/3</h3>
{% endif %}
{% endblock %}
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
  background: #f9fafb;
  color: #111827;
}
header {
  background: #065f46;
  color: white;
  padding: 1rem;
}
nav a {
  color: white;
  margin-right: 1rem;
  text-decoration: none;
}
nav a:hover {
  text-decoration: underline;
}
main {
  padding: 2rem;
}
footer {
  background: #e5e7eb;
  padding: 1rem;
  text-align: center;
  font-size: 0.9rem;
}
button {
  background: #10b981;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 5px;
  cursor: pointer;
}
button:hover {
  background: #059669;
}

---

👉 Esse README já vem **com todos os arquivos prontos** para o site funcionar.  
Basta copiar e salvar como `README.md` no GitHub.  

Quer que eu também prepare um **.zip com todos esses arquivos** (para você só baixar e rodar)?

