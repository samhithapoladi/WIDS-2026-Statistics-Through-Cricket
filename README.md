# WIDS-2026-Statistics-Through-Cricket

**Is It Really Luck? Statistics Through Cricket Data**

This Winter in Data Science project is being conducted under Analytics Club and is mentored by Samhitha Poladi and Advay Mayank.

## Contents

- [About the Project](#about-the-project)
- [What You Will Learn](#what-you-will-learn)
- [Project Roadmap](#project-roadmap)
- [How the Project Works](#how-the-project-works)
- [Prerequisites](#prerequisites)
- [Setup](#setup)
- [Communication and Submissions](#communication-and-submissions)
- [WEEK 0](#week-0)
    - [Resources for Python](#resources-for-python)
    - [Resources for NumPy](#resources-for-numpy)
    - [Resources for pandas](#resources-for-pandas)
    - [Resources for Matplotlib](#resources-for-matplotlib)
    - [Optional Resources for Git](#optional-resources-for-git)
    - [Dataset](#dataset)
    - [Week 0 Task](#week-0-task)
    - [Week 0 Checklist](#week-0-checklist)
- Weeks 1 to 3 will be released week by week.

## About the Project

Is the toss really an advantage? Is home advantage real? Is a "hot streak" skill or luck?

Cricket is full of claims like these, and statistics is how we test them. In this project you will learn the core ideas of probability and statistical inference by **building the tools yourself** (simulations, hypothesis tests, bootstrap, a Bayesian update) and then using them on real, public ball-by-ball cricket data.

No prior knowledge of statistics is needed. If you can write a simple Python function and remember high-school probability, you are ready.

## What You Will Learn

By the end of this project you will be able to:

- Explain and simulate common distributions, the Law of Large Numbers and the Central Limit Theorem
- Build confidence intervals and hypothesis tests from scratch, and understand p-values, Type I/II errors and power
- Use resampling (bootstrap and permutation tests) when textbook assumptions do not hold
- Do a simple Bayesian update and compare it with the frequentist answer
- Judge honestly what a result does and does not show

## Project Roadmap

| Week | Theme | What you will do |
|---|---|---|
| 0 | Prerequisites | Python, NumPy, pandas and Matplotlib basics; load your first cricket match |
| 1 | Distributions and simulation | Simulate random variables, see the LLN and CLT happen, compare theory with real cricket data |
| 2 | Estimation and hypothesis testing | Build tests and confidence intervals from scratch, measure error rates and power, test real cricket claims |
| 3 | Resampling and Bayesian updating | Bootstrap, permutation tests and a Beta-Binomial update, then compare all the answers |
| Final | Report | Investigate one question end to end |

## How the Project Works

- Each week has a **reading and watching list** and a **coding task**. Do the tasks in Jupyter notebooks (Google Colab is fine).
- One rule for the whole project: **implement first, then verify with a library.** For example, write your own t-test, then compare it with `scipy.stats`.
- Everything is free. The only paid book is Sheldon Ross, and it is optional.
- Ask questions early. Being stuck for a long time without asking is the most common way to fall behind.
- Expect around **5 to 7 hours per week**. Week 2 is the heaviest.

## Prerequisites

- Basic Python: variables, loops, functions
- Basic probability
- No prior knowledge of statistics, NumPy, pandas or machine learning is needed. Week 0 covers the tools.

## Setup

You can work in either of two ways:

1. **Google Colab (easiest, nothing to install):** https://colab.research.google.com/
2. **Locally:** install Python 3, then

```bash
pip install numpy pandas matplotlib scipy statsmodels scikit-learn jupyter
```

and start a notebook with `jupyter notebook`.

## Communication and Submissions

- Group chat / forum: `https://chat.whatsapp.com/LsZgsSnql5BDt7lWbvq25B`
- Weekly submission: one notebook per week, shared via `<will update this later>`
- Weekly deadline: `<will update this later>`
- Questions and doubts: `<just text us lol>`

---

## Week 0

Most data science is done in Python, so you need basic fluency in Python, NumPy, pandas and Matplotlib. This week is about getting comfortable with the tools and loading your first real cricket match. Take your time here: a strong Week 0 makes the rest of the project much smoother.

### Resources for Python

- Kaggle Learn, Python (short interactive lessons, free account): https://www.kaggle.com/learn/python
- Programming with Mosh (long, beginner-friendly video): https://youtu.be/_uQrJ0TkZlc
- Official Python Tutorial (reference): https://docs.python.org/3/tutorial/

### Resources for NumPy

- NumPy Quickstart: https://numpy.org/doc/stable/user/quickstart.html

### Resources for pandas

- Kaggle Learn, Pandas (short interactive lessons): https://www.kaggle.com/learn/pandas
- 10 minutes to pandas (reference): https://pandas.pydata.org/docs/user_guide/10min.html

### Resources for Matplotlib

- Official tutorials: https://matplotlib.org/stable/tutorials/index.html
- You can also just look up the plot you need at that moment.

### Optional Resources for Git

This is not required for the project, but learning Git will be extremely useful in the future.

- Git Tutorial: https://youtu.be/NcoBAfJ6l2Q

### Practice notebooks

google collab - `<pls paste collab link here>`
github upload - [Week 0 Notebook](notebooks/Week0_Tools_and_First_Simulation.ipynb)

### Dataset

We use free ball-by-ball data from **Cricsheet**.

- Home: https://cricsheet.org/
- Downloads: https://cricsheet.org/downloads/
- File format explanation: https://cricsheet.org/format/

Please read Cricsheet's terms of use on their site before using the data. `really doesn't matter lolll`

### Week 0 Task

Download one competition (for example IPL) from the Cricsheet downloads page, then:

1. Load one match file with pandas.
2. Compute the total runs and wickets in each innings.
3. Plot runs per over for one innings.
4. Find where the toss winner and the match winner are stored in the match information.
5. Write 3 to 4 lines about anything that surprised you or confused you about the data.

**Deliverable:** one notebook with your code and plots, and your short note from step 5.

### Week 0 Checklist

By the end of the week you should be able to:

- [ ] Write a Python function and a loop without looking up the syntax
- [ ] Create a NumPy array and compute its mean and standard deviation
- [ ] Load a file into a pandas DataFrame and select rows and columns
- [ ] Make a labeled line plot and histogram with Matplotlib
- [ ] Find the toss winner and match winner for a match in the data
