# Análise de Partidas de Futebol Masculino e Feminino

Segundo projeto final da disciplina **Estatística Aplicada à Computação**. Os relatórios foram escritos em **Jupyter Notebook** e reúnem todo o código, os resultados e as análises realizadas.

---

## Contexto

O projeto simula o trabalho de um estagiário de dados no setor de jornalismo esportivo de um grande portal online, especializado em análises e reportagens de futebol. O departamento acompanha partidas internacionais masculinas e femininas há anos e tem a sensação de que **há mais gols nos jogos femininos do que nos masculinos**. Isso daria uma matéria investigativa interessante, mas é preciso um teste de hipótese estatístico válido para confirmar.

Como o esporte mudou muito ao longo dos anos e o desempenho varia conforme o torneio, o escopo foi limitado às **partidas oficiais da FIFA World Cup (sem eliminatórias) desde 2002-01-01**.

### Conjuntos de dados

Dois arquivos CSV com os resultados de todas as partidas internacionais oficiais desde o século XIX, obtidos por raspagem de uma fonte online confiável:

- `women_results.csv`: partidas de futebol feminino
- `men_results.csv`: partidas de futebol masculino

---

## Pergunta de pesquisa

> Há mais gols nas partidas internacionais de futebol feminino do que nas de futebol masculino?

**Nível de significância:** 10% (α = 0,10)

**Hipóteses do enunciado:**
- **H0:** o número médio de gols nas partidas internacionais femininas é igual ao das masculinas.
- **HA:** o número médio de gols nas partidas internacionais femininas é maior do que o das masculinas.

---

## Instruções

1. Realizar um teste de hipótese apropriado para determinar o p-valor e o resultado (rejeitar ou não a hipótese nula), com nível de significância de 10%.
2. Usar apenas partidas oficiais da FIFA World Cup desde 2002-01-01, assumindo que cada partida é totalmente independente (momento/forma do time é ignorado).
3. Armazenar o p-valor e o resultado em um dicionário chamado `result_dict`:

```python
result_dict = {"p_val": p_val, "result": result}
```

onde `p_val` é o p-valor e `result` é a string `"fail to reject"` ou `"reject"`, conforme o resultado do teste.

---

## Resultados

### 1. Comparação da média de gols

Os dados foram filtrados para conter apenas partidas oficiais da FIFA World Cup após 01/01/2002. Nos dois DataFrames foi criada a variável `full_score` (total de gols na partida) para o cálculo da média.

| Grupo | Média de gols por partida | Nº de partidas |
|---|---|---|
| Feminino | 2,98 | 200 |
| Masculino | 2,51 | 384 |

### 2. Teste de hipótese

Foi utilizado o **teste t de Welch** (não assume variâncias iguais entre os grupos), com α = 0,10.

| Métrica | Valor |
|---|---|
| Estatística T | 2,8128 |
| Valor-p | 0,0052 |

**Conclusão:** como o valor-p (0,0052) é inferior ao nível de significância (0,10), **rejeita-se a hipótese nula**.

> **Nota:** no notebook, o teste foi executado na versão bilateral (H1: as médias são *diferentes*), com p = 0,0052. Como a estatística T é positiva (feminino > masculino), o p-valor unilateral correspondente à HA do enunciado seria ≈ 0,0026, o que leva à mesma decisão: rejeitar H0.

### 3. Verificação da normalidade

Foram construídos histogramas do número total de gols nas partidas femininas e masculinas. Ambas as distribuições apresentam **assimetria à direita**, com maior concentração de partidas com poucos gols e menor frequência de partidas com muitos gols.

Também foi aplicado o teste de **Shapiro-Wilk** (α = 0,05):

| Grupo | Estatística | Valor-p |
|---|---|---|
| Feminino | 0,8491 | 3,89e-13 |
| Masculino | 0,9266 | 8,89e-13 |

Ambos os valores-p são inferiores a 0,05, portanto **rejeita-se a hipótese de normalidade** nas duas distribuições. Ainda assim, como as amostras são relativamente grandes (200 partidas femininas e 384 masculinas), o teste t de Welch tende a ser robusto a desvios de normalidade, embora a assimetria observada deva ser considerada na interpretação.

---

## Conclusão

Os resultados indicam que as médias de gols das partidas internacionais femininas e masculinas são diferentes. A análise descritiva mostra que as partidas femininas tiveram média de **2,98 gols**, superior à média de **2,51 gols** das masculinas.

Respondendo à pergunta "Há mais gols nas partidas internacionais de futebol feminino do que nas de futebol masculino?": **sim**, nas partidas oficiais de Copa do Mundo da FIFA desde 2002, os jogos femininos apresentaram média de gols significativamente maior do que os masculinos.

---

## Estrutura do repositório

```
.
├── women_results.csv    # Resultados de partidas femininas
├── men_results.csv      # Resultados de partidas masculinas
├── notebook.ipynb       # Código, resultados e análises
└── README.md
```

> Ajuste os nomes dos arquivos conforme a estrutura real do seu repositório.

## Tecnologias

- Python
- Jupyter Notebook
- pandas, NumPy, SciPy, matplotlib/seaborn

## Como executar

```bash
git clone <url-do-repositorio>
cd <nome-do-repositorio>
pip install pandas numpy scipy matplotlib seaborn jupyter
jupyter notebook
```

Em seguida, abra o notebook e execute as células em ordem.
