# Análise de Dados – Loja de Roupas

## 1. Apresentação do projeto

Este projeto foi desenvolvido com o objetivo de analisar os dados de uma loja de roupas, identificando padrões de vendas, comportamento dos clientes e oportunidades de melhoria para o negócio.

## 2. Base de dados

A base de dados utilizada contem 428 registros e 8 colunas relacionadas aos pedidos realizados na loja.
A base apresenta informações sobre:
- Identificação dos pedidos;
- Data da compra;
- Canal de venda;
- Cidade;
- Utilização de cupom;
- Quantidade de itens;
- Valor total da compra;
- Avaliação dos clientes.

## 3. Perguntas investigadas

A análise buscou responder às seguintes perguntas:

1. Clientes que usam cupom gastam mais ou menos?
2. Qual canal de venda apresenta maior faturamento?
3. Qual cidade apresenta maior volume de vendas?
4. Qual canal de venda apresenta as melhores avaliações dos clientes?

## 4. Preparação e tratamento dos dados

A base original foi preservada e uma cópia foi utilizada para o tratamento.
Foram realizadas as seguintes etapas:
- Remoção de 8 registros duplicados;
- Padronização dos nomes dos canais de venda;
- Padronização dos nomes das cidades;
- Padronização das respostas sobre utilização de cupons;
- Verificação dos formatos das datas;
- Identificação de valores ausentes nas avaliações;
- Verificação de valores extremos nos totais das compras.

Após o tratamento, a base passou a conter 420 registros e 8 colunas. Os 40 valores ausentes na coluna de avaliação foram mantidos, sem preenchimento artificial.

## 5. Principais resultados
- **Uso de cupom:** os clientes sem cupom apresentaram maior média de gastos, enquanto os clientes com cupom apresentaram mediana ligeiramente maior.
- **Faturamento por canal:** o Instagram apresentou o maior faturamento, totalizando R$ 60.094,08.
- **Volume de vendas por cidade:** São Luís apresentou a maior quantidade de pedidos, com 259 registros.
- **Avaliações por canal:** o WhatsApp apresentou a maior média de avaliações, aproximadamente 4,21.

## 6. Teste de hipótese

Foi utilizado o teste de Mann-Whitney para comparar os valores das compras dos clientes que utilizaram cupom com os daqueles que não utilizaram.

O valor-p encontrado foi de aproximadamente 0,0457. Considerando o nível de significância de 5%, rejeitou-se a hipótese nula, indicando evidências de diferença estatisticamente significativa entre as distribuições dos valores das compras dos dois grupos.

## 7. Conclusão

A análise permitiu identificar diferenças no comportamento de compra dos clientes, além de destacar o Instagram como principal canal em faturamento, São Luís como a cidade com maior volume de pedidos e WhatsApp como o canal com melhor média de avaliações.

Os resultados podem auxiliar a loja na tomada de decisões relacionadas às estratégias de vendas, promoções e atendimento ao cliente.

## 8. Desenvolvimento do projeto

O projeto foi desenvolvido individualmente com o uso do Python, o que facilitou o tratamento dos dados, a realização dos cálculos estatísticos e a criação de gráficos, tornando o processo mais organizado e automatizado.

## 9. Arquivos do projeto

- `dados/`: contém a base original e a base tratada.
- `analise_loja_roupas.ipynb`: notebook com o código, as análises, os resultados e os gráficos.
- `README.md`: apresentação e documentação do projeto.

## 10. Como executar

Para executar o projeto, é necessário ter Python instalado e as bibliotecas pandas, matplotlib e scipy.

Abra o notebook `analise_loja_roupas.ipynb` em um ambiente compatível com Jupyter Notebook ou VS Code e execute as células em ordem.
## Integrante
- HINGRID MENESES SANTOS
