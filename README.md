# UoN Quant Club Quant Finance Bootcamp

A four-week, eight-session introduction to quantitative finance that connects mathematical and statistical ideas with practical market-data analysis, Python, research, and portfolio risk. The materials focus on learning and reproducible analysis; they are not investment advice.

This repository includes learning files for Sessions 1-5, the programme schedule, and week reference guides. The schedule and references also describe the later sessions.

## Sessions

| Session | Topic | Materials |
| --- | --- | --- |
| 1 | Foundations of Quant Finance | [Session 1](<Session 1/>) and Week 1 reference |
| 2 | Trading and Market Data | [Session 2](<Session 2/>) and Week 1 reference |
| 3 | Programming Basics and Financial Data | [Session 3 notebook](<Session 3/Week_2_-_Session_3_Programming_Basics_and_Working_with_Financial_Data.ipynb>) |
| 4 | Version Control and a Simple Trading Rule | [Session 4 materials](<Session 4/>) |
| 5 | Research and Statistics | [Session 5 materials](<Session 5/>) |
| 6 | Research: Trend Following vs. Mean Reversion | Week 3 reference |
| 7 | Risk: Volatility, Drawdown, and Risk vs. Return | [Bootcamp schedule](<UON-QFC_Bootcamp_Schedule_and_Timeline (2).pdf>) |
| 8 | Portfolio Construction and Capstone Showcase | [Bootcamp schedule](<UON-QFC_Bootcamp_Schedule_and_Timeline (2).pdf>) |

## Set up VS Code and Python

1. Install Python 3.10 or later and [Visual Studio Code](https://code.visualstudio.com/).
2. Install the VS Code **Python** and **Jupyter** extensions.
3. Clone the repository and open it in VS Code:

   ```bash
   git clone https://github.com/UoNQuantClub/bootcamp.git
   cd bootcamp
   code .
   ```

4. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   On Windows PowerShell, activate it with `.\.venv\Scripts\Activate.ps1`. On macOS or Linux, use `source .venv/bin/activate`.

5. Install the bootcamp packages:

   ```bash
   pip install -r requirements.txt
   ```

6. In VS Code, choose the `.venv` Python interpreter. Open a notebook and select that environment as its kernel.

## Session 8 Capstone Project submission

Each member submits **one final Capstone Project** for Session 8. Fork this repository, add your project under `capstone-projects/<member-name>/` in your fork, push a topic branch, and open a Pull Request targeting `UoNQuantClub/bootcamp:main`. Use a short lowercase member-name folder, include a project README and the files needed to reproduce your analysis, and follow [`capstone-projects/README.md`](capstone-projects/README.md).

Only include data you have permission to share. Do not commit credentials, private member information, or other confidential data; Pull Requests and merged content in this public repository are visible to everyone.