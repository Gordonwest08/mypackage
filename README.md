# 🐍 MyPackage

A simple Python package example demonstrating how to create, structure, and publish your own reusable Python module.  
This project implements a basic function `top_n()` that returns the top *n* highest values in a list — along with instructions for testing and packaging the code.

---

## 📦 Project Overview
This mini project illustrates how to:
- Structure a Python package.
- Write and document a simple module.
- Test, build, and (optionally) publish the package.

It's ideal for learning **Python packaging**, **module creation**, and **best practices for reusable code**.

---

## 🧠 Functionality

The core function is:

```python
def top_n(items, n):
    """Return the top n items in an array, in descending order."""
```

### Example:
```python
>>> from myModule import top_n
>>> top_n([8, 3, 2, 7, 4], 3)
[8, 7, 4]
```

---

## 📂 Project Structure
```
mypackage/
│
├── src/
│   └── myModule.py          # Contains the top_n function
│
├── tests/
│   └── test_myModule.py     # Unit tests for top_n
│
├── README.md
├── setup.py / pyproject.toml
├── LICENSE
└── requirements.txt
```

---

## ⚙️ Installation
Clone the repository and install dependencies:

```bash
git clone https://github.com/yourusername/mypackage.git
cd mypackage
pip install -r requirements.txt
```

Then install your package locally:
```bash
pip install .
```

---

## 🧪 Usage Example

Once installed, you can import and use your function:

```python
from myModule import top_n

numbers = [8, 3, 2, 7, 4]
print(top_n(numbers, 3))
```
**Output:**
```
[8, 7, 4]
```

---

## 🧩 Testing
This project uses **pytest** for testing.

Run tests with:
```bash
pytest
```

Or with verbose output:
```bash
pytest -v
```

---

## 🧰 Build & Distribution
To build the package locally:

```bash
python -m build
```

To test upload to **TestPyPI**:
```bash
python -m twine upload --repository testpypi dist/*
```

Then install from TestPyPI:
```bash
pip install -i https://test.pypi.org/simple/ mypackage
```

---

## 🧹 Code Style
This project follows [PEP8](https://peps.python.org/pep-0008/) standards.  
Use **Black** and **Flake8** for formatting and linting:

```bash
black .
flake8 .
```

---

## 📘 Learning Objectives
By completing this mini-project, you learn:
- Structuring Python packages (`__init__.py`, setup files).
- Writing and documenting functions with docstrings.
- Testing with `pytest`.
- Building and distributing packages via `build` and `twine`.
- Understanding common linter messages (`flake8` errors/warnings).

---

## 👤 Author
**Your Name**  
*Aspiring Data Engineer | Actuarial Science & Data Enthusiast*  
📧 your.email@example.com  
💼 [LinkedIn Profile](https://linkedin.com/in/yourprofile)

---

## 📝 License
This project is licensed under the MIT License — see the `LICENSE` file for details.
