# UoN Quant Club Quant Finance Bootcamp

A four-week, eight-session introduction to quantitative finance: foundations, Kenyan and global market data, Python, research, risk, and a final Session 8 Capstone Project. These materials support learning and reproducible analysis; they are not investment advice.

## Materials and folder structure

The Week and Session folder names below match the bootcamp materials folder.

| Programme section | Materials |
| --- | --- |
| Schedule | [Bootcamp Schedule and Timeline](<Bootcamp_Schedule_and_Timeline.pdf>) |
| Week 0 | [Week 0 reference](<Week 0/Week_0_Reference.pdf>) |
| Week 1 - Session 1: Foundations and Quant Mindset | [Session folder](<Week 1/1. Session 1 - Foundations and Quant Mindset/>) |
| Week 1 - Session 2: Market Data and Trading Mechanics | [Session folder](<Week 1/2. Session 2 - Market Data and Trading Mechanics/>) |
| Week 1 reference | [Week 1 reference](<Week 1/Week_1_Reference.pdf>) |
| Week 2 - Session 3: Programming Basics and Financial Data | [Session 3 folder](<Week 2/3. Session 3 - Programming Basics and Financial Data/>) |
| Week 2 - Session 4: Version Control and Trading Rules | [Session 4 folder](<Week 2/4. Session 4 - Version Control and Trading Rules/>) |
| Week 2 reference | [Week 2 reference](<Week 2/Week2_Reference.pdf>) |
| Week 3 - Session 5: Testable Hypotheses and Return Statistics | [Session 5 folder](<Week 3/5. Session 5 - Testable Hypotheses and Return Statistics/>) |
| Week 3 - Session 6: Backtesting Traps and Overfitting | [Session 6 folder](<Week 3/6. Session 6 - Backtesting Traps and Overfitting/>) |
| Week 3 reference | [Week 3 reference](<Week 3/Week3_Reference.pdf>) |

## Set up VS Code and Python

1. Install Python 3.10 or later and [Visual Studio Code](https://code.visualstudio.com/).
2. Install the VS Code **Python** and **Jupyter** extensions.
3. Clone the repository and open it in VS Code:

   ```bash
   git clone https://github.com/UoNQuantClub/bootcamp.git
   cd bootcamp
   code .
   ```

4. Create a virtual environment:

   ```bash
   python -m venv .venv
   ```

   In Windows PowerShell, activate it with `.\.venv\Scripts\Activate.ps1`. On macOS or Linux, use `source .venv/bin/activate`.

5. Install the packages:

   ```bash
   pip install -r requirements.txt
   ```

6. In VS Code, select the `.venv` Python interpreter and choose it as the kernel when opening a notebook.

## Session 8 Capstone Project submission

Each member submits **one final Capstone Project** for Session 8. Fork this repository, add your project under `capstone-projects/<member-name>/` in your fork, push a topic branch, and open a Pull Request targeting `UoNQuantClub/bootcamp:main`. Include a project README and the files needed to reproduce your analysis. Follow [`capstone-projects/README.md`](capstone-projects/README.md).

Only include data you have permission to share. Do not commit credentials, private member information, or other confidential data; Pull Requests and merged content in this public repository are visible to everyone.