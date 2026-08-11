# Revisão de Python, NumPy e PyTorch - PLN

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.24%2B-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

Este repositório contém as resoluções dos exercícios práticos de **Revisão de Python, NumPy e PyTorch**, desenvolvidos para a disciplina de **Processamento de Linguagem Natural (PLN)**.

---

## Informações Acadêmicas

* **Curso:** Ciência de Dados (5º Semestre)
* **Disciplina:** Processamento de Linguagem Natural (PLN)
* **Professor:** Leonardo de Lellis Rossi
* **Aluno:** Rodolfo Vinicius Cima Takemoto

---

## Estrutura e Versões dos Notebooks

O repositório disponibiliza duas versões complementares para estudo comparativo de engenharia de software e análise técnica:

1. **[`01_Revisão_Python.ipynb`](01_Revis%C3%A3o_Python.ipynb)** (Versão Principal)
   * Solução direta focada em concisão e idiomática Python/NumPy/PyTorch.
2. **[`01_Revisão_Python_Pratica.ipynb`](01_Revis%C3%A3o_Python_Pratica.ipynb)** (Versão Técnica Alternativa)
   * Abordagem com algoritmos alternativos (ex: `heapq` para Top-K, amostragem por reservatório ponderada A-Res, `np.ptp`, `np.eye` para One-Hot, transformação linear para Normalizer e `torch.optim.SGD` com análise de ponto flutuante).

---

## Conteúdo das Seções

### Parte 1: Processamento de Dados (Python Nativo)
* **Exercício 1.1 (`top_k`)**: Seleção dos $k$ elementos mais frequentes (`collections.Counter` vs. `heapq.nlargest`).
* **Exercício 1.2 (`tokens_to_ids`)**: Conversão de texto para IDs de tokens com tratamento de *unknown tokens* e pontuação via regex.
* **Exercício 1.3 (`sample`)**: Amostragem de Reservatório (*Reservoir Sampling*) para leitura em streaming $O(N)$ em tempo e $O(k)$ em memória.

### Parte 2: Exercícios de NumPy e Operações Matriciais
* **Exercício 2.1**: Contagem analítica de FLOPs (multiplicações e somas) na multiplicação matricial $AB$.
* **Exercício 2.2**: Média por linha via `axis=1` e somas acumuladas.
* **Exercícios 2.3, 2.4 e 2.5**: Normalização Min-Max (Global, por Coluna e por Linha) via `np.min`/`np.ptp`.
* **Exercício 2.6 (`softmax`)**: Softmax numericamente estável para mini-batches com subtração do valor máximo.
* **Exercício 2.7 (`one_hot`)**: Codificação One-Hot otimizada via indexing direto em matrizes zeros/identidade.
* **Exercício 2.8 (`Normalizer`)**: Classe para padronização linear ajustando média e desvio padrão.

### Parte 3: PyTorch — Grafo Computacional e Gradientes
* **Exercício 3.1 & 3.2**: Cálculo e minimização de $J(w)$ por Diferenças Finitas Centrais e plot da curva de loss.
* **Exercício 3.3**: Otimização automática de gradiente via PyTorch `autograd` / `optim.SGD`.
* **Exercícios 3.4, 3.5 & 3.6**: Análise teórica sobre estabilidade numérica IEEE 754 (truncamento vs. cancelamento catastrófico), complexidade $O(N^2)$ vs. $O(N)$ do Backpropagation e entropia cruzada inicial $\ln(K)$.

### Parte 4 & 5: Análise de IA e Questionário Final
* **Parte 4.1**: Identificação de marcadores visuais e artefatos de modelos generativos de difusão.
* **Parte 5 & Comentários**: Questionário de histórico prévio e declaração transparente das ferramentas auxiliares.

---

## Ferramentas Utilizadas

* **IDE / Ambiente:** Antigravity IDE
* **Modelo LLM de Apoio:** Gemini 3.6 (High) — depuração de bugs, refatoração e otimização sintática.
* **CLI:** Codex 5.6 Sol (Low) via Terminal — consultas rápidas de sintaxe e documentação.
* **Integração:** GitHub MCP Server — automação e versionamento dos commits.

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
