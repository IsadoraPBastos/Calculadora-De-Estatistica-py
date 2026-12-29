# Calculadora Estatística Interativa | Interactive Statistics Calculator

[🇧🇷 Português](#-português) • [🇺🇸 English](#-english)

---

## 🇧🇷 Português

### 📌 Sobre o projeto

Esta aplicação web nasceu como um trabalho em grupo da disciplina de Estatística, no 2º semestre do curso de Análise e Desenvolvimento de Sistemas. A ideia foi levar para uma ferramenta interativa o conteúdo visto em sala, dos parâmetros estatísticos básicos às distribuições de probabilidade e à regressão linear.

Os cálculos foram conferidos e aprovados pelo professor da disciplina.

> 💡 Mais do que chegar à resposta certa, queríamos criar algo visual, didático e simples de usar, que ajudasse outros estudantes a entender e conferir os próprios cálculos.

### ✨ Funcionalidades

#### 📈 Parâmetros estatísticos

Os dados podem ser informados como:

- Dados desordenados
- Tabela de frequências
- Dados agrupados em classes

Você pode calcular uma medida por vez ou várias juntas:

- Média
- Moda
- Moda de Czuber (dados em classes)
- Mediana
- Variância
- Desvio padrão
- Coeficiente de variação

O sistema também gera a **tabela de frequência** e o **gráfico de frequência**.

#### 📊 Probabilidade

**Variáveis aleatórias contínuas (VAC)**

- Distribuição Uniforme
- Distribuição Exponencial
- Distribuição Normal, a partir de dados desordenados, tabelas, classes ou valores amostrais

**Variáveis aleatórias discretas (VAD)**

- Distribuição Binomial
- Distribuição de Poisson

Para cada distribuição é possível obter média, variância, desvio padrão, coeficiente de variação e probabilidades. O sistema também apresenta automaticamente a **tabela da distribuição completa**.

#### 📉 Regressão linear

- Equação da reta (equação do 1º grau)
- Domínio
- Coeficiente de determinação (R²)

Cada item pode ser calculado separadamente ou todos de uma vez.

#### 📏 Unidades de medida personalizáveis

Escolha entre sem medida, quilômetros (km), metros (m), reais (R$), Celsius (°C), Fahrenheit (°F) ou Kelvin (K), ou digite uma unidade própria.

#### 🎯 Resultados sob demanda

Você escolhe o que quer ver. Ao selecionar apenas a média, por exemplo, o sistema faz os cálculos necessários internamente e exibe somente o que foi pedido, mantendo a tela limpa.

### 🛠️ Tecnologias utilizadas

| Camada | Tecnologia |
|---|---|
| Back-end | Python, Flask |
| Cálculos | SciPy (`scipy.stats.norm`), `math` |
| Dados | `json` |
| Front-end | Páginas HTML renderizadas pelo Flask |

> ℹ️ A interface foi pensada para computadores e ainda não é responsiva.

### 🌐 Acesse online

🔗 https://calculadora-de-estatistica-py.onrender.com

### 🚀 Como executar localmente

Você precisa ter o Python 3 instalado.

```bash
git clone https://github.com/IsadoraPBastos/Calculadora-De-Estatistica-py.git
cd Calculadora-De-Estatistica-py
pip install flask scipy
python app.py
```

Depois, abra http://localhost:5000 no navegador.

### 👥 Equipe

| Nome | GitHub | LinkedIn |
|---|---|---|
| Gabriel Jonas | [@Gabriel0Jonas](https://github.com/Gabriel0Jonas) | [Gabriel Jonas](https://www.linkedin.com/in/gabriel-jonas-067a542b3/) |
| Heitor Vieira | [@Heitorfsv](https://github.com/Heitorfsv) | [Heitor Vieira](https://www.linkedin.com/in/heitorfvieira/) |
| Isadora Bastos | [@IsadoraPBastos](https://github.com/IsadoraPBastos) | [Isadora Bastos](https://www.linkedin.com/in/isadora-bastos-1b5a61343/) |
| Mateus Ernesto | [@MateusErnesto](https://github.com/MateusErnesto) | [Mateus Ernesto](https://www.linkedin.com/in/mateusaernesto/) |
| Yuri Reis | [@YReis01](https://github.com/YReis01) | [Yuri Gabriel Machado Dos Reis](https://www.linkedin.com/in/yuri-gm-reis/) |

### ✅ Validação acadêmica

Os resultados calculados pela aplicação foram revisados e aprovados pelo professor de Estatística João Carlos dos Santos, responsável pela disciplina, que atestou a correção dos métodos e fórmulas implementados.

---

## 🇺🇸 English

### 📌 About the project

This web application started as a group assignment for the Statistics course, in the 2nd semester of our Systems Analysis and Development degree. The goal was to turn what we learned in class into an interactive tool, from basic statistical parameters to probability distributions and linear regression.

The calculations were checked and approved by the course professor.

> 💡 Beyond getting the right answer, we wanted to build something visual, educational and easy to use, to help other students understand and check their own calculations.

### ✨ Features

#### 📈 Statistical parameters

Data can be entered as:

- Ungrouped raw data
- Frequency table
- Data grouped into classes

You can calculate one measure at a time or several together:

- Mean
- Mode
- Czuber mode (grouped classes)
- Median
- Variance
- Standard deviation
- Coefficient of variation

The system also generates a **frequency table** and a **frequency chart**.

#### 📊 Probability

**Continuous random variables**

- Uniform distribution
- Exponential distribution
- Normal distribution, from raw data, tables, classes or sample values

**Discrete random variables**

- Binomial distribution
- Poisson distribution

Each distribution provides mean, variance, standard deviation, coefficient of variation and probabilities. The **complete distribution table** is also shown automatically.

#### 📉 Linear regression

- Line equation (first-degree equation)
- Domain
- Coefficient of determination (R²)

Each item can be calculated on its own or all at once.

#### 📏 Custom units of measurement

Choose no unit, kilometers (km), meters (m), Brazilian reais (R$), Celsius (°C), Fahrenheit (°F) or Kelvin (K), or type your own unit.

#### 🎯 Results on demand

You choose what to see. If you select only the mean, for example, the system runs the necessary calculations internally and displays only what you asked for, keeping the screen clean.

### 🛠️ Built with

| Layer | Technology |
|---|---|
| Back end | Python, Flask |
| Calculations | SciPy (`scipy.stats.norm`), `math` |
| Data | `json` |
| Front end | HTML pages rendered by Flask |

> ℹ️ The interface was designed for desktop screens and is not responsive yet.

### 🌐 Live demo

🔗 https://calculadora-de-estatistica-py.onrender.com

### 🚀 Running locally

You need Python 3 installed.

```bash
git clone https://github.com/IsadoraPBastos/Calculadora-De-Estatistica-py.git
cd Calculadora-De-Estatistica-py
pip install flask scipy
python app.py
```

Then open http://localhost:5000 in your browser.

### 👥 Team

| Name | GitHub | LinkedIn |
|---|---|---|
| Gabriel Jonas | [@Gabriel0Jonas](https://github.com/Gabriel0Jonas) | [Gabriel Jonas](https://www.linkedin.com/in/gabriel-jonas-067a542b3/) |
| Heitor Vieira | [@Heitorfsv](https://github.com/Heitorfsv) | [Heitor Vieira](https://www.linkedin.com/in/heitorfvieira/) |
| Isadora Bastos | [@IsadoraPBastos](https://github.com/IsadoraPBastos) | [Isadora Bastos](https://www.linkedin.com/in/isadora-bastos-1b5a61343/) |
| Mateus Ernesto | [@MateusErnesto](https://github.com/MateusErnesto) | [Mateus Ernesto](https://www.linkedin.com/in/mateusaernesto/) |
| Yuri Reis | [@YReis01](https://github.com/YReis01) | [Yuri Gabriel Machado Dos Reis](https://www.linkedin.com/in/yuri-gm-reis/) |

### ✅ Academic validation

The results calculated by the application were reviewed and approved by Statistics professor João Carlos dos Santos, who teaches the course, attesting that the implemented methods and formulas are correct.
