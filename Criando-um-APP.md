# Estrutura da `game_screen`
Para criar um aplicativo, primeiro vamos discutir a estrutura do jogo como um todo

<img width="273" height="478" alt="image" src="https://github.com/user-attachments/assets/46508f29-2331-4080-b879-f5efa4ab1307" />

A tela do jogo é dividida em 3 componentes principais:
- UI
- EventHandler
- StoryDirector

## UI
Esse é o componente que carrega grande parte da lógica do jogo, assim como a interface, aqui temos o sistema de notificações, aplicativos, botões da tela principal, etc.

## EventHandler
Dentro do EventHandler temos a lógica que envolve eventos estáticos do jogo, como a lógica de iniciar e finalizar um dia, eventos relacionados à timers, como o relógio do jogo e sinalizar os demais nós a cada 1 segundo que o tempo está passando.

## StoryDirector
Por fim, aqui temos a direção do jogo, cuidando da ordem em que as mensagens serão enviadas e o funcionamento de como a história progride considerando as respostas das mensagens e demais condições.

# UI
Agora, precisamos aprofundar no funcionamento da UI, pois a maior parte das nossa aplicações, com pequenas exceções (como o APP de mensagens) precisando acessar nós em outras partes, estarão totalmente dispostas dentro da UI.

O nó UI possui:
- Tela inicial do celular
- Aplicativo genérico onde qualquer aplicativo vai ser renderizado
- Tela de visualização de notificações
- Tela de fim do dia

Para criação do aplicativo vamos precisar alterar ativamente os dois primeiros itens e fazer uma breve comunicação com o sistema de notificações (caso nosso aplicativo tenha que apresentar notificações push).

O passo a passo que seguiremos durante essa criação é:
1. Criar botão na tela inicial do celular
2. Criar tela específica do nosso aplicativo
3. Conectar tela específica do nosso aplicativo específico ao aplicativo base, `BaseApp.tscn`
4. Se necessário, conectar sistema de notificações

Aqui vale ressaltar a forma como faremos toda essa comunicação entre telas, o princípio que adotaremos é o padrão de projetos mais comum para programação em Godot, "Signal up, call down", isto é, nenhum nó tem consciência de nós pais, irmãos e avôs (acima e ao lado na hierarquia), mas tem total conhecimento de nós filhos. Isso é feito para evitar que nossas implementações se tornem fortemente acopladas, ao utilizarmos sinais sempre que nos referimos a um nó acima, permitimos que o nó sinalizante seja movido para outra parte do jogo sem perder sua funcionalidade.