# Mini Projeto SCTEC - AED Base Varejo
Essa Análise Exploratória de Dados (AED) contempla uma etapa de avaliação do curso Visualização de Dados e Business Intelligence do SCTEC.
Nela, são observados dados de um determinado período de compras de clientes, com variáveis como categoria de produto, número de nota, gênero do cliente e estado civil do cliente.
## Objetivos
* Analisar a qualidade e usabilidade dos dados
* Tratar dados nulos ou duplicados
* Descobrir o período de compras no qual os dados foram coletados
* Identificar qual gênero realiza mais compras
* Identificar qual a categoria de produto mais comprada
* Realizar uma análise estatística relacionada com a quantidade de filhos dos clientes
## Dados
No dataset encontram-se dados relacionados à:
* Data da compra
* Número da nota
* Número do cliente
* Gênero do cliente
* Estado civil do cliente
* Número de filhos do cliente
* Classe do cliente
* Código do produto
* Categoria do produto
* Nome do produto
## Tratamento dos dados
Foram realizados os seguintes procedimentos nos dados:
* Identificação dos tipos de dados
* Verificação de dados nulos e inexistentes
* Exclusão de quatro colunas que não continham dados
* Alteração do nomes das colunas
* Conversão da coluna data para datetime
* Alteração do índice numérico dos estados civis para legenda nominal
* Substituição dos dados #N/D por "Não identificado"
* Remoção de linhas duplicadas
## Análise estatística da coluna de número de filhos dos clientes
Para realizar essa análise, foi gerada uma variável (clientes), que contém apenas uma ocorrência por cliente. Assim, evitou-se que clientes com múltiplas compras fossem contabilizados mais de uma vez, tornando a análise mais representativa.
Foram obtidos os seguintes resultados:
* Contagem: 1000, refere-se ao número de valores não nulos daquela coluna
* Média: 1,14 filhos por cliente
* Desvio padrão: 1,41, o que indica uma variação considerável: enquanto alguns clientes não possuem filhos, outros possuem vários
* Mínimo: 0, alguns clientes não possuem filhos
* Primeiro quartil e mediana: 0, quer dizer que pelo menos 50% dos clientes não possuem filhos
* Terceiro quartil: 2, significa que 75% dos clientes têm até 2 filhos.
* Máximo: 4, representa o número máximo de filhos encontrado.
## Análise exploratória dos dados
### Análise de compras por gênero
Observou-se que mulheres compraram mais que homens durante o período estudado. Na análise gráfica podemos observar que a diferença não foi muito significativa.
### Análise de compras por estado civil
Nota-se que as pessoas separadas realizaram mais compras, seguidos dos solteiros, divorciados e casados. Os viúvos ficaram com uma pequena porcentagem, apenas 2,7%. Possível observar no gráfico de pizza plotado no arquivo.
### Análise da categoria mais vendida
Os alimentos ficaram na liderança, seguidos de higiene e limpeza. Os menos consumidos foram acessórios e produtos PET. Também facilitando a observação, foi criado um gráfico de barras.
## Projeto
Os arquivos que compõem o mini projeto são:
* base_varejo.csv
* mini_projeto_base_varejo.ipynb
* README_TassianaGulias_T3.md

## Observação
Foram utilizados recursos de inteligência artificial para a plotagem dos gráficos na análise exploratória.