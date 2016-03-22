Welcome to the protocols wiki!
# Protocolos de Docking

Qual o objetivo do docking?
1. Virtual screening
2. Pose prediction
3. ~~Cálculo de energia~~ (não use o score do docking)

## Recomendações gerais

1. Proteínas com ligante são melhores que proteínas apo
2. Quanto maior a semelhança da molécula a ser docada com o ligante da estrutura, maior a probabilidade de sucesso
3. A utilização de um ensemble de estruturas proteícas, de preferência com ligantes diversos, aumenta a qualidade dos resultados
4. Todas as estruturas do ensemble são utilizadas no docking, então selecione as estruturas mais relevantes (o surflex utiliza no máximo 50 estruturas por job, ele também permite fazer um clustering das estruturas de acordo com a conformação do sítio de ligação)
5. 

### Preparação 