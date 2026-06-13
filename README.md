# Python-Roadmap

This repository will be dedicated to document my progress in learning the skills required for a software engineer. I asked Claude, "If you were a person who wanted to land a software engineering or any tech related job at Anthropic, where would you start and what would you learn?". Claude made me a week by week roadmap that in reality, I will probably get done faster. Below is the week-by-week plan. I will push all snippets of code and take the required notes. 

# Phase 1: Foundations — 12-Week Study Plan

A book-based roadmap covering Python, math fundamentals, data structures & algorithms, and CS basics — step one toward a software engineering role in AI/ML.

~15 hrs/week (2 hrs weekdays, 2–3 hrs weekends).

---

### Week 1 — Python Basics
*Think Python, 2nd Ed. (free), ch. 1–12*
Setup, variables, functions, conditionals/recursion, strings, lists/dicts/tuples. Write small programs daily (FizzBuzz, calculator, recursive Fibonacci), learn pytest basics, push to GitHub.
**Milestone:** Write clean Python, run tests, use Git.

### Week 2 — Python Intermediate
*Think Python, ch. 14–19*
Files & exceptions, OOP & inheritance, async basics, generators, type hints + mypy, `dataclasses`/`pydantic`. Build a CLI tool with tests. Read a file from the PyTorch/HuggingFace repo.
**Milestone:** Comfortable with OOP, type hints, async, generators.

### Week 3 — Linear Algebra
*Immersive Linear Algebra (free, interactive)*
Vectors, matrices, determinants, dot product/similarity, eigenvalues & PCA intuition. Implement matrix multiply & Gaussian elimination from scratch, then learn NumPy.
**Milestone:** Reason geometrically about matrices; implement ops by hand.

### Week 4 — Calculus & Probability
*Calculus Made Easy (free) + Think Stats (free)*
Derivatives, gradients, chain rule, distributions, Bayes theorem, MLE, entropy/cross-entropy/KL divergence. Derive backprop by hand on a 2-layer network; implement gradient descent.
**Milestone:** Compute gradients by hand; explain cross-entropy loss.

### Week 5 — Data Structures
Arrays, linked lists, stacks/queues, BSTs, hash maps, heaps, graphs (BFS/DFS/topo sort), sorting algorithms. ~40 Neetcode problems across categories.
**Milestone:** LeetCode mediums feel solvable; Big O is intuitive.

### Week 6 — Algorithms
Two pointers, sliding window, binary search, recursion, dynamic programming (memoization → tabulation, knapsack, edit distance, LIS), backtracking. End with a timed 3-problem mock.
**Milestone:** Recognize patterns; solve medium DP confidently.

### Week 7 — Git & Linux
*Pro Git (free) + The Missing Semester (free)*
Shell tools (grep/find/sed/awk/pipes), Vim basics, Git branching/rebasing/cherry-picking, a real open-source PR, debugging/profiling, SSH keys.
**Milestone:** Fluent in terminal + Git; can write bash scripts.

### Week 8 — Python Internals
*Fluent Python*
Data model, decorators (`@retry`, `@cache`), descriptors/metaclasses, concurrency (asyncio/threads/GIL), profiling & optimization. Read and summarize a `torch/nn` source file.
**Milestone:** Understand Python internals; reason about performance.

### Week 9 — DSA Sprint
Target your 3 weakest areas from weeks 5–6. Dijkstra, union-find, tries, interval/string DP, bit manipulation. Two timed mock interviews.
**Milestone:** Mediums solved consistently under 30 min.

### Week 10 — Systems Fundamentals
*Designing Data-Intensive Applications, ch. 1*
OS basics (processes/memory), networking (TCP/IP/HTTP/DNS — build a tiny HTTP server), databases & SQL, LRU cache from scratch, CAP theorem. Design a URL shortener on paper.
**Milestone:** Explain the internet end-to-end; basic system design.

### Week 11 — Integration Project
Build one polished project combining Python, OOP, data structures, and a real API: tested (>80% coverage), type-checked (mypy strict), profiled/optimized, with a strong README. Push to GitHub.
**Milestone:** A portfolio-ready project.

### Week 12 — Review & Phase 2 Prep
Self-assess all Phase 1 skills, deep-dive your two weakest areas. Preview Phase 2 by reading Karpathy's "micrograd" source and the PyTorch 60-min blitz docs. Final mock interview (3 coding + 1 system design).
**Milestone:** Phase 1 complete — ready for ML fundamentals.

---

### Core Resources
- [Think Python](https://greenteapress.com/thinkpython2) · [Immersive Linear Algebra](https://immersivemath.com) · [Calculus Made Easy](https://www.gutenberg.org/ebooks/33283) · [Think Stats](https://greenteapress.com/thinkstats2) — all free
- [Pro Git](https://git-scm.com/book) · [The Missing Semester](https://missing.csail.mit.edu) — free
- *Fluent Python* (Ramalho) · *Designing Data-Intensive Applications* (Kleppmann) — paid
- [Neetcode.io](https://neetcode.io) for DSA practice
