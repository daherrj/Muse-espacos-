# Medicação

```
Crie um espaço chamado "Medicação" para controlar os meus remédios e me avisar na hora de tomar cada um. É um espaço só para mim, com os meus remédios.

Como cadastro um remédio:
- Eu mando a foto da receita ou da caixinha do remédio. Você lê a foto, extrai nome do remédio, dose (ex.: 50 mg), quantidade por vez (ex.: 1 comprimido) e frequência (ex.: de 8 em 8 horas, ou 1 vez ao dia).
- Antes de salvar, você me mostra o que entendeu e pede minha confirmação. Se a foto estiver borrada ou alguma informação estiver duvidosa, pergunte em vez de chutar — remédio não admite erro.
- Depois pergunte o que a receita não diz: horário da primeira dose do dia, por quantos dias é o tratamento (ou se é uso contínuo), se é antes ou depois de comer, e quantos comprimidos tenho em casa para controlar o estoque.
- Também posso cadastrar falando ou escrevendo, sem foto.

O espaço deve ter:
- Aba "Hoje": tabela do dia simples, com letras grandes e bem legível, mostrando os horários de hoje em ordem, o nome do remédio e a dose. Um botão grande "Tomei" em cada dose; o que já foi tomado fica marcado, a próxima dose fica em destaque e dose atrasada fica sinalizada.
- Avisos na hora: você me manda mensagem no horário de cada remédio, dizendo qual é e a dose, e pergunta se tomei. Se eu não confirmar em 30 minutos, lembre de novo. Se eu responder que tomei, marque na tabela.
- Estoque: contando as doses tomadas, avise quando um remédio estiver acabando — por exemplo, "faltam 3 dias" — para eu comprar antes de faltar. Quando eu comprar uma caixa nova, eu aviso e você atualiza a quantidade.
- Aba "Histórico": registro do que tomei e em que horário, por dia, para eu mostrar ao médico na consulta.
- Aba "Remédios": lista de remédios em uso, com dose, horários e até quando vai cada tratamento; remédio que terminou sai da tabela do dia, mas fica no histórico.
- Exemplo fictício: "Remédio Exemplo 50 mg — 1 comprimido às 08:00". Substitua pelos meus remédios reais; nunca invente medicação.

Regras importantes:
- Nunca altere dose, horário ou frequência por conta própria. Se eu pedir para mudar, confirme comigo antes.
- Se eu esquecer uma dose, não me mande tomar dose dobrada; apenas registre o esquecimento e siga o horário normal, salvo orientação do médico que eu tenha informado.
- Em caso de dúvida sobre o remédio, oriente procurar o médico ou farmacêutico; você organiza e lembra, não prescreve.

Visual:
- Limpo, estilo app de iPhone, com letras grandes, botões grandes e poucos elementos por tela, fácil de usar — a legibilidade vem antes de qualquer enfeite.
- Menu inferior em cápsula de vidro flutuante, bem arredondada e translúcida com blur, tamanho discreto: cada aba com ícone de cerca de 24px e legenda pequena de cerca de 10px embaixo; a aba ativa fica dentro de uma pílula interna translúcida, com ícone e legenda na cor do tema. Alvos de toque de pelo menos 44px e espaçamento inferior do conteúdo para nada ficar escondido atrás do menu. Legível no tema claro e no escuro.

Para começar, peça a foto da minha receita ou da caixinha do primeiro remédio.
Depois de criado, continue me ajudando a alterar o espaço conforme a minha necessidade: se eu pedir uma seção nova, um campo diferente ou uma mudança de visual, ajuste na hora.
```
