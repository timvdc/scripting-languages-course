# Scripting Languages (KU Leuven, 2026-2027)

> **Note (last updated: 27 December 2026, 20:32).** This page aims to provide a full course archive because of the
> Toledo outage. It has been reconstructed and is complete to the best of my ability. There may be
> small, non-essential differences between the original Toledo course and this page. Toledo remains
> authoritative.

Course materials for *Scripting Languages* (H0P66A / G0W95B), Tim Van de Cruys: slides, notebooks,
solutions, project description and exam information. Announcements and submissions are on Toledo.

- [Lecture slides](#lecture-slides)
- [Practical sessions](#practical-sessions)
- [Lecture code-along notebooks](#lecture-code-along-notebooks)
- [Assignments](#assignments)
- [Solutions](#solutions)
- [Project (6 ECTS)](project/README.md): description, evaluation criteria and datasets. The deadline is currently unchanged: Tuesday 12 January 2027, 23:59, submitted via Toledo (when it is back online)
- [Exam information](exam/README.md)

## How to use these notebooks

- **Google Colab:** click the Colab link next to a notebook. The notebook opens read-only,
  so first choose **File > Save a copy in Drive**; otherwise your work is lost when you close the tab.
- **Jupyter on your own computer:** open the notebook on GitHub and use the download button
  (top right of the file view), then open the `.ipynb` file in Jupyter.

The solutions of all practical sessions are in the `solutions` folder.

## Lecture slides

| Lecture | Date | Slides |
|---|---|---|
| 1 | 23 Sep 2026 | [Introduction](slides/scripting_lecture1_2026.pdf) |
| 2 | 30 Sep 2026 | [Values, variables, strings, and lists](slides/scripting_lecture2_2026.pdf) |
| 3 | 7 Oct 2026 | [Conditions and repetition](slides/scripting_lecture3_2026.pdf) |
| 4 | 14 Oct 2026 | [Functions, dictionaries, tuples](slides/scripting_lecture4_2026.pdf) |
| 5 | 21 Oct 2026 | [Files, paths & modules](slides/scripting_lecture5_2026.pdf) |
| 6 | 28 Oct 2026 | [Object-oriented programming](slides/scripting_lecture6_2026.pdf) |
| 7 | 4 Nov 2026 | [Text processing, errors & exceptions](slides/scripting_lecture7_2026.pdf) |
| 8 | 18 Nov 2026 | [Regular expressions](slides/scripting_lecture8_2026.pdf) |
| 9 | 25 Nov 2026 | [Tabular data with pandas (part 1)](slides/scripting_lecture9_2026.pdf) |
| 10 | 2 Dec 2026 | [Tabular data with pandas (part 2)](slides/scripting_lecture10_2026.pdf) |
| 11 | 9 Dec 2026 | [Collecting data](slides/scripting_lecture11_2026.pdf) |
| 12 | 16 Dec 2026 | [Applications and wrap-up](slides/scripting_lecture12_2026.pdf) |

Reference book: [Python for Everybody](https://www.py4e.com/book) by Charles Severance, free to download.

## Practical sessions

| Session | Date | Notebook | Colab |
|---|---|---|---|
| 1 | 30 Sep 2026 | [practical 1](practicals/scripting_practical1_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/practicals/scripting_practical1_2627.ipynb) |
| 2 | 7 Oct 2026 | [practical 2](practicals/scripting_practical2_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/practicals/scripting_practical2_2627.ipynb) |
| 3 | 14 Oct 2026 | [practical 3](practicals/scripting_practical3_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/practicals/scripting_practical3_2627.ipynb) |
| 4 | 21 Oct 2026 | [practical 4](practicals/scripting_practical4_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/practicals/scripting_practical4_2627.ipynb) |
| 5 | 28 Oct 2026 | [practical 5](practicals/scripting_practical5_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/practicals/scripting_practical5_2627.ipynb) |
| 6 | 4 Nov 2026 | [practical 6](practicals/scripting_practical6_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/practicals/scripting_practical6_2627.ipynb) |
| 7 | 18 Nov 2026 | [practical 7](practicals/scripting_practical7_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/practicals/scripting_practical7_2627.ipynb) |
| 8 | 25 Nov 2026 | [practical 8](practicals/scripting_practical8_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/practicals/scripting_practical8_2627.ipynb) |
| 9 | 2 Dec 2026 | [practical 9](practicals/scripting_practical9_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/practicals/scripting_practical9_2627.ipynb) |
| 10 | 9 Dec 2026 | [practical 10](practicals/scripting_practical10_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/practicals/scripting_practical10_2627.ipynb) |
| 11 | 16 Dec 2026 | [practical 11](practicals/scripting_practical11_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/practicals/scripting_practical11_2627.ipynb) |
| review | exam rehearsal | [review exercises](practicals/scripting_review_exercises_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/practicals/scripting_review_exercises_2627.ipynb) |

## Lecture code-along notebooks

The code examples of each lecture, to run yourself during or after class.

| Lecture | Date | Notebook | Colab |
|---|---|---|---|
| 2 | 30 Sep 2026 | [lecture 2](lecture_notebooks/scripting_lecture2_code_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/lecture_notebooks/scripting_lecture2_code_2627.ipynb) |
| 3 | 7 Oct 2026 | [lecture 3](lecture_notebooks/scripting_lecture3_code_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/lecture_notebooks/scripting_lecture3_code_2627.ipynb) |
| 4 | 14 Oct 2026 | [lecture 4](lecture_notebooks/scripting_lecture4_code_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/lecture_notebooks/scripting_lecture4_code_2627.ipynb) |
| 5 | 21 Oct 2026 | [lecture 5](lecture_notebooks/scripting_lecture5_code_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/lecture_notebooks/scripting_lecture5_code_2627.ipynb) |
| 6 | 28 Oct 2026 | [lecture 6](lecture_notebooks/scripting_lecture6_code_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/lecture_notebooks/scripting_lecture6_code_2627.ipynb) |
| 7 | 4 Nov 2026 | [lecture 7](lecture_notebooks/scripting_lecture7_code_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/lecture_notebooks/scripting_lecture7_code_2627.ipynb) |
| 8 | 18 Nov 2026 | [lecture 8](lecture_notebooks/scripting_lecture8_code_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/lecture_notebooks/scripting_lecture8_code_2627.ipynb) |
| 9 | 25 Nov 2026 | [lecture 9](lecture_notebooks/scripting_lecture9_code_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/lecture_notebooks/scripting_lecture9_code_2627.ipynb) |
| 10 | 2 Dec 2026 | [lecture 10](lecture_notebooks/scripting_lecture10_code_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/lecture_notebooks/scripting_lecture10_code_2627.ipynb) |
| 11 | 9 Dec 2026 | [lecture 11](lecture_notebooks/scripting_lecture11_code_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/lecture_notebooks/scripting_lecture11_code_2627.ipynb) |
| 12 | 16 Dec 2026 | [lecture 12](lecture_notebooks/scripting_lecture12_code_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/lecture_notebooks/scripting_lecture12_code_2627.ipynb) |

## Assignments

Optional, not graded. The deadline has passed; the model solution is in the table below under [Solutions](#solutions).

| Assignment | Deadline | Notebook | Colab |
|---|---|---|---|
| 1 | 5 Nov 2026 | [assignment 1](assignments/scripting_assignment1_2627.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/assignments/scripting_assignment1_2627.ipynb) |

## Solutions

| Session | Notebook | Colab |
|---|---|---|
| 1 | [practical 1 solutions](solutions/scripting_practical1_2627_solutions.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/solutions/scripting_practical1_2627_solutions.ipynb) |
| 2 | [practical 2 solutions](solutions/scripting_practical2_2627_solutions.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/solutions/scripting_practical2_2627_solutions.ipynb) |
| 3 | [practical 3 solutions](solutions/scripting_practical3_2627_solutions.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/solutions/scripting_practical3_2627_solutions.ipynb) |
| 4 | [practical 4 solutions](solutions/scripting_practical4_2627_solutions.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/solutions/scripting_practical4_2627_solutions.ipynb) |
| 5 | [practical 5 solutions](solutions/scripting_practical5_2627_solutions.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/solutions/scripting_practical5_2627_solutions.ipynb) |
| 6 | [practical 6 solutions](solutions/scripting_practical6_2627_solutions.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/solutions/scripting_practical6_2627_solutions.ipynb) |
| 7 | [practical 7 solutions](solutions/scripting_practical7_2627_solutions.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/solutions/scripting_practical7_2627_solutions.ipynb) |
| 8 | [practical 8 solutions](solutions/scripting_practical8_2627_solutions.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/solutions/scripting_practical8_2627_solutions.ipynb) |
| 9 | [practical 9 solutions](solutions/scripting_practical9_2627_solutions.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/solutions/scripting_practical9_2627_solutions.ipynb) |
| 10 | [practical 10 solutions](solutions/scripting_practical10_2627_solutions.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/solutions/scripting_practical10_2627_solutions.ipynb) |
| 11 | [practical 11 solutions](solutions/scripting_practical11_2627_solutions.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/solutions/scripting_practical11_2627_solutions.ipynb) |
| review | [review exercises solutions](solutions/scripting_review_exercises_2627_solutions.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/solutions/scripting_review_exercises_2627_solutions.ipynb) |
| assignment 1 | [assignment 1 solutions](solutions/scripting_assignment1_2627_solutions.ipynb) | [open in Colab](https://colab.research.google.com/github/timvdc/scripting-languages-course/blob/main/solutions/scripting_assignment1_2627_solutions.ipynb) |
