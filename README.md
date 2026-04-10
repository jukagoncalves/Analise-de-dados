# 📊 Análise de Dados

Este repositório reúne projetos de análise de dados aplicados a diferentes domínios, com foco em métodos estatísticos, visualização e interpretação de resultados.

Os projetos incluem desde análises exploratórias até aplicações em segurança de software, utilizando ferramentas modernas de ciência de dados.

---

## 📁 Estrutura do Repositório


analise-de-dados/
│
├── finsim-vulnerability-analysis/
│ ├── src/ # Scripts em Python
│ ├── data/ # Base de dados (CSV)
│ ├── docs/ # Artigo científico (PDF)
│ └── README.md # Descrição do projeto
│
└── README.md # Este arquivo


---

## 🚀 Projetos

### 🔐 FinSim Vulnerability Analysis

Análise estatística de vulnerabilidades identificadas em um sistema financeiro (FinSim), com foco em:

- Distribuição de vulnerabilidades por tipo e severidade  
- Frequência de ocorrências  
- Correlação entre severidade e probabilidade  

📌 Técnicas utilizadas:

- Teste Qui-quadrado (χ²)  
- V de Cramer  
- Estatística descritiva  
- Correlação de Pearson e Spearman  
- Regressão Linear  

---

## 🛠️ Tecnologias Utilizadas

- Python  
- Pandas  
- NumPy  
- SciPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## 🎯 Objetivo

Explorar dados reais para extrair insights relevantes, aplicando conceitos estatísticos e técnicas de análise de dados em problemas práticos.

---

## 📌 Autor

Juka Francis Pereira Gonçalves  
Estudante de Engenharia de Software  

---

# 📄 Projeto: FinSim Vulnerability Analysis

## 🔐 Descrição

Este projeto realiza uma análise estatística de vulnerabilidades de software identificadas no sistema FinSim, com base em dados gerados por uma varredura de segurança automatizada.

---

## 📊 Objetivo

Investigar padrões e relações entre:

- Tipo de vulnerabilidade  
- Severidade  
- Número de ocorrências  
- Probabilidade de exploração  

---

## 📁 Estrutura do Projeto


finsim-vulnerability-analysis/
│
├── src/ # Scripts de análise em Python
├── data/ # Base de dados (CSV)
├── docs/ # Artigo científico (PDF)
└── README.md


---

## 📈 Análises Realizadas

### 🔹 Quali × Quali
- Tipo de vulnerabilidade × Severidade  
- Teste Qui-quadrado (χ²)  
- V de Cramer  

### 🔹 Quanti × Quali
- Tipo de vulnerabilidade × Ocorrências  
- Estatísticas descritivas  
- Gráficos (barras e boxplots)  

### 🔹 Quant × Quant
- Score de Severidade × Score de Probabilidade  
- Correlação de Pearson e Spearman  
- Regressão Linear Simples  

---

## ▶️ Como Executar

1. Instale as dependências:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn
Execute os scripts:
python analise1.py
python analise2.py
python analise3.py
📄 Artigo

O artigo completo está disponível em:

docs/Artigo_Estatistica.pdf
📌 Observação

Os dados utilizados neste projeto foram gerados a partir de uma análise estática de segurança (SAST) no sistema FinSim, com identificação automatizada de vulnerabilidades.

💡 Contribuições

Sinta-se à vontade para contribuir com melhorias, sugestões ou novos projetos de análise de dados neste repositório.
