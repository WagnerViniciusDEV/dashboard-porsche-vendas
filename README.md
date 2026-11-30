# Dashboard de vendas Porsche

Neste desafio da DIO, construí um painel interativo para investigar 100 vendas. Abra [index.html](./index.html) em um navegador para usar os filtros de modelo, ano do veículo, pagamento, cidade e estado. Os indicadores mostram vendas, receita registrada e ticket médio em USD.

## Perguntas de negócio

| Pergunta | Por que escolhi | Como respondi |
| --- | --- | --- |
| Quais modelos geram mais receita? | Para identificar onde se concentra o valor vendido. | Somei o preço por modelo e mostrei até oito líderes. |
| Quais estados vendem mais? | Para identificar onde se concentra o volume. | Contei os registros por estado e mostrei até oito líderes. |
| Como os clientes pagam? | Para conhecer os meios mais usados. | Contei as vendas por método de pagamento. |

## Preparação dos dados

Usei a [planilha sanitizada da DIO](https://hermes.dio.me/files/assets/8683bed0-cc33-4e06-bca9-04db9c31f9e2.xlsx), na aba **Sanitized**. Extraí os valores das colunas sanitizadas de modelo, ano, preço, pagamento, cidade e estado. Converti o ano em número inteiro e o preço em centavos inteiros. Mantive as 100 vendas, pois os campos utilizados estavam preenchidos e sem marcações INVALID. Excluí do HTML os nomes de clientes e vendedores, IDs, colunas cruas e demais campos sem uso no painel.

## Prompt e decisões

O pedido inicial foi criar e publicar um dashboard HTML com três perguntas de negócio e filtros a partir da planilha. A instrução consolidada ficou assim:

> Monte um dashboard em um único index.html usando os valores sanitizados. Mostre receita por modelo, volume por estado e frequência dos meios de pagamento. Adicione filtros combináveis de modelo, ano do veículo, pagamento, cidade e estado. Atualize os gráficos e os indicadores de vendas, receita e ticket médio juntos. Informe a moeda em USD e mostre uma mensagem quando o recorte estiver vazio. Use fundo grafite, texto claro e destaque coral. Inclua apenas os campos necessários.

Durante a montagem, esclareci que o ano é o do veículo, delimitei os rankings e usei centavos inteiros para agregar valores. Usei o ChatGPT com Codex para gerar os arquivos. A edição no Canvas e a comparação com um agente de skill própria ficaram pendentes.

## Conferência

A base inteira contém 100 vendas e receita registrada de US$ 12.827.800,50. Para reproduzir um recorte, escolha **Boston** no filtro Cidade e compare o resultado com as linhas dessa cidade na planilha. Use **Limpar filtros** para restaurar os totais.

## Publicação

O GitHub Pages está pendente. Para publicar, coloque index.html e README.md na raiz de um repositório público e selecione a raiz da branch principal como origem no GitHub Pages. Após verificar o painel publicado, registre o endereço aqui e envie o link do repositório à DIO.
