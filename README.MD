# 📊 Análise de Receita de Planos Pré-Pagos - Megaline

## 🎯 Objetivo do Projeto

O objetivo principal deste projeto é realizar uma **análise preliminar** do comportamento de clientes e da receita gerada pelos dois planos pré-pagos oferecidos pela operadora de telecomunicações **Megaline**: **Surf** e **Ultimate**.

O departamento comercial da Megaline busca determinar qual dos planos gera maior receita para a empresa, a fim de ajustar o orçamento e a estratégia de publicidade.

## ❓ O Problema de Negócio

A Megaline oferece dois planos pré-pagos com diferentes estruturas de preço:

1.  **Plano Surf:**
    * Tarifa mensal: $20.
    * Incluso: 500 minutos de chamadas, 50 mensagens de texto e 0.5 GB de dados.
    * **Custos adicionais (por unidade extra):**
        * Minuto: $0.03
        * SMS: $0.03
        * GB de Dados: $10

2.  **Plano Ultimate:**
    * Tarifa mensal: $70.
    * Incluso: 3000 minutos de chamadas, 1000 mensagens de texto e 3 GB de dados.
    * **Custos adicionais (por unidade extra):**
        * Minuto: $0.01
        * SMS: $0.01
        * GB de Dados: $7

A análise deve identificar se há uma diferença significativa na receita média mensal gerada por cada plano e, se houver, qual deles é o mais lucrativo.

## 💾 Dados

O projeto utiliza um conjunto de dados de 500 clientes da Megaline. Os dados foram divididos em 5 arquivos CSV e incluem:

* **`megaline_calls.csv`**: Informações sobre as chamadas de cada cliente (duração e hora de início).
* **`megaline_internet.csv`**: Informações sobre o uso de internet (volume e hora de início da sessão).
* **`megaline_messages.csv`**: Informações sobre as mensagens de texto enviadas.
* **`megaline_plans.csv`**: Detalhes dos planos pré-pagos (Surf e Ultimate).
* **`megaline_users.csv`**: Informações demográficas dos clientes (nome, cidade, plano, etc.).

## 🛠️ Metodologia e Passos da Análise

O processo de análise seguiu os seguintes passos principais:

### 1. Pré-processamento e Limpeza de Dados
* **Inspeção Inicial:** Verificação de tipos de dados, valores ausentes e correção de formatos.
* **Tratamento de Dados:** Os minutos e GBs foram arredondados para cima (conforme regra da Megaline para tarifação).

### 2. Agregação de Dados
* **Cálculo de Uso Mensal:** O volume de chamadas (minutos), mensagens (unidades) e internet (GB) foi calculado para cada cliente e para cada mês.
* **Cálculo da Receita Mensal:** Uma função foi criada para calcular a receita total gerada por cada cliente em um determinado mês, considerando a taxa mensal e os custos de uso excedente de cada plano.

### 3. Consolidação
* Todos os dados de uso e receita foram unidos em um único *DataFrame* mestre para facilitar a análise estatística.

### 4. Análise Exploratória de Dados (AED)
* **Distribuição de Uso:** Análise da distribuição de chamadas, mensagens e uso de internet para os clientes de cada plano.
* **Identificação de Outliers:** Observação de clientes com uso extremamente alto ou baixo.

### 5. Teste de Hipóteses Estatísticas
Foram realizados testes de hipóteses estatísticas usando o método **teste t de Student** para verificar as seguintes afirmações:

1.  **Hipótese 1:** A receita média dos usuários dos planos **Ultimate** e **Surf** é diferente.
    * *Hipótese Nula ($H_0$):* A receita média dos usuários do plano Ultimate é igual à receita média dos usuários do plano Surf ($\mu_{\text{Ultimate}} = \mu_{\text{Surf}}$).
    * *Hipótese Alternativa ($H_a$):* A receita média dos usuários dos planos é diferente ($\mu_{\text{Ultimate}} \neq \mu_{\text{Surf}}$).

2.  **Hipótese 2:** A receita média dos usuários na área de Nova York (NY-NJ) é diferente da dos usuários de outras regiões.
    * *Hipótese Nula ($H_0$):* A receita média dos usuários da área NY-NJ é igual à receita média dos usuários de outras regiões ($\mu_{\text{NY-NJ}} = \mu_{\text{Outras}}$).
    * *Hipótese Alternativa ($H_a$):* A receita média dos usuários é diferente ($\mu_{\text{NY-NJ}} \neq \mu_{\text{Outras}}$).

## 💡 Principais Conclusões

O plano ultimate tem um padrão de consumo mais estável, o que torna a receita mais previsivel.

A receita do plano surf tende a variar muito ao longo do ano, tornando-a mais imprevisivel e mais suscetivel a reclamações por cobranças extras.

O teste de hipótese indicou que há diferenças significativas entre a receita dos dois planos, o que faz sentido pois o plano ultimate tem um preço consideravelmente maior.

O teste de hipótese indicou que há diferenças significativas entre a media de receita dos usuarios de NY-NJ, o que indica que clientes dessa região tem um padrão de consumo diferente. Caberia analisar os motivos pelos quais esses padrões são diferentes e planejar uma estrategia de mercado baseada nessa pesquisa.

 💻 Tecnologias

* **Linguagem:** Python
* **Bibliotecas:**
    * `pandas`
    * `numpy`
    * `math`
    * `scipy.stats` (para testes estatísticos)
* **Ambiente:** Jupyter Notebook

## 🤝 Autor

[Erick John Fernandes de Araujo]
[linkedin.com/in/erickjohn-da]