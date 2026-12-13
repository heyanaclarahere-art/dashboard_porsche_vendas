# dashboard_porsche_vendas
Performance de vendas da Porsche.

## 1. Perguntas de negócio

Foram escolhidas três perguntas principais para apresentar na dashboard

**1. Quais modelos geraram mais receita?**
Com essa pergunta é possível identificar quais modelos tem maior contribuição financeira para as vendas.

**2. Quais cidades tiveram mais vendas?**
O objetivo é identificar as regiões com maior volume de vendas e pensar em possíveis estratégias para aumentar as vendas em regiões com menor volume.

**3. Como as vendas se distribuem por situação de entrega?**
Essa análise permite acompanhar o andamento das entregas e identificar a quantidade de veículos em cada situação.


## 2. Prompt e desenvolvimento

**Prompt inicial:**
Utilizando o recurso de canvas, renderize uma dashboard em html ao lado.

**Filtros:**
- Modelo da Porsche;
- Model Year;
- City;
- Pay Method.

**Perguntas de negócio e KPIs:**
- Quais modelos geraram mais receita?
- Quais cidades tiveram mais vendas?
- Como as vendas se distribuem por situação de entrega?

**UI e UX:**

Basear-se no site oficial da Porsche Brasil. Desenvolver um design sofisticado e automobilístico.

### Alterações realizadas até a versão final

Durante o desenvolvimento, foram feitas solicitações adicionais para aprimorar o visual, a apresentação dos dados e a funcionalidade da dashboard.

**1. Melhorias visuais:**
- Tornar o layout mais atrativo esteticamente.
- Expandir o cabeçalho e incluir uma imagem do Porsche 911 Dakar.
- Retirar a imagem do canto superior esquerdo.
- Aumentar o contraste entre o fundo e as informações.
- Aumentar o tamanho das fontes.
- Alterar a paleta de cores para branco e azul-marinho, com detalhes em vermelho e amarelo, em harmonia com o Porsche 911 Dakar.

**2. Melhorias nas análises:**
- Limitar a visualização do gráfico de receita aos 10 modelos com mais de uma unidade vendida, para evitar excesso de informações e manter a dashboard visualmente organizada. Os modelos com apenas uma unidade vendida continuam sendo considerados nos cálculos gerais de vendas e receita.
- Acrescentar um indicador com a quantidade de Porsches vendidos por ano.
- Acrescentar duas novas perguntas de negócio:
  - Tivemos mais vendas de modelos zero-quilômetro ou usados?
  - Qual forma de pagamento foi mais utilizada?
- Exibir a quantidade de unidades vendidas junto à receita por modelo.

**3. Melhorias nos filtros e na interação:**
- Acrescentar um filtro de vendas por ano.
- Garantir que todos os indicadores e gráficos sejam atualizados conforme os filtros selecionados.
- Ao selecionar um ano de venda, listar os modelos Porsche vendidos naquele período.
- Acrescentar o filtro de estado, fazendo com que as opções de cidades correspondam ao estado selecionado.


## 3. Tratamento e preparação dos dados

- Conversão dos campos de preço e ano para o formato numérico.
- Colagem dos dados como valores, garantindo que os valores convertidos fossem mantidos corretamente na planilha.

## 4. Ferramentas utilizadas
Utilizei somente o ChatGPT com Canvas para gerar e aprimorar a dashboard.

## 5. Dashboard publicada
[https://heyanaclarahere-art.github.io/dashboard_porsche_vendas/]

