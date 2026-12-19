# Carteira de FIIs

```
Crie um espaço chamado "Carteira de FIIs" para eu controlar minha carteira de fundos imobiliários brasileiros.

O que o espaço deve ter:
- Aba "Início" com o resumo da carteira: patrimônio atual, DY dos últimos 12 meses e DY on cost (rendimentos de 12 meses divididos pelo preço médio), da carteira inteira, por tipo de fundo e por fundo; e gráfico de evolução do patrimônio, do DY e do DY on cost, gravando um ponto a cada atualização de cotações.
- Alocação por tipo (Tijolo, CRI/Papel, FOF etc.) com as proporções ideais visíveis e editáveis, barra de alocação, peso atual, DY, DY on cost e desvio em relação ao ideal. Cada tipo expande para mostrar seus fundos, o peso relativo dentro do tipo e a proporção ideal resultante na carteira toda. Ao mudar a proporção de um tipo, o balanceamento de cada fundo recalcula na hora.
- Aba "Carteira" com a tabela de posições: ticker, quantidade, preço médio, preço atual, patrimônio, peso atual, proporção ideal, desvio, DY 12m e DY on cost.
- Status por fundo: Aportando, Pausado, Em observação e Isolado. Fundo isolado sai dos totais e do balanceamento, mas continua visível numa seção separada; voltar o status para outro reinclui o fundo. Pausado/Em observação é só marcador visual, não muda nenhum cálculo.
- Aba "Proventos" com os rendimentos já recebidos, por mês e por fundo, a partir dos extratos que eu enviar.
- Aba "Notícias" com notícias dos FIIs que eu tenho, com data e fonte.
- Botões no topo: "Atualizar cotações", "Adicionar fundo" e "Ocultar valores" (mascara os valores em R$ e as quantidades de cotas, deixando só as porcentagens visíveis). No celular, os três ficam lado a lado numa linha só, com ícone em cima e legenda pequena embaixo, sem quebrar de linha.
- Sem botão de excluir fundo: para remover, edito o fundo e zero a quantidade, para ninguém apagar sem querer.
- Preço atual e distribuições dos últimos 12 meses buscados automaticamente (ex.: Yahoo Finance, ticker com sufixo .SA), com atualização manual e automática mensal. Nunca alterar minha quantidade, preço médio, alvos, status ou notas ao atualizar cotações.
- Exemplo fictício de posição: "XXXX11 — 100 cotas, preço médio R$ 10,00". Substitua pelos meus dados reais quando eu enviá-los; não invente fundos nem valores.

Visual:
- Limpo, estilo app de iPhone (fonte do sistema, superfícies agrupadas, cartões de vidro transparente sobre fundo suave).
- Cor do tema: verde (grupo "dinheiro").
- Menu inferior em cápsula de vidro flutuante, bem arredondada e translúcida com blur, tamanho discreto: cada aba com ícone de cerca de 24px e legenda pequena de cerca de 10px embaixo; a aba ativa fica dentro de uma pílula interna translúcida, com ícone e legenda na cor do tema (verde). Alvos de toque de pelo menos 44px e espaçamento inferior do conteúdo para nada ficar escondido atrás do menu. Legível no tema claro e no escuro.

Para começar, vou te enviar cada FII com ticker, quantidade de cotas e preço médio (pode ser em texto ou print). Você classifica cada fundo por tipo e segmento, busca preço atual e rendimentos, e monta o espaço. As proporções ideais eu ajusto depois.
Depois de criado, continue me ajudando a alterar o espaço conforme a minha necessidade: se eu pedir uma seção nova, um campo diferente ou uma mudança de visual, ajuste na hora.
```
