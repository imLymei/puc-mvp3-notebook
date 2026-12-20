# MVP 3 — Notebook de Machine Learning

Notebook Google Colab que treina, compara e exporta um modelo clássico de classificação para
previsão de **inadimplência de cartão de crédito** (dataset *Default of Credit Card Clients*,
UCI ML Repository, id 350). O notebook é o relatório do problema: carrega o dataset **por
URL**, faz EDA, holdout split, transformações, pipelines, os quatro classificadores (KNN,
Árvore de Decisão, Naive Bayes e SVM), otimização de hiperparâmetros com GridSearchCV,
comparação no conjunto de teste e exportação do modelo com joblib.

[Backend (API Flask)](https://github.com/imLymei/puc-mvp3-backend) ·
[Frontend (Next.js)](https://github.com/imLymei/puc-mvp3-frontend)

## Requirements

- [Google Colab](https://colab.research.google.com) (forma de entrega) — ou
  [Python 3.14+](https://www.python.org/downloads/) com `pandas`, `scikit-learn`, `joblib` e `matplotlib`
- Nenhuma configuração é necessária: o dataset é carregado por URL, conforme exigência do enunciado

## Installation

1. Clone o repositório:

   ```bash
   git clone https://github.com/imLymei/puc-mvp3-notebook.git
   cd puc-mvp3-notebook
   ```

2. Abra `mvp3_classificacao.ipynb` no Colab (*Arquivo → Abrir notebook → GitHub*) e selecione
   *Ambiente de execução → Executar tudo*.
3. Duração estimada: ~15–25 min no runtime gratuito (o `GridSearchCV` do SVM domina o tempo).

Alternativa local: `jupyter nbconvert --to notebook --execute --inplace mvp3_classificacao.ipynb`.

## Conteúdo

| Arquivo | Descrição |
|---|---|
| `mvp3_classificacao.ipynb` | Notebook-relatório: EDA → holdout → transformações → pipelines → 4 classificadores → GridSearchCV → comparação → exportação |
| `data/UCI_Credit_Card.csv` | Cópia do dataset (30.000 linhas, ~2,9 MB) — bytes idênticos à cópia do backend |
| `modelo_mvp3.joblib` | Artefato exportado pelo notebook (commitado; sha256 conferido com o do backend) |

## Exportação do modelo (gate de desempenho)

1. O notebook salva `modelo_mvp3.joblib` na raiz deste repositório — commitar após cada retreino.
2. Copie o arquivo para `model/modelo_mvp3.joblib` no
   [repositório do backend](https://github.com/imLymei/puc-mvp3-backend).
3. Rode `pytest` lá: **só implante se o gate ficar verde** (item 5 do enunciado).

## Versões do artefato

O modelo commitado foi gerado com **scikit-learn 1.10.0 · numpy 2.5.5 · pandas 3.1.2 ·
joblib 1.6.0** (Python 3.14). O `requirements.txt` do backend pinna scikit-learn e numpy
de forma idêntica — artefatos joblib são sensíveis à versão.

## Fontes e decisões

- Dataset: Yeh, I.-C.; Hsieh, K.-C. (2016),
  [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients).
  O carregamento usa o espelho do projeto scikit-learn no
  [Hugging Face](https://huggingface.co/datasets/scikit-learn/credit-card-clients), que preserva
  os nomes originais das colunas.
- Dataset confirmado como **não utilizado** na disciplina de Engenharia de Sistemas de Software
  Inteligentes.
- Reflexão sobre segurança e anonimização de dados (item 6): `SECURITY.md` no repositório do
  backend.
