# From Data to AI: Foundations of Ethical Data Management

This repository contains all code examples, datasets, and exercises from the textbook "From Data to AI: Foundations of Ethical Data Management."

## For Students

This textbook is designed for college freshmen with no prior programming experience. All code is written in Python and includes detailed comments to help you learn.

## Repository Contents

- **`Chapter01/` through `Chapter11/`**: numbered listings and any data files used by the chapter
- **`exercises/`**: starter files in chapters that provide them (for example, [Chapter 6 exercises](Chapter06/exercises))
- **`Textbook/`**: the [e-book PDF](Textbook/From%20Data%20to%20AI%20%28ebook%29.pdf)

## Getting Started

Use Python 3.13 or later. Clone or download this repository and open a terminal
in its root folder (the one containing `requirements.txt`). Create a virtual
environment to keep the book's dependencies separate from other projects:

```sh
python -m venv .venv
```

Activate it with `source .venv/bin/activate` on macOS/Linux or
`.\.venv\Scripts\Activate.ps1` in Windows PowerShell. Then install the
dependencies and run the first Python example:

```sh
python -m pip install -r requirements.txt
python Chapter01/Listing1-2.py
```

The example prints the first rows of [`students.csv`](Chapter01/students.csv).
Run it from the repository root because it opens the CSV using the
`Chapter01/students.csv` path. Files ending in `.txt` are listings to read,
not Python scripts to run.

## License

**Book Content (PDF, text, figures)**  
The textbook *From Data to AI: Foundations of Ethical Data Management* is licensed under a  
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).  
This applies to the e-book PDF and all written content.  

**Code, Exercises, and Datasets**  
All code examples, exercises, and datasets in this repository are licensed under the MIT License. This means you are free to use, modify, and redistribute them in your own projects, provided the MIT license notice is included.

## About the Book

This textbook covers the complete data lifecycle from collection through AI interaction, with an emphasis on ethical data stewardship and practical, hands-on learning.

The print version of the textbook is available on [Amazon](https://a.co/d/7OZF9hC) in either paperback or hard cover for a low cost.
