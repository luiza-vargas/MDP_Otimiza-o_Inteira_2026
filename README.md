# MDP_Otimiza-o_Inteira_2026
# Processo de Decisão de Markov aplicado ao Problema de Roteamento de Veículos com Demandas Estocásticas
Projeto desenvolvido na disciplina de Otimização Inteira – 2026.

## Sobre o projeto

Este projeto apresenta a implementação computacional de um **Processo de Decisão de Markov (MDP)** aplicado ao **Problema de Roteamento de Veículos com Demandas Estocásticas (Stochastic Vehicle Routing Problem – SVRP)**.

O estudo tem como referência o artigo:

> DROR, M.; LAPORTE, G.; TRUDEAU, P. (1989). *Vehicle routing with stochastic demands: properties and solution frameworks*. Transportation Science, 23(3), 166–176.

O artigo aborda o problema de roteamento de veículos em situações nas quais as demandas dos clientes são aleatórias e não são conhecidas antecipadamente. A partir desse contexto, este projeto desenvolve uma implementação computacional baseada em Processos de Decisão de Markov, utilizando a técnica de **iteração de valor (Value Iteration)** para determinar uma política de decisões que minimize o custo esperado de deslocamento.

Considera-se um único veículo com capacidade limitada, um depósito e um conjunto de clientes cujas demandas são reveladas somente quando o veículo chega às respectivas localidades.

O objetivo é minimizar a distância total esperada percorrida pelo veículo, considerando a incerteza associada às demandas dos clientes.

## Descrição do problema

No Problema de Roteamento de Veículos com Demandas Estocásticas, as demandas dos clientes não são conhecidas previamente. Dessa forma, o planejamento da rota precisa considerar que novas informações serão obtidas ao longo da execução.

O veículo pode precisar retornar ao depósito para reabastecer sua capacidade antes de atender todos os clientes.

O problema é modelado como um Processo de Decisão de Markov, no qual:

- A localização atual do veículo faz parte do estado.
- A carga disponível no veículo é acompanhada ao longo do processo.
- As demandas dos clientes são reveladas quando o veículo chega às suas localidades.
- As decisões determinam se o cliente atual será atendido antes do deslocamento ou se o veículo seguirá para outra localidade.
- Os deslocamentos entre localidades determinam os custos imediatos das transições.

O modelo considera a obtenção tardia de informações sobre as demandas (*late information*) e o atendimento não preemptivo dos clientes (*non-preemptive service*).

## Formulação matemática

Um estado do sistema é representado por:

$$
s=(r,l,x_1,\ldots,x_n)
$$

em que:

- $r$: localização atual do veículo;
- $l$: carga restante no veículo;
- $x_i$: demanda restante do cliente $i$.

O valor $x_i=-1$ representa um cliente cuja demanda ainda não foi revelada. Quando a demanda é conhecida, $x_i$ representa a quantidade ainda não atendida.

O processo de decisão é descrito pela equação de Bellman:

$$
V(s)=\min_{d\in D(s)}
\left\{
c(s,d)+
\sum_{s'}P(s'|s,d)V(s')
\right\}
$$

em que:

- $$V(s)$$ representa o custo esperado mínimo a partir do estado $$s$$;
- $$D(s)$$ é o conjunto de ações admissíveis no estado;
- $$c(s,d)$$ é o custo imediato da decisão;
- $$P(s'|s,d)$$ representa a probabilidade de transição para o estado $$s'$$, dada a decisão $$d$$.

Neste projeto, o custo de deslocamento corresponde à distância entre as localidades.

A solução é obtida por meio do algoritmo de iteração de valor, que atualiza os valores dos estados até atingir um critério de convergência.

## Implementação

O projeto foi desenvolvido em Python e está organizado nas seguintes funções:

| Função | Descrição |
|---|---|
| `setup()` | Configura os parâmetros da instância do problema. |
| `is_terminal()` | Verifica se o estado terminal foi alcançado. |
| `actions()` | Gera as ações admissíveis em cada estado. |
| `transitions()` | Calcula os possíveis estados seguintes, seus custos e probabilidades. |
| `reachable()` | Enumera os estados alcançáveis a partir do estado inicial. |
| `value_iteration()` | Resolve o MDP por meio da iteração de valor. |
| `policy()` | Extrai a política de decisão a partir dos valores dos estados. |
| `simulate()` | Estima o custo médio por meio de simulações. |
| `baseline()` | Implementa uma política fixa de referência. |
| `gerar_instancia()` | Gera localizações aleatórias para os clientes e a matriz de distâncias. |
| `executar_instancia()` | Executa uma instância e avalia as políticas obtidas. |

## Experimentos computacionais

Foram realizados três experimentos computacionais para investigar o comportamento do modelo diante de diferentes configurações do problema.

### 1. Variação do número de clientes

O número de clientes é variado entre:

$$
n\in\{2,3,4,5\}
$$

A capacidade do veículo é mantida fixa em $Q=5$.

O experimento investiga a influência do número de clientes sobre:

- Quantidade de estados alcançáveis;
- Número de iterações necessárias para a convergência;
- Tempo computacional;
- Custo esperado de deslocamento.

### 2. Variação da capacidade do veículo

A capacidade do veículo é variada entre:

$$
Q\in\{3,5,7,9,12\}
$$

O número de clientes é mantido fixo em $n=3$.

O objetivo é avaliar como a capacidade do veículo influencia a distância esperada percorrida e o esforço computacional necessário para resolver o problema.

### 3. Variação das distribuições de demanda

São consideradas três distribuições de probabilidade para as demandas dos clientes, com possíveis valores iguais a 1, 2 e 3:

| Cenário | Demanda 1 | Demanda 2 | Demanda 3 |
|---|---:|---:|---:|
| Baixa demanda | 0,7 | 0,2 | 0,1 |
| Demanda uniforme | 1/3 | 1/3 | 1/3 |
| Alta demanda | 0,1 | 0,2 | 0,7 |

O experimento busca avaliar como diferentes distribuições de demanda influenciam o custo esperado de deslocamento.

Para cada configuração, são geradas cinco instâncias aleatórias, utilizando diferentes sementes. Cada política é avaliada por meio de 5.000 simulações por instância.

## Política de referência

A política obtida por meio da iteração de valor é comparada com uma política fixa de referência (*baseline*).

Essa política seleciona os clientes pendentes em ordem crescente de seus índices e retorna ao depósito quando a carga disponível se esgota ou quando não há outros clientes pendentes.

A comparação permite avaliar o desempenho da política obtida pelo MDP em relação a uma regra de decisão mais simples.

A política de referência é utilizada exclusivamente como parâmetro de comparação, não sendo apresentada como uma política ótima ou como uma heurística proposta na literatura.

## Tecnologias utilizadas

- Python
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook
- Google Colab

## Como executar

1. Clone este repositório:

   ```bash
   git clone https://github.com/SEU-USUARIO/svrp-processo-decisao-markov.git
   ```

2. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

3. Abra o arquivo `svrp_mdp.ipynb` no Jupyter Notebook ou no Google Colab.

4. Execute as células na ordem apresentada para reproduzir os experimentos computacionais.

## Referência bibliográfica

DROR, M.; LAPORTE, G.; TRUDEAU, P. Vehicle routing with stochastic demands: properties and solution frameworks. *Transportation Science*, v. 23, n. 3, p. 166–176, 1989.

## Autoria

**Luiza Claro Vargas**

Graduanda em Ciência e Tecnologia (BCT) – Universidade Federal de São Paulo (UNIFESP).
