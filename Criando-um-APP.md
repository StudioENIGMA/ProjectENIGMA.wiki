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

# BaseApp
Agora, precisamos aprofundar no funcionamento da UI, pois a maior parte das nossa aplicações, com pequenas exceções (como o APP de mensagens) precisando acessar nós em outras partes, estarão totalmente dispostas dentro da UI.

