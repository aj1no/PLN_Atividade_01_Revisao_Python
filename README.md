# Python, NumPy, and PyTorch Review — NLP

*[Ler em Português](README.pt-br.md)*

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.24%2B-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

This repository contains the practical solution for the **Python, NumPy, and PyTorch Review** exercises, developed for the **Natural Language Processing (NLP)** course.

---

## Academic Information

* **Program:** Data Science (5th Semester)
* **Course:** Natural Language Processing (NLP)
* **Professor:** Leonardo de Lellis Rossi
* **Student:** Rodolfo Vinicius Cima Takemoto

---

## Notebook Structure

The notebook [`01_Revisão_Python.ipynb`](01_Revis%C3%A3o_Python.ipynb) is divided into 5 main parts:

### Part 1: Data Processing (Native Python)
* **Exercise 1.1 (`top_k`)**: Selecting the $k$ most frequent items with `collections.Counter`.
* **Exercise 1.2 (`tokens_to_ids`)**: Mapping text to token IDs with *unknown token* handling and regex tokenization (`re`).
* **Exercise 1.3 (`sample`)**: *Reservoir Sampling* over large streaming text files in $O(N)$ time and $O(k)$ memory.

### Part 2: NumPy and Matrix Operations
* **Exercise 2.1**: FLOPs analysis (additions and multiplications) for matrix multiplication $AB$.
* **Exercise 2.2**: Row-wise mean via `axis=1`.
* **Exercises 2.3, 2.4, and 2.5**: Min-Max Normalization (Global, Column-wise, and Row-wise).
* **Exercise 2.6 (`softmax`)**: Numerically stable minibatch Softmax using max subtraction.
* **Exercise 2.7 (`one_hot`)**: Loop-free vectorized One-Hot encoding via direct indexing.
* **Exercise 2.8 (`Normalizer`)**: Array standardization class fitting mean and standard deviation.

### Part 3: PyTorch — Computational Graph and Gradients
* **Exercises 3.1 & 3.2**: Computing and minimizing $J(w)$ via Central Finite Differences and plotting learning curves with `matplotlib`.
* **Exercise 3.3**: Automatic differentiation and optimization with PyTorch `autograd` and `backward()`.
* **Exercises 3.4, 3.5 & 3.6**: Theoretical analysis of truncation error vs. catastrophic cancellation in finite differences, $O(N^2)$ vs. $O(N)$ complexity of Backpropagation, and initial cross-entropy $\ln(K)$.

### Parts 4 & 5: AI Analysis and Final Questionnaire
* **Part 4.1**: Identifying synthetic elements and generative AI artifacts in educational materials.
* **Part 5 & Comments**: Background questionnaire and disclosure of auxiliary tools used.

---

## Tools Used

In accordance with course transparency requirements:

* **IDE / Environment:** Antigravity IDE
* **LLM Support:** Gemini 3.6 (High) — debugging assistance, syntax optimization, and documentation queries.
* **CLI:** Codex 5.6 Sol (Low) via Terminal — quick syntax and API reference lookups.
* **Integration:** GitHub MCP Server — automated commits and repository versioning.

---

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/aj1no/PLN_Atividade_01_Revisao_Python.git
   cd PLN_Atividade_01_Revisao_Python
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   # or
   .\venv\Scripts\activate   # Windows
   ```

3. Install dependencies:
   ```bash
   pip install torch numpy matplotlib jupyter
   ```

4. Launch Jupyter Notebook or JupyterLab:
   ```bash
   jupyter notebook 01_Revisão_Python.ipynb
   ```

---

## License

This project is licensed under the [MIT License](LICENSE).
