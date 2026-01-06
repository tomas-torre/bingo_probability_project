# Bingo Probability Project

Este repositório contém um projeto de análise estatística e simulação computacional focado em jogos de Bingo. 
O objetivo principal é calcular as probabilidades de vitória, a distribuição de turnos necessários para completar uma cartela e o impacto do número de participantes na dinâmica do jogo.

## O Caso Real (Inspiração)

Este projeto foi desenvolvido para simular e analisar um evento específico do qual participei em uma cidade vizinha: uma rifa beneficente organizada por uma igreja local.

**O cenário do evento era:**
* **Número de Jogadores:** ~400 pessoas/cartelas.
* **Total de Bolas:** 75.
* **Condição de Vitória:** Cartela Cheia (Blackout).

A dúvida que motivou o código foi: *Em um cenário com tantos jogadores, qual a probabilidade real de alguém completar a cartela em "X" turnos? Quão rápido o jogo tende a acabar quando temos 400 competidores?*


## Sobre o Projeto

O projeto utiliza simulações de **Monte Carlo** para modelar o comportamento de sorteios de Bingo, no cenário da inspiração, através de milhares de iterações.

O script gera dados sobre:
* **Expected Value (EV):** O número médio de rodadas para completar uma linha ou cartela cheia.
* **Distribuição de Probabilidade:** Curvas que mostram a chance de "Bater o Bingo" em cada turno.
* **Análise de Concorrência:** Como a probabilidade de vitória individual diminui e a velocidade do jogo aumenta conforme mais jogadores entram na sala.

---

## Funcionalidades

- Geração de cartelas aleatórias seguindo padrões oficiais.
- Simulação de sorteios automáticos (sem reposição).
- Plotagem de histogramas e gráficos de densidade (PDF) e acumulada (CDF).

---

## Bibliotecas

O projeto foi construído utilizando:

* **NumPy**: Processamento numérico e geração de matrizes de cartelas.
* **Pandas**: Manipulação de dados das rodadas simuladas.
* **Matplotlib / Seaborn**: Visualização estatística dos resultados.

---

## Conceitos Matemáticos

A lógica de simulação baseia-se na **Distribuição Hipergeométrica**, uma vez que os números são sorteados sem reposição. A probabilidade de obter $k$ acertos em $n$ sorteios, dado um total de $N$ bolas e $M$ números na cartela, é modelada por:

$$P(X = k) = \frac{\binom{M}{k} \binom{N-M}{n-k}}{\binom{N}{n}}$$
