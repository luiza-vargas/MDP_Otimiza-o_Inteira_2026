# MDP aplicado ao SVRP — Roteamento de Veículos com Demandas Estocásticas

Projeto desenvolvido na disciplina de Otimização Inteira (2026).

## Sobre o projeto

Implementação computacional de um Processo de Decisão de Markov (MDP) aplicado ao Problema de Roteamento de Veículos com Demandas Estocásticas (SVRP), baseada no artigo:

> DROR, M.; LAPORTE, G.; TRUDEAU, P. (1989). *Vehicle routing with stochastic demands: properties and solution frameworks*. Transportation Science, 23(3), 166–176.

As demandas dos clientes são reveladas somente quando o veículo chega às respectivas localidades. Considera-se um único veículo com capacidade limitada, um depósito e atendimento parcial com retomada posterior (preemptivo). O objetivo é minimizar a distância total esperada percorrida, resolvendo o MDP por iteração de valor.

## Modelo

Estado: `s = (r, l, x₁, …, xₙ)`, em que `r` é a localização atual (0 = depósito), `l` é a carga disponível e `xᵢ` é a demanda restante do cliente `i`. O valor `xᵢ = -1` indica demanda ainda não revelada.

Equação de Bellman:
V(s) = min_{d ∈ D(s)} { c(s,d) + Σ_{s'} P(s'|s,d) · V(s') }

text

Estado inicial: `s₀ = (0, Q, -1, …, -1)`. Estado terminal: `s* = (0, Q, 0, …, 0)`.

## Implementação

O código está organizado nas seguintes funções:

| Função | Descrição |
|---|---|
| `setup()` | Configura os parâmetros da instância. |
| `is_terminal()` | Verifica se o estado terminal foi alcançado. |
| `actions()` | Gera as ações admissíveis em cada estado. |
| `transitions()` | Calcula estados seguintes, custos e probabilidades. |
| `reachable()` | Enumera os estados alcançáveis a partir de `s₀`. |
| `value_iteration()` | Resolve o MDP por iteração de valor. |
| `policy()` | Extrai a política de decisão a partir de `V`. |
| `simulate()` | Estima o custo médio de uma política por Monte Carlo. |
| `baseline()` | Política fixa de referência (ordem crescente de índice). |
| `gerar_instancia()` | Gera coordenadas aleatórias e matriz de distâncias euclidianas. |
| `executar_instancia()` | Pipeline completo: gera, resolve e simula as duas políticas. |

## Experimentos

Três experimentos, com sementes 1 a 5 e 5.000 simulações por política e por instância.

**1. Número de clientes** — `n ∈ {2, 3, 4, 5}`, `Q = 5`, distribuição padrão `{1: 0.3; 2: 0.4; 3: 0.3}`. Avalia estados alcançáveis, iterações, tempo e custo esperado.

**2. Capacidade do veículo** — `Q ∈ {3, 5, 7, 9, 12}`, `n = 3`, distribuição padrão. Avalia custo esperado e esforço computacional.

**3. Distribuição das demandas** — `n = 3`, `Q = 5`, com três cenários:

| Cenário | Demanda 1 | Demanda 2 | Demanda 3 |
|---|---|---|---|
| Baixa | 0,7 | 0,2 | 0,1 |
| Uniforme | 1/3 | 1/3 | 1/3 |
| Alta | 0,1 | 0,2 | 0,7 |

## Política de referência

A política obtida pelo MDP é comparada com uma política fixa (`baseline`) que visita os clientes pendentes em ordem crescente de índice, atende a quantidade possível e retorna ao depósito quando a carga se esgota ou quando não há mais clientes pendentes. É uma regra de comparação, não uma heurística da literatura nem uma política ótima.

## Tecnologias

Python · NumPy · Pandas · Matplotlib · Jupyter Notebook · Google Colab

## Como executar

```bash
git clone https://github.com/luiza-vargas/MDP_Otimiza-o_Inteira_2026.git
cd MDP_Otimiza-o_Inteira_2026
pip install -r requirements.txt
Abra MDP.ipynb no Jupyter Notebook ou no Google Colab e execute as células na ordem apresentada.

Referência
DROR, M.; LAPORTE, G.; TRUDEAU, P. Vehicle routing with stochastic demands: properties and solution frameworks. Transportation Science, v. 23, n. 3, p. 166–176, 1989.
