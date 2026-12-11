# Analise-de-Partidas-de-Futebol-Masculino-e-Feminino
Segundo projeto final da disciplina Estatística Aplicada à Computação, os relátorios estão escritos em jupyter notebook, contendo todos os códigos, resultados e análises realizadas no projeto.  

Em seguida, o contexto e o relaório completo do projeto:

Projeto 2: Análise de Partidas de Futebol Masculino e Feminino
Você trabalha como estagiário de dados para o setor de jornalismo esportivo em um grande portal online,
especializado em análises e reportagens de futebol. O departamento acompanha partidas internacionais
de futebol masculino e feminino há anos e tem a sensação de que há mais gols nos jogos internacionais
femininos do que nos masculinos. Isso daria uma matéria investigativa interessante que os assinantes
certamente vão adorar, mas seu chefe afirmou que você precisa fazer um teste de hipótese estatístico válido
para ter certeza!
Ao definir o escopo do projeto, você reconhece que o esporte mudou muito ao longo dos anos, e o
desempenho provavelmente varia bastante conforme o torneio. Por isso, decide limitar os dados da análise
apenas às partidas oficiais da FIFA World Cup (sem incluir eliminatórias) desde 2002-01-01.
Você cria dois conjuntos de dados com os resultados de todas as partidas internacionais oficiais de futebol
masculino e feminino desde o século XIX, obtidos por raspagem de uma fonte online confiável. Esses dados
estão armazenados em dois arquivos CSV: women_results.csv e men_results.csv.
A pergunta que você quer responder é:
“Há mais gols nas partidas internacionais de futebol feminino do que nas de futebol masculino?”
Você assume um nível de significância de 10% e utiliza as seguintes hipóteses nula e alternativa:
• H0
: O número médio de gols marcados nas partidas internacionais de futebol feminino é igual ao do
masculino.
• HA : O número médio de gols marcados nas partidas internacionais de futebol feminino é maior do que o
do masculino.

Instruções
1) Realize um teste de hipótese apropriado para determinar o p-valor e, assim, o resultado de rejeitar ou não
rejeitar a hipótese nula de que o número médio de gols marcados em partidas internacionais femininas
é o mesmo que em partidas masculinas. Use um nível de significância de 10%.
2) Para esta análise, use partidas oficiais da FIFA World Cup desde 2002-01-01, e assuma também que cada
partida é totalmente independente, ou seja, o momento/forma do time é ignorado.
3) O p-valor e o resultado do teste devem ser armazenados em um dicionário chamado result_dict no
formato:
a) result_dict = {"p_val": p_val, "result": result}
onde p_val é o p-valor e result é a string “fail to reject” ou “reject”, dependendo do resultado do teste.
