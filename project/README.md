# Scripting Languages 2026-2027: project (6 ECTS)

## The project

The project is part of the course for students taking the 6 ECTS version (G0W95B). It counts
for one third of the final grade; the exam counts for two thirds. Students taking the 4 ECTS
version (H0P66A) do not make a project.

You choose one of three options:

1. An exploratory analysis of the word-rating datasets of the Center for Reading Research
   (Ghent University), available in the folder [data](data) (see [Datasets](#datasets) below).
   Use at least two of the datasets.
2. An exploratory analysis of a dataset of your own: data related to your research or your
   field of interest, an existing dataset, or data you collect yourself (for instance through a
   web API or by scraping).
3. An application of the programming techniques of the course to a research question of your
   own (for instance building and analysing your own corpus).

Whatever the option, the goal is the same: show that you can independently apply the
programming techniques of the course to data, in a notebook that someone else can read and
understand.

## Submission

One submission, by **Tuesday 12 January 2027, 23:59**, on Toledo: a Jupyter
notebook (`.ipynb`), run from top to bottom with the outputs included, plus the data or a link
to it. Use text cells and comments to explain what your code does and why. The notebook starts
with a short statement on your use of AI tools (see below).

The deadline is currently unchanged by the Toledo outage. Submit via Toledo when it is back online.

There is no intermediate deadline.

A project that is not handed in gives the score NA for the course.

## Evaluation criteria

The notebook is evaluated by reading it, with the outputs it contains. Total: 20 points, over
five aspects:

1. **Goal and data (2 points).** Is the goal of the project stated, and is the dataset described:
   where it comes from, what it contains, what it does not contain?
2. **Data preparation (3 points).** Is the data read in, cleaned and transformed correctly, and
   are the choices explained and their effect checked?
3. **Programming (7 points).** Is the code correct, readable and well organised: short cells,
   functions for repeated steps, proper handling of files and modules, errors anticipated? Are
   the techniques of the course used where the data calls for them, and do the explanations show
   that you understand the code?
4. **Results and presentation (4 points).** Are the results shown in appropriate tables and
   plots, read correctly, and brought together in a conclusion that says what the analysis does
   and does not show? Is the notebook structured and readable?
5. **Depth and ambition (4 points).** How far does the project go beyond the standard methods of
   the practical sessions: own or self-collected data, an own question, an additional technique,
   results that are checked?

A complete, correct and tidy project with the standard methods of the course gets a good mark.
The highest marks go to projects that check their results, use own or self-collected data, or
apply techniques beyond the practicals.

## Statement on AI tools (required, no points)

The notebook starts with one paragraph: which AI tools you used, for what (ideas, code,
debugging, text), and what you checked yourself. Using such tools is allowed and is not
penalised. Where your explanations contradict the code, the Programming score is based on what
the explanations show you understood.

## Datasets

The word-rating datasets for option 1. Each file has one row per word.

| File | Language | Content | Reference |
|---|---|---|---|
| [AoA_ratings_Kuperman_et_al_BRM.xlsx](data/AoA_ratings_Kuperman_et_al_BRM.xlsx) | English | age of acquisition | Kuperman, Stadthagen-Gonzalez & Brysbaert (2012) |
| [Concreteness_ratings_Brysbaert_et_al_BRM.xlsx](data/Concreteness_ratings_Brysbaert_et_al_BRM.xlsx) | English | concreteness | Brysbaert, Warriner & Kuperman (2014) |
| [Ratings_Warriner_et_al.csv](data/Ratings_Warriner_et_al.csv) | English | valence, arousal and dominance | Warriner, Kuperman & Brysbaert (2013) |
| [AoA_ratings_Dutch_all_studies.xlsx](data/AoA_ratings_Dutch_all_studies.xlsx) | Dutch | age of acquisition, several studies | Brysbaert, Stevens, De Deyne, Voorspoels & Storms (2014) |
| [Concreteness_ratings_Dutch_Brysbaert_et_al.xlsx](data/Concreteness_ratings_Dutch_Brysbaert_et_al.xlsx) | Dutch | concreteness | Brysbaert, Stevens, De Deyne, Voorspoels & Storms (2014) |

The datasets were made by the authors above and published by the Center for Reading Research.
The contents are unchanged; licence: [CC BY-NC-ND 3.0](https://creativecommons.org/licenses/by-nc-nd/3.0/).
Cite the reference of each dataset you use. The website of the center is being rebuilt; an
[archived version](https://web.archive.org/web/2022/http://crr.ugent.be/programs-data/word-ratings)
describes the datasets.

To download a file, click its name and use the download button at the top right of the file view.
