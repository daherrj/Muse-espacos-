# Carteira de FIIs

```
Crie um espaço chamado "Carteira de FIIs" para eu controlar minha carteira de fundos imobiliários brasileiros.

O que o espaço deve ter:
- Resumo da carteira: patrimônio atual, DY dos últimos 12 meses e DY on cost (rendimentos de 12 meses divididos pelo preço médio), da carteira inteira, por tipo de fundo e por fundo.
- Gráfico de evolução do patrimônio, do DY e do DY on cost, gravando um ponto a cada atualização de cotações.
- Alocação por tipo (Tijolo, CRI/Papel, FOF etc.) com as proporções ideais visíveis e editáveis, barra de alocação, peso atual, DY, DY on cost e desvio em relação ao ideal. Cada tipo expande para mostrar seus fundos, o peso relativo dentro do tipo e a proporção ideal resultante na carteira toda. Ao mudar a proporção de um tipo, o balanceamento de cada fundo recalcula na hora.
- Tabela de posições com ticker, quantidade, preço médio, preço atual, patrimônio, peso atual, proporção ideal, desvio, DY 12m e DY on cost.
- Status por fundo: Aportando, Pausado, Em observação e Isolado. Fundo isolado sai dos totais e do balanceamento, mas continua visível numa seção separada; voltar o status para outro reinclui o fundo. Pausado/Em observação é só marcador visual.
- Botão de ocultar valores que mascara os valores em R$ e as quantidades de cotas, deixando só as porcentagens visíveis.
- Seção de notícias dos FIIs que eu tenho, com data e fonte.
- Sem botão de excluir fundo: para remover, edito o fundo e zero a quantidade, para ninguém apagar sem querer.
- Preço atual e distribuições dos últimos 12 meses buscados automaticamente (ex.: Yahoo Finance, ticker com sufixo .SA), com atualização manual e automática mensal. Nunca alterar minha quantidade, preço médio, alvos, status ou notas ao atualizar cotações.
- Visual limpo estilo app de iPhone, com menu flutuante que mostra só ícones ao rolar a tela.

Para começar, vou te enviar cada FII com ticker, quantidade de cotas e preço médio (pode ser em texto ou print). Você classifica cada fundo por tipo e segmento, busca preço atual e rendimentos, e monta o espaço. As proporções ideais eu ajusto depois.
Depois de criado, continue me ajudando a alterar o espaço conforme a minha necessidade: se eu pedir uma seção nova, um campo diferente ou uma mudança de visual, ajuste na hora.
```
