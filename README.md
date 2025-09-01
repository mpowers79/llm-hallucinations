# A Methodical Approach to Reducing LLM Hallucinations in Legal Document Analysis

This repository contains the code and methodology for a project focused on systematically reducing Large Language Model (LLM) hallucinations. The project uses the CUAD (Contract Understanding Atticus Dataset) as a challenging testbed to explore different strategies for improving model factuality, specifically by minimizing false positives.

The core of this work is not just the final solution, but the iterative, analysis-driven process used to arrive at it.

## Project Overview

LLM hallucinations pose a significant risk in high-stakes domains like legal contract review. This project explores this problem by creating a difficult test environment where ~70% of questions posed to a model are unanswerable from the provided text, a scenario ripe for hallucinations.

The project documents an iterative journey:
1.  Establishing a **baseline** performance.
2.  Testing **low-scope improvements** (prompt engineering, verifiers), which proved ineffective.
3.  Implementing the industry-standard **Chain of Verification (CoV)** method, which yielded moderate gains at a high computational cost.
4.  Performing a **deep root-cause analysis** on the remaining errors.
5.  Discovering that the primary issue was **semantic misunderstanding**, not logical failure.
6.  Implementing a final, highly effective, and low-cost solution: **Legal Definition Injection**.


## Tech Stack

*   Python 3.x
*   Google Gemini API
*   Pandas
*   NumPy
*   Jupyter Notebook



## Key Results

The final "Legal Definition Injection" approach proved to be the most effective and efficient, directly addressing the root cause of the model's errors.

| Approach                 | F1-Score | Precision | Recall | LLM Calls / Question| Relative Cost Inc. |
| :----------------------- | :------- | :-------- | :----- |:----- |:----------------- |
| **Baseline**             | 0.28     | 16.8%     | 82.9%  | 1 |N/A                |
| **Simple Improvements** | 0.27 | 19.1% | 46.7% | 3.33 | 5% |
| **Chain of Verification**  | 0.36     | 40.5%     | 31.9%  |4.08 |+16%               |
| **Legal Definition Injection** | **0.47** | **46.8%** | **46.8%**| **1.95** |**+1.3%**          |

*Gemini Flash 2.5*

### Key Insight
The most significant performance increase came from diagnosing that the model's failures were due to a **knowledge gap** (not understanding specific legal terms) rather than a **logic gap**. This allowed for a simple, targeted solution to be far more effective than a complex, general-purpose reasoning framework.
