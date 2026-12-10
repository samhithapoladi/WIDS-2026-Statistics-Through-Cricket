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
- [Words You Will Meet](#words-you-will-meet)
- [WEEK 0](#week-0)
- [WEEK 1](#week-1)
- [WEEK 2](#week-2)
- [WEEK 3](#week-3)
- [WEEK 4](#week-4)
- [WEEK 5](#week-5)
- [Final Submission](#final-submission)
- [Master Resource List](#master-resource-list)

## About the Project

Is the toss really an advantage? Is home advantage real? Is a "hot streak" skill or luck?

Cricket is full of claims like these, and statistics is how we test them. In this project you will learn how to tell **luck** from **real effects** by simulating luck on your own computer and then using real, public ball-by-ball cricket data.

**You do not need any statistics or probability background.** We start from "what does random mean?" and build up one idea at a time. Every new idea is introduced with a cricket example and a simulation first, and the formulas come later.

## What You Will Learn

By the end of this project you will be able to:

- Explain what a random variable and a distribution are, in plain words, and simulate them in Python
- See the Law of Large Numbers and the Central Limit Theorem happen on your own screen
- Test whether a result could just be luck, using simulation (p-values) and formulas (z-test, t-test)
- Build a confidence interval (a "margin of error") using the bootstrap
- Understand false alarms, missed effects and why sample size matters
- Update a belief with data using a simple Bayesian model
- Judge honestly what a result does and does not show

## Project Roadmap

| Week | Theme | What you will do |
|---|---|---|
| 0 | Tools and a first taste of randomness | Python, NumPy, pandas and Matplotlib basics; simulate coin flips; load your first cricket match |
| 1 | Randomness and random variables | Find out what "random" means, meet random variables, watch averages settle down |
| 2 | Bell curves and averages | Meet the Binomial and Normal distributions and see the Central Limit Theorem happen |
| 3 | Is it luck? | Test claims by simulating pure luck: p-values and permutation tests |
| 4 | How sure are we? | Margins of error with the bootstrap, effect size, and the z-test and t-test as shortcuts |
| 5 | Mistakes, beliefs and your report | False alarms and power, a first taste of Bayes, then your final report |

## How the Project Works

- Each week has a **reading and watching list** and a **starter notebook** (in the `notebooks/` folder). The notebook is a skeleton: the explanations and set-up code are written for you, and you fill in the parts marked **TODO**. Each TODO has a hint, and a `check` cell tells you whether you are on track. Google Colab is fine.
- Tasks are marked **Core** (everyone does these) and **Stretch** (if you want more). Finishing all the Core tasks is a complete, successful project.
- **Intuition first, formulas second.** Whenever you see a formula, you will already have seen what it does through a simulation.
- After you code something yourself, check it against a library (for example `scipy.stats`) when the task asks you to.
- Everything is free. The only paid book is Sheldon Ross, and it is optional.
- Ask questions early. Being stuck for a long time without asking is the most common way to fall behind.
- Expect around **4 to 6 hours per week**.

## Prerequisites

- School-level maths: fractions, percentages and basic algebra
- Basic Python: variables, loops, functions (Week 0 will help you revise)
- **No probability, statistics, NumPy, pandas or machine learning knowledge is needed.**

## Setup

You can work in either of two ways:

1. **Google Colab (easiest, nothing to install):** https://colab.research.google.com/
2. **Locally:** install Python 3, then

```bash
pip install numpy pandas matplotlib scipy statsmodels jupyter
```

and start a notebook with `jupyter notebook`.

## Communication and Submissions

- Group chat: https://chat.whatsapp.com/LsZgsSnql5BDt7lWbvq25B
- Weekly submission: one notebook per week, uploaded to your GitHub repo (you can clone this one and work there).
- Weekly deadline: will be shared via WhatsApp
- Questions and doubts: text us!

## Words You Will Meet

Keep this list handy. Each word is explained in plain language, and the weeks below introduce them one at a time.

| Word | Plain meaning |
|---|---|
| **Random** | The outcome is not known in advance, like the toss |
| **Probability** | How often something happens if you repeat it many, many times |
| **Random variable** | A number that depends on chance, for example the runs scored off the next ball |
| **Distribution** | A picture (usually a histogram) of how likely each possible value is |
| **Mean (average)** | The value you would get on average if you repeated the random process many times |
| **Standard deviation** | How far values typically sit from the average (a measure of spread) |
| **Sample** | The data you actually have, such as 500 matches |
| **Hypothesis** | A claim to test, for example "the toss gives an advantage" |
| **Null hypothesis** | The boring explanation: "it is just luck, nothing is going on" |
| **p-value** | If it really were just luck, how often would we see a result at least as striking as ours? |
| **Confidence interval** | A range of plausible values for the true number, like a margin of error |
| **False alarm** | Concluding there is an effect when it was just luck |
| **Power** | The chance of noticing a real effect when there is one |
| **Prior / posterior** | What you believed before seeing data / what you believe after |

---

## Week 0

**Tools and a first taste of randomness.** Most data science is done in Python, so you need basic fluency in Python, NumPy, pandas and Matplotlib. You will also flip your first simulated coin. Take your time here: a strong Week 0 makes the rest of the project much smoother.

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

Not required, but useful in the future.

- Git Tutorial: https://youtu.be/NcoBAfJ6l2Q

### Practice notebooks

`<Add practice notebooks on Python, NumPy, pandas and Matplotlib in the "Week 0" folder and link them here.>`

### Dataset

We use free ball-by-ball data from **Cricsheet**.

- Home: https://cricsheet.org/
- Downloads: https://cricsheet.org/downloads/
- File format explanation: https://cricsheet.org/format/

Starter files for beginners: matches.csv and overs.csv uploaded. You will use two simple tables:

- `matches.csv`: one row per match (`match_id`, `date`, `season`, `venue`, `team1`, `team2`, `toss_winner`, `toss_decision`, `winner`, `first_innings_runs`, `second_innings_runs`)
- `overs.csv`: one row per over (`match_id`, `innings`, `over`, `runs`, `wickets`)

You are welcome to use the raw Cricsheet files instead if you want a challenge.

### Week 0 Tasks

Do these in the starter notebook `notebooks/Week0_Tools_and_First_Simulation.ipynb`.

**Core**

1. Write a short Python function and a loop (for example, add up the numbers 1 to 100).
2. Create a NumPy array and compute its mean and standard deviation.
3. **First simulation:** use `numpy.random` to flip a fair coin 10 times and count the heads. Run it a few times. Do you always get 5? Write one sentence about what you notice.
4. Take a first look at the data with pandas: how many matches are there, and how many were won by the team that won the toss?
5. Plot runs per over for one innings.

**Stretch**

6. Flip the coin 100 times, then 10,000 times. Is the fraction of heads closer to 0.5 each time?

**Deliverable:** one notebook with your code and plots, plus 3 to 4 lines about anything that surprised or confused you.

### Week 0 Checklist

- [ ] I can write a Python function and a loop without looking up the syntax
- [ ] I can create a NumPy array and compute its mean
- [ ] I can load a file into pandas and select rows and columns
- [ ] I can make a labeled plot with Matplotlib
- [ ] I have simulated a coin flip with NumPy

---

## Week 1

**Randomness and random variables.** This week answers "what does *random* actually mean, and how do we describe it?" You will learn by simulating, not by memorizing definitions.

Starter notebook: `notebooks/Week1_Randomness_and_Random_Variables.ipynb`

### The big ideas

- **Probability as a long-run fraction.** The chance of heads is 0.5 because over thousands of flips about half come up heads.
- **A random variable is a number that depends on chance.** Examples: the number of heads in 10 flips, the runs off the next ball, the wickets in an over.
- **A distribution shows how likely each value is.** In practice it is a histogram.
- **The mean is the long-run average, and the standard deviation tells you how spread out the values are.**
- **Law of Large Numbers:** averages settle down as you collect more data.

### Resources

- Seeing Theory (interactive and visual), start with "Basic Probability": https://seeing-theory.brown.edu/
- Khan Academy, Statistics and Probability: the sections on probability and random variables: https://www.khanacademy.org/math/statistics-probability
- StatQuest (short, friendly videos): https://www.youtube.com/@statquest
- Crash Course Statistics (light YouTube playlist, search the title)
- Sheldon Ross, *A First Course in Probability* (optional, for the theory behind the formulas)

### Week 1 Tasks

**Core**

1. **Probability is a long-run fraction.** Flip a simulated coin 10,000 times and plot the fraction of heads so far (Law of Large Numbers).
2. **Your first random variable.** Let X be the number of heads in 10 flips. Simulate it 10,000 times, plot its histogram and estimate the chance of 8 or more heads. Compare with the exact answer.
3. **A random variable from cricket.** Let Y be the runs in an over. Plot its histogram, find its mean and standard deviation, and estimate the chance of 10 or more runs.
4. **Averages settle down.** Average 5, 50, 500 and 5,000 random overs and compare with the overall average.

**Deliverable:** the notebook with all TODOs filled in and a few sentences of your own words under each question.

---

## Week 2

**Bell curves and averages.** You will meet the **Binomial** and **Normal** distributions and see the **Central Limit Theorem**: averages of many values form a bell shape, even when the values themselves do not.

Starter notebook: `notebooks/Week2_Bell_Curves_and_Averages.ipynb`

### The big ideas

- If the toss did not matter, the number of toss-winner wins in 20 matches would behave like the number of heads in 20 coin flips. That distribution is called **Binomial**.
- Many real measurements, like innings totals, form a **bell curve** (the **Normal** distribution).
- **Central Limit Theorem:** averages form a bell curve even if the original values do not, and they get less spread out as you average more values (spread of an average = spread of one value divided by the square root of the number of values).

### Resources

- Seeing Theory, "Probability Distributions" (interactive): https://seeing-theory.brown.edu/
- Khan Academy, Statistics and Probability: the sections on the binomial and normal distributions: https://www.khanacademy.org/math/statistics-probability
- StatQuest (short videos on the Normal distribution and the Central Limit Theorem): https://www.youtube.com/@statquest
- 3Blue1Brown, "But what is the Central Limit Theorem?" (visual explanation; search the title on YouTube)
- Optional: 3Blue1Brown, "Binomial distributions | Probabilities of probabilities, part 1" (search the title on YouTube)
- SciPy distributions reference (look things up as needed): https://docs.scipy.org/doc/scipy/reference/stats.html

### Week 2 Tasks

**Core**

1. Simulate the number of heads in 20 flips, 10,000 times, and compare your histogram with the exact Binomial shape.
2. Find the mean and standard deviation of your simulation and compare them with theory.
3. Overlay a Normal bell curve on the histogram of first-innings totals and check how many innings fall within one standard deviation.
4. **Central Limit Theorem:** compare histograms of averages of 1, 5, 30 and 100 overs. Then check that the spread of averages matches the theory.

**Stretch**

5. Compare wickets per over with a Poisson distribution.

**Deliverable:** the completed notebook with plain-English answers.

---

## Week 3

**Is it luck?** You will test claims by asking: "if it were only luck, how surprising would our result be?" and answer it by simulating luck on your computer. No formulas yet.

Starter notebook: `notebooks/Week3_Is_It_Luck.ipynb`

### The big ideas

- **Hypothesis and null hypothesis:** a claim ("the toss gives an advantage") versus the boring explanation ("it is just luck").
- **p-value from simulation:** simulate a world where it is only luck, many times, and see how often it produces a result as striking as the real one.
- **Permutation test:** to test whether two groups really differ, shuffle the group labels many times and see how often a difference as big as the real one appears by luck.
- **Sample size:** more data makes it easier to tell luck from a real effect.
- **Significant is not the same as important.**

### Resources

- Khan Academy, Statistics and Probability: significance tests: https://www.khanacademy.org/math/statistics-probability
- StatQuest videos on hypothesis testing and p-values: https://www.youtube.com/@statquest
- Seeing Theory, "Frequentist Inference" (interactive): https://seeing-theory.brown.edu/
- Optional: Allen Downey, "There is only one test" (the idea behind simulation-based testing): http://allendowney.blogspot.com/2011/05/there-is-only-one-test.html
- SciPy stats (reference, for checking your work): https://docs.scipy.org/doc/scipy/reference/stats.html
- Sheldon Ross, hypothesis testing chapters (optional)

### Week 3 Tasks

**Core**

1. **Does the toss matter?** Count how many matches the toss winner won. Simulate fair coin flips for the same number of matches, 10,000 times, and work out the p-value.
2. **Do two groups differ?** Compare first-innings scores before and after 2016 with a permutation test: shuffle the "era" labels and see how often luck gives a difference as big as the real one.
3. **Sample size.** Repeat the toss test with the first 20 matches, the first 100, and all matches. How does the p-value change?

**Stretch**

4. State a third hypothesis (for example, home advantage) **before** analysing, then test it. Note any caveats about the data.

**Deliverable:** the completed notebook with a plain-English interpretation of each p-value.

---

## Week 4

**How sure are we?** You will measure the uncertainty in your answers with a margin of error (the **bootstrap**), ask whether an effect is *big* as well as significant, and meet the classic **z-test** and **t-test** as shortcuts for what you simulated.

Starter notebook: `notebooks/Week4_How_Sure_Are_We.ipynb`

### The big ideas

- **Bootstrap:** resample your own data with replacement many times to see how much your answer wobbles.
- **Confidence interval:** the middle 95% of those wobbling answers, like a margin of error.
- **Effect size (Cohen's d):** how big a difference is compared with the natural spread. About 0.2 is small, 0.5 medium, 0.8 large.
- **z-test and t-test:** formulas that give nearly the same answer as your simulations.

### The formulas you will implement

- z-test for a proportion: `z = (p_hat - p0) / sqrt(p0 * (1 - p0) / n)`
- Welch's t-statistic for two groups: `t = (mean1 - mean2) / sqrt(var1 / n1 + var2 / n2)`
- Pooled standard deviation for Cohen's d: `sqrt(((n1 - 1) * s1^2 + (n2 - 1) * s2^2) / (n1 + n2 - 2))`

### Resources

- Khan Academy, Statistics and Probability: confidence intervals, z-tests and t-tests: https://www.khanacademy.org/math/statistics-probability
- StatQuest videos on confidence intervals, bootstrapping and the t-test: https://www.youtube.com/@statquest
- Seeing Theory, "Frequentist Inference" (interactive): https://seeing-theory.brown.edu/
- SciPy stats (to check your answers): https://docs.scipy.org/doc/scipy/reference/stats.html
- Sheldon Ross, estimation and hypothesis testing chapters (optional)

### Week 4 Tasks

**Core**

1. Write the bootstrap: resample the toss results with replacement 10,000 times and compute the win rate each time.
2. Turn that into a 95% confidence interval and explain it as a margin of error.
3. Build a confidence interval for the difference in first-innings scores between the two eras.
4. Implement Cohen's d and decide whether the era difference is small, medium or large.
5. Implement the z-test for the toss question and compare it with SciPy's exact answer.
6. Implement Welch's t-statistic and check it against SciPy.

**Deliverable:** the completed notebook, including a comparison of the p-values from Week 3 with the formula p-values.

---

## Week 5

**Mistakes, beliefs and your report.** You will see how tests can go wrong (**false alarms** and **misses**), update a belief with data using **Bayes**, and write your final report.

Starter notebook: `notebooks/Week5_Mistakes_Beliefs_and_Report.ipynb`

### The big ideas

- **False alarm:** calling something real when it was luck. With a 0.05 cut-off, about 5% of tests on pure-luck data raise a false alarm.
- **Power:** the chance of noticing a real effect when there is one. It grows with more data.
- **Bayesian updating:** start with a belief (the prior), add data, and end with an updated belief (the posterior).

### The formula you will implement

- Beta-Binomial update: a Beta(a, b) belief plus k wins in n matches becomes Beta(a + k, b + n - k)

### Resources

- StatQuest videos on statistical power and Bayes' theorem: https://www.youtube.com/@statquest
- 3Blue1Brown, "Bayes theorem, the geometry of changing beliefs" (search the title on YouTube)
- Seeing Theory, "Bayesian Inference" (interactive): https://seeing-theory.brown.edu/
- SciPy stats (reference): https://docs.scipy.org/doc/scipy/reference/stats.html

### Week 5 Tasks

**Core**

1. **False alarms.** Run the z-test on fake fair-coin data thousands of times and count how often it says "significant". It should be close to 5%.
2. **Power.** Repeat with an unfair coin (60% heads) for 20 to 500 flips and plot how often the test notices.
3. **Bayesian toss.** Start with a flat belief about the toss winner's win rate, update it as matches are added, and plot how the belief narrows.
4. Find the 95% credible interval and compare it with your Week 4 confidence interval.

**Stretch**

5. Repeat Task 3 with a skeptical prior (for example Beta(50, 50)) and see how much more data it takes to change that belief.

**Deliverable:** the completed notebook, and then your **final report** (see below). A report template is at the end of the Week 5 notebook.

---

## Final Submission

A short report (a notebook or a 2 to 3 page PDF) investigating **one cricket question end to end**:

1. The question and why it is interesting
2. The data you used
3. A simulation-based answer (Weeks 3 and 4: p-value and bootstrap interval) and a formula-based answer (Week 4: z-test or t-test), and whether they agree
4. Your result with its margin of error
5. Limitations: what could make your conclusion wrong?

What good looks like:

- You wrote your hypothesis before looking at the result
- You explained every number in plain English
- You separated "statistically significant" from "big enough to matter"
- You were honest about what the data cannot tell you

## Master Resource List

| Topic | Resource |
|---|---|
| Interactive intuition | Seeing Theory: https://seeing-theory.brown.edu/ |
| Core concepts and practice | Khan Academy Statistics and Probability: https://www.khanacademy.org/math/statistics-probability |
| Short explainer videos | StatQuest: https://www.youtube.com/@statquest |
| Visual explanations (CLT, Bayes) | 3Blue1Brown (YouTube) |
| Python and pandas basics | Kaggle Learn: https://www.kaggle.com/learn |
| Data | Cricsheet: https://cricsheet.org/ |
| Libraries | NumPy, pandas, Matplotlib, SciPy, statsmodels |
| Theory (optional) | Sheldon Ross, *A First Course in Probability* |

## Going Deeper (Optional)

If you finish early or want more rigor, these are good but more demanding:

- *Think Stats* (free, Python-based): https://allendowney.github.io/ThinkStats/
- *Think Bayes* (free, Python-based): https://allendowney.github.io/ThinkBayes2/
- MIT OCW 18.05 Introduction to Probability and Statistics: https://ocw.mit.edu/courses/18-05-introduction-to-probability-and-statistics-spring-2022/
- Harvard Stat 110 lectures: https://projects.iq.harvard.edu/stat110
