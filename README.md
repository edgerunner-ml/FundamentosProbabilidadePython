# Fundamentos de Probabilidade com Python

Repositório dedicado ao estudo prático e teórico de conceitos fundamentais de probabilidade utilizando Python, `NumPy`, `SciPy` (`scipy.stats`) e `Matplotlib`. A proposta é explorar como modelar fenômenos aleatórios e observar regularidades estatísticas por meio de simulações e visualizações.

---

## Conteúdo Abordado

Os notebooks reúnem explicações teóricas, fórmulas, visualizações e exemplos práticos divididos na seguinte sequência:

1. **01 — Ensaios de Bernoulli e Distribuição Binomial** (`probabilidade1.ipynb`)

- Modelagem de experimentos binários (sucesso/fracasso, cara/coroa) com `scipy.stats.bernoulli.rvs()`
- Simulação de sequências de ensaios independentes e contagem de sucessos com `scipy.stats.binom.rvs()`
- Simulação de moedas viciadas ajustando o parâmetro de probabilidade de sucesso (`p`, ex.: `p = 0.3`)
- Diferença prática entre os parâmetros `n` (número de tentativas por rodada/bloco) e `size` (quantidade de rodadas/amostras sorteadas)
- Reprodutibilidade de simulações com `random_state` e `numpy.random.seed()`

2. **02 — Função de Massa (PMF) e Distribuição Acumulada (CDF / SF)** (`probabilidade2.ipynb`)

- Cálculo da probabilidade exata de $k$ sucessos em $n$ tentativas com `binom.pmf(k, n, p)`
- Cálculo da probabilidade acumulada de até $k$ sucessos ($P(X \le k)$) com `binom.cdf(k, n, p)`
- Cálculo da probabilidade de cauda superior ($P(X > k)$) com `binom.sf(k, n, p)` (*survival function*)

3. **03 — Valor Esperado, Média e Variância** (`probabilidade3.ipynb`)

- Interpretação de valor esperado e variância para variáveis aleatórias discretas ($E(X) = \sum_{i=1}^{k} x_i p_i$) e para a distribuição binomial ($E(X) = np$ e $\text{Var}(X) = np(1-p)$)
- Cálculo de estatísticas descritivas e momentos da distribuição com `scipy.stats.describe()` e `binom.stats()`
- Ilustração prática da **Lei dos Grandes Números** com gráfico de convergência da média acumulada em lançamentos de moeda

4. **04 — Calculando Probabilidades de Dois Eventos** (`probabilidade4.ipynb`)

- Condições para **independência** de eventos e regra da multiplicação ($P(A \text{ e } B) = P(A) \cdot P(B)$) em lançamentos sucessivos de moeda (`coins.png`, `coins2.png`) e amostragem com `binom.rvs()` e `np.unique()`
- Cálculo de **probabilidade conjunta** para falhas independentes (exemplo de motor e caixa de câmbio)
- Regra da soma para eventos em um baralho de 52 cartas: eventos mutuamente exclusivos ($P(\text{Valete ou Rei})$) e não mutuamente exclusivos ($P(A \text{ ou } B) = P(A) + P(B) - P(A \text{ e } B)$, ex.: $P(\text{Rei ou Copas})$)

5. **05 — Probabilidade Condicional e Eventos Dependentes** (`probabilidade5.ipynb`)

- Mudança de probabilidade quando o espaço amostral é alterado sem reposição no baralho (`condicional.png`, `condicional2.png`)
- Regra da multiplicação para eventos dependentes ($P(A \text{ e } B) = P(A) \cdot P(B \mid A)$) e fórmula da probabilidade condicional ($P(B \mid A) = \dfrac{P(A \text{ e } B)}{P(A)}$)
- Cálculo prático em Python de probabilidade condicional com cartas do baralho (`condicional3.png`, ex.: $P(\text{Vermelha} \mid \text{Valete})$)

6. **06 — Lei da Probabilidade Total** (`probabilidade6.ipynb`)

- Divisão do espaço amostral em partes que não se sobrepõem (`total01.png`)
- Soma das probabilidades conjuntas de cada partição para calcular a probabilidade total (ex.: probabilidade de tirar uma carta de figura somando as interseções com cada naipe: paus, espadas, copas e ouros)

---

## Estrutura do Projeto

```text
.
├── probabilidade1.ipynb       # 01 - Ensaios de Bernoulli, distribuição binomial, moedas viciadas e seeds
├── probabilidade2.ipynb       # 02 - Função de massa (PMF), CDF e survival function (SF)
├── probabilidade3.ipynb       # 03 - Valor esperado, média, variância e convergência da média
├── probabilidade4.ipynb       # 04 - Independência, probabilidade conjunta e regra da soma (A ou B)
├── probabilidade5.ipynb       # 05 - Eventos dependentes e probabilidade condicional
├── probabilidade6.ipynb       # 06 - Partição do espaço amostral e Lei da Probabilidade Total
├── coin-toss.gif              # Imagem ilustrativa complementar
├── far-coin.jpeg              # Imagem ilustrativa de moeda justa
├── coins.png                  # Árvore de possibilidades para dois lançamentos de moeda
├── coins2.png                 # Árvore de lançamentos de moeda com probabilidades conjuntas
├── playing-cards-deck.svg     # Representação do baralho de 52 cartas
├── condicional.png            # Destaque de cartas no baralho para probabilidade condicional
├── condicional2.png           # Alteração do espaço amostral após retirada de carta
├── condicional3.png           # Exemplo visual de probabilidade condicional no baralho
├── total01.png                # Ilustração da Lei da Probabilidade Total
├── expected.png               # Fórmula de valor esperado
├── variance.png               # Fórmula de variância
├── pmf.png                    # Fórmula da função de massa de probabilidade
├── cdf.png                    # Fórmula da função de distribuição acumulada
├── big-brain.gif              # Imagem ilustrativa complementar
└── README.md                  # Documentação do repositório
