# An-lise-de-dados---Ambiente-escolar-
Esse repositório tem como foco criar algumas análises simples de notas e faltas de alunos e apresentar em gráficos

# 🎓 Análise de Dados no Ambiente Escolar
### Transformando dados educacionais em informações para apoiar decisões.

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)

</div>

---

## 📌 Sobre o projeto

Este projeto apresenta uma aplicação de análise de dados no contexto educacional, explorando como informações relacionadas ao desempenho escolar podem ser utilizadas para identificar padrões e apoiar a compreensão dos fatores associados à aprovação dos alunos.

A proposta é investigar a relação entre duas variáveis importantes:

- Horas dedicadas aos estudos;
- Quantidade de faltas.

A partir dessas informações, foram desenvolvidas análises exploratórias, visualizações gráficas e experimentos com técnicas de Machine Learning.

O projeto também explora a aplicação de critérios alternativos de aprovação, permitindo comparar diferentes classificações dos estudantes.

## 🎯 Objetivos

- Explorar dados relacionados ao desempenho escolar.
- Investigar padrões entre horas de estudo e frequência.
- Aplicar técnicas de agrupamento utilizando Machine Learning.
- Desenvolver visualizações para facilitar a interpretação dos dados.
- Comparar diferentes critérios de classificação de aprovação.
- Experimentar conceitos de redes neurais.

## 🛠️ Tecnologias e ferramentas

| Tecnologia | Aplicação |
|---|---|
| Python | Linguagem principal |
| Pandas | Manipulação e análise de dados |
| NumPy | Operações numéricas |
| Matplotlib | Visualização de dados |
| Seaborn | Construção de gráficos estatísticos |
| Scikit-learn | Aplicação do algoritmo K-Means |
| TensorFlow / Keras | Experimentação com redes neurais |
| Google Colab | Ambiente de desenvolvimento |

## 🔎 Etapas do projeto

### 1. Preparação e exploração dos dados

Foi construída uma base demonstrativa contendo informações sobre horas de estudo, faltas e situação de aprovação.

Utilizando Pandas, os dados foram organizados em um DataFrame para facilitar as análises.

### 2. Análise exploratória

Foram exploradas as variáveis disponíveis, buscando compreender como as horas dedicadas aos estudos e a quantidade de faltas se relacionam com a situação de aprovação.

### 3. Agrupamento com Machine Learning

Foi aplicado o algoritmo **K-Means**, configurado inicialmente para identificar quatro grupos de estudantes.

O objetivo foi experimentar técnicas de aprendizado não supervisionado e observar como os registros poderiam ser agrupados de acordo com suas características.

### 4. Visualização de dados

Foram utilizados Matplotlib e Seaborn para construir gráficos que facilitam a interpretação dos resultados.

Entre as visualizações desenvolvidas estão:

- Gráficos de dispersão;
- Gráficos de barras;
- Distribuição dos grupos identificados;
- Comparação entre classificações de aprovação.

### 5. Comparação de critérios de aprovação

Foi desenvolvido um critério alternativo considerando:

- Pelo menos 6 horas de estudo;
- Quantidade de faltas menor ou igual à metade das horas de estudo.

A nova classificação foi comparada com a variável original de aprovação, permitindo observar diferenças entre os critérios.

### 6. Experimentação com redes neurais

O notebook também contém um experimento independente utilizando TensorFlow e Keras com a base MNIST, voltada ao reconhecimento de dígitos manuscritos.

Esse exercício complementa a exploração de conceitos de Deep Learning.

## 📊 Resultados e aprendizados

A análise demonstrativa permitiu observar diferentes classificações dos estudantes conforme os critérios utilizados.

Na base original:

- 10 registros analisados;
- 6 classificados como aprovados;
- 4 classificados como reprovados.

Na classificação alternativa:

- 2 classificados como aprovados;
- 8 classificados como reprovados.

Essa diferença evidencia como a definição de critérios influencia a interpretação dos resultados.

**Principais aprendizados:**

- Manipulação e organização de dados com Python;
- Análise exploratória de dados;
- Aplicação inicial de algoritmos de Machine Learning;
- Agrupamento de dados com K-Means;
- Criação de visualizações estatísticas;
- Comparação de critérios de classificação;
- Experimentação com redes neurais.

## 🚀 Como executar o projeto

1. Acesse o notebook disponível neste repositório.
2. Abra o arquivo utilizando Google Colab.
3. Execute as células sequencialmente.
4. Acompanhe as análises, visualizações e experimentos desenvolvidos.

📓 **[Acessar notebook — Notas_alunos.ipynb](Notas_alunos.ipynb)**

💻 **[Abrir projeto no Google Colab](https://colab.research.google.com/github/felipevelloso/An-lise-de-dados---Ambiente-escolar-/blob/main/Notas_alunos.ipynb)**

## 📈 Possibilidades de evolução

Este projeto também apresenta oportunidades de aprimoramento:

- Trabalhar com uma base de dados educacional maior e mais representativa;
- Realizar tratamento e padronização das variáveis;
- Avaliar o agrupamento com métricas apropriadas;
- Desenvolver modelos preditivos específicos para o contexto educacional;
- Criar dashboards interativos para apresentação dos indicadores.

## ⚠️ Observação sobre os dados

A base de estudantes utilizada neste notebook é demonstrativa, composta por 10 registros definidos diretamente no código. Portanto, os resultados são exploratórios e não devem ser interpretados como conclusões estatísticas sobre uma população real de estudantes.

O experimento MNIST é independente da análise educacional.

## 👨‍💻 Autor

**Felipe Velloso**

Projeto desenvolvido com foco no aprendizado e na aplicação prática de conceitos de Análise de Dados, Python e Machine Learning.

🔗 **GitHub:** [felipevelloso](https://github.com/felipevelloso)

---

<div align="center">

**Dados bem analisados podem revelar padrões, gerar conhecimento e apoiar decisões melhores.**

⭐ Se este projeto despertou seu interesse, considere explorar o repositório!

</div>
