# Huawei ICT Academy - AI Instructor Sessions

Session notebooks from the Python and machine learning course I taught as an **AI Instructor at Huawei ICT Academy-Egypt**, December 2022 - February 2023 (3 months, part-time, Cairo / remote).

I trained more than 30 university students from engineering and AI faculties in Python and machine learning on the HCIA syllabus, and I wrote the session plans, assignments and hands-on labs. These nine notebooks are the material I worked through in class: each one is a session of notes plus runnable examples, in the order I taught it.

The role came out of Huawei's own HCIA course, which I completed before teaching it, and I spent that time exploring Huawei's AI services and tools as well.

## Sessions

| Session | What it covers |
| --- | --- |
| [session1](session1.ipynb) | Getting started: why Python, variable naming rules, the built-in data types, arithmetic and comparison operators, number systems (binary, octal, hex) and casting, then a long tour of strings - formatting, indexing, slicing and the common string methods. |
| [session2](session2.ipynb) | Collections and control flow: lists, tuples, sets and dictionaries with their methods; `if`; `for` with `range`, `enumerate` and `zip`; `while` with `break` and `continue`; functions from plain arguments through `*args`, `**kwargs`, default arguments and `lambda`. |
| [session3](session3.ipynb) | Function extras (unpacking, `lambda`, global and local scope, recursion), then the start of object-oriented programming: why OOP, classes and objects, `__init__`, `self`, attributes and methods. |
| [session4](session4.ipynb) | OOP continued: inheritance (single base, one base with two subclasses, two bases), `super()`, polymorphism with overriding and operator overloading, and the `math` module. |
| [session5](session5.ipynb) | OOP continued: encapsulation with public, protected and private attributes, getters and setters, abstract classes with `ABCMeta` and `@abstractmethod`, followed by the first quiz. |
| [session6](session6.ipynb) | File handling (`w`, `w+`, `a`, `a+`, `r`, `r+`, `seek`, `read`), modules and packages, and the `statistics` module - mean, median, mode, standard deviation, variance. |
| [session7](session7.ipynb) | The `math` module (constants, factorial, powers and roots, logarithms, trigonometry, rounding) and the `random` module (`randint`, `uniform`, `randrange`, `choice`, `sample`, `shuffle`). |
| [session8](session8.ipynb) | NumPy part 1: creating arrays, random arrays, `reshape`, `zeros`, `ones`, `eye`, `identity`, `diag`, `full`, `arange`, `linspace`, and array statistics with `mean`, `std` and `var`. |
| [session9](session9.ipynb) | NumPy part 2: indexing and slicing in 1D, 2D and 3D arrays, `dtype`, `trace`, stacking with `vstack` and `hstack`, `dot`, ufuncs with `reduce` and `accumulate`, sorting with `axis`, and `linalg.det` / `linalg.inv`. |

## Who it was for

More than 30 university students from engineering and AI faculties. The course starts from the first line of Python in session 1 and ends with NumPy for numerical work in sessions 8 and 9. The notebooks include the quizzes and in-class exercises I used to check progress along the way.

## How to run a notebook

**In Colab:** open [colab.research.google.com](https://colab.research.google.com), choose *Upload*, and pick the `.ipynb` file. Nothing to install.

**Locally:** you need Python 3 and Jupyter:

```bash
pip install notebook numpy
jupyter notebook
```

Then open the session file and run the cells from top to bottom. Sessions 1 to 7 use only the standard library, so `numpy` is needed only for sessions 8 and 9.

## Note

The notebooks are published exactly as I taught them, comments included, so some of the explanations are written in the mix of English and Egyptian Arabic I used in class.

## Author

**Elsayed Elmandoh** - NLP/LLM Engineer

- Portfolio: [elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
- GitHub: [@elsayedelmandoh](https://github.com/elsayedelmandoh)
