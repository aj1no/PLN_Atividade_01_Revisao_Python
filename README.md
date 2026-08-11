# Revisão de Python, NumPy e PyTorch - PLN

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.24%2B-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

Este repositório contém a resolução dos exercícios práticos de **Revisão de Python, NumPy e PyTorch**, desenvolvidos para a disciplina de **Processamento de Linguagem Natural (PLN)**.

---

## Informações Acadêmicas

* **Curso:** Ciência de Dados (5º Semestre)
* **Disciplina:** Processamento de Linguagem Natural (PLN)
* **Professor:** Leonardo de Lellis Rossi
* **Aluno:** Rodolfo Vinicius Cima Takemoto

---

## Estrutura do Notebook

O notebook [`01_Revisão_Python.ipynb`](01_Revis%C3%A3o_Python.ipynb) está dividido em 5 partes principais:

### Parte 1: Processamento de Dados (Python Nativo)
* **Exercício 1.1 (`top_k`)**: Seleção dos $k$ elementos mais frequentes usando `collections.Counter`.
* **Exercício 1.2 (`tokens_to_ids`)**: Conversão de texto para IDs de tokens com suporte a *unknown tokens* e tokenização por regex (`re`).
* **Exercício 1.3 (`sample`)**: Amostragem de Reservatório (*Reservoir Sampling*) para grandes arquivos de texto em leitura streaming $O(N)$ em tempo e $O(k)$ em memória.

### Parte 2: Exercícios de NumPy e Operações Matriciais
* **Exercício 2.1**: Análise do número de FLOPs (somas e multiplicações) na multiplicação matricial $AB$.
* **Exercício 2.2**: Média por linha via `axis=1`.
* **Exercícios 2.3, 2.4 e 2.5**: Normalização Min-Max (Global, por Coluna e por Linha).
* **Exercício 2.6 (`softmax`)**: Implementação do Softmax para mini-batches com subtração do valor máximo para estabilidade numérica.
* **Exercício 2.7 (`one_hot`)**: Codificação One-Hot otimizada sem laços explícitos via indexing direto.
* **Exercício 2.8 (`Normalizer`)**: Classe para padronização de arrays ajustando média e desvio padrão.

### Parte 3: PyTorch — Grafo Computacional e Gradientes
* **Exercício 3.1 & 3.2**: Cálculo e minimização da loss $J(w)$ por Diferenças Finitas Centrais e visualização das curvas de aprendizado via `matplotlib`.
* **Exercício 3.3**: Otimização e cálculo automático de gradiente via PyTorch `autograd` e método `backward()`.
* **Exercícios 3.4, 3.5 & 3.6**: Análise teórica sobre erro de truncamento vs. cancelamento catastrófico em diferenças finitas, complexidade computacional $O(N^2)$ vs. $O(N)$ do Backpropagation e cálculo da entropia cruzada inicial $\ln(K)$.

### Parte 4 & 5: Análise de IA e Questionário Final
* **Parte 4.1**: Identificação de elementos sintéticos e artefatos de IA gerativa em materiais didáticos.
* **Parte 5 & Comentários**: Questionário de histórico prévio e declaração das ferramentas auxiliares empregadas.

---

## Ferramentas Utilizadas

Em conformidade com a transparência requerida na disciplina:

* **IDE / Ambiente:** Google Colab & Antigravity IDE — ambiente de execução, desenvolvimento, edição e execução dos testes do notebook.
* **Modelo LLM de Apoio:** Gemini 3.6 (High) — auxílio na depuração de erros, otimização sintática, refatoração de código e consultas sobre PyTorch.
* **CLI:** Codex 5.6 Sol (Low) via Terminal — consultas rápidas de sintaxe e referência de APIs.
* **Integração:** GitHub MCP Server — automação e versionamento dos commits diretamente no repositório.

---

## Como Executar

1. Clone este repositório:
   ```bash
   git clone https://github.com/aj1no/PLN_Atividade_01_Revisao_Python.git
   cd PLN_Atividade_01_Revisao_Python
   ```

2. Crie e ative um ambiente virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   # ou
   .\venv\Scripts\activate  # Windows
   ```

3. Instale as dependências:
   ```bash
   pip install torch numpy matplotlib jupyter
   ```

4. Inicie o Jupyter Notebook ou JupyterLab:
   ```bash
   jupyter notebook 01_Revisão_Python.ipynb
   ```

---

## Licença

Este projeto está sob a licença [MIT](LICENSE).
