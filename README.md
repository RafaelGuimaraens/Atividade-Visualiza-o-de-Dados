# 🎬 Análise Exploratória — IMDb Movies Dataset

> Atividade de Visualização de Dados | Introdução à Ciência de Dados — CEUB | Grupo 7

---

## 📋 Sobre o Projeto

Este repositório contém uma análise exploratória de dados (EDA) realizada sobre o **IMDb Movies Dataset**, fornecido pela [Base dos Dados](https://basedosdados.org/). O objetivo é explorar padrões no mercado cinematográfico global respondendo a **8 perguntas de negócio** com visualizações objetivas e estilizadas.

---

## 📁 Estrutura do Repositório

```
📦 Atividade-Visualizacao-de-Dados
 ┣ 📓 Untitled2.ipynb       # Notebook principal com toda a análise
 ┗ 📄 README.md
```

---

## 🗂️ Dataset

| Atributo | Detalhe |
|---|---|
| **Fonte** | Base dos Dados (IMDb) |
| **Formato** | `.csv.gz` |
| **Filtro aplicado** | Mínimo de **50.000 votos** por filme para garantir relevância estatística |
| **Colunas principais** | Título, ano, gênero, nota, nº de votos, duração, receita de bilheteria, país |

---

## 🛠️ Tecnologias Utilizadas

- **Python 3**
- `pandas` — manipulação e limpeza de dados
- `matplotlib` — criação dos gráficos
- `numpy` — operações numéricas auxiliares
- **Google Colab** — ambiente de execução

---

## ❓ Perguntas de Negócio

| # | Pergunta |
|---|---|
| 1 | Quais os 20 melhores filmes avaliados pelo IMDb? |
| 2 | Quais os gêneros de filmes que dominam a indústria? |
| 3 | Quais os filmes avaliados pelo IMDb possuem as maiores bilheterias? |
| 4 | Quais países produzem mais filmes e têm as melhores avaliações? |
| 5 | A qualidade dos filmes melhorou com o passar das décadas? |
| 6 | Oscar × Mercado: filmes vencedores do Oscar são mais bem avaliados e rentáveis? |
| 7 | Qual a bilheteria geral e média de cada gênero? |
| 8 | Qual é a relação entre o voto popular e a avaliação do IMDb? |

---

## 💡 Principais Insights

- **Pergunta 7 —** *Action Epic* é o gênero mais lucrativo, somando **US$ 39,59 bilhões** em bilheteria total, com receita média de **$381M por título**.
- **Pergunta 8 —** A correlação entre número de votos e nota é de apenas **0,15** (fraca). Porém, os **10% mais votados** (≥ 127.000 votos) têm nota média de **7,08**, contra **6,33** dos demais filmes.

---

## 🚀 Como Executar

1. Acesse o notebook pelo **Google Colab** (recomendado):
   - Faça o upload do arquivo `Untitled2.ipynb` diretamente no Colab, ou
   - Abra via *File → Open notebook → GitHub* e cole a URL deste repositório.

2. Faça o upload do dataset `.csv.gz` quando solicitado, ou ajuste o caminho de leitura no código.

3. Execute as células em ordem (`Runtime → Run all`).

---

## 👥 Autores

Desenvolvido pelo **Grupo 7** como atividade da disciplina de **Introdução à Ciência de Dados** — Centro Universitário de Brasília (CEUB).
