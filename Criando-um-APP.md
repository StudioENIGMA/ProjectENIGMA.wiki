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

Antes de seguirmos para o detalhamento de cada um dos passos, vamos abordar um pouco mais essa comunicação entre nós.

## Comunicação entre nós "Signal up call down"
Como dito anteriormente, essa prática permite que nós sejam movidos sem que ele pare de funcionar devido à alteração em seus pais. Essa abordagem trás um único problema, a verbosidade para comunicar nós muito distantes, isso é facilmente visualizado com um exemplo, considere a seguinte simplificação da nossa árvore atual:

<img width="778" height="651" alt="image" src="https://github.com/user-attachments/assets/53d7dc0c-26bc-4cb4-b70d-6b663a78677b" />

Para realizarmos a conexão de um nó presente na área principal do celular precisamos subir a árvore por meio de sinais até atingir um ascendente comum entre os nós inicial e final (nesse caso, MessagesButton e SpecificApp), algo como:

<img width="1349" height="635" alt="image" src="https://github.com/user-attachments/assets/76011e91-c240-436f-ab62-1d9fbd81dfeb" />

PS: Alternativamente, aqui poderíamos emitir o sinal diretamente de DesktopUI para BaseApp, visto que são irmãos, então o sinal poderia ser absorvido por BaseApp.

Podemos ver que isso se torna verboso, visto que precisamos emitir um sinal e propagá-lo até o ancestral comum, o que por vezes passará por diversos nós. Porém, existe uma forma de evitar isso, o meio mais comum utilizado é um [EventBus](https://www.reddit.com/r/godot/comments/1cw7eb8/pros_and_cons_of_eventbus_pattern/).

Nesse texto não abordaremos em profundidade a implementação de um EventBus, mas, em essência, a facilidade permitida pelo EventBus vem acompanhado do risco de se quebrar a responsabilidade única de cada script, por permitir que qualquer script acione eventos globais que não deveriam ser globais. Por esse motivo, por ora, optamos por seguir com um padrão de projeto que não se utiliza de um EventBus, mas sim da versão verbosa de "Signal up, call down", o que facilita na padronização de código escrito por todos trabalhando no projeto.

Temos um único script que, por motivos de consistência, quebra esse padrão de local > global, esse sendo o script `GameData`. Neste script são tratados  enums (nomes de aplicativos, grupos de aplicativos, etc), constantes globais (horário atual e aplicativos baixados) e demais dados que precisam ser coerentes em todo o aplicativo e possívelmente devem ser salvos. Utilize com consciência os dados aqui presentes e pense se o que se pretende armazenar aqui pode antes ser trabalhado de forma local.

Por fim, isso não é necessariamente tão verboso quanto parece (e quanto fiz parecer no exemplo), pois quando um nó possui consciência da existência dos nós abaixo ele pode acessar o sinal sem a necessidade de propagação dele nó por nó. Apenas se é verboso de fato essa comunicação quando os nós são cenas instanciadas em tempo de execução e que o nó ancestral não consegue acessá-lo facilmente, precisando propagar o sinal até um nó que o ancestral tenha conhecimento. Mais abaixo, quando tratarmos de notificações, veremos um exemplo no qual um sinal é emitido diretamente do aplicativo específico para a UI, sendo sua preocupação apenas propagá-lo dentro do aplicativo.

## Implementação

### Criar botão na tela inicial do celular

Essa é uma etapa simples, bastando acessar a cena principal, `game_screen.tscn` e alterar o nó `UI/DesktopUI/AppsUI`, duplicando um dos botões existentes e criando uma conexão no script `scripts\utils\desktop_ui.gd`, esse mesmo script já possui código para os demais botões, basta replicar o que lá está feito para seu novo botão.

<img width="248" height="292" alt="image" src="https://github.com/user-attachments/assets/18489b31-360c-4c75-a7df-87293170ae13" />

Além disso, nesse mesmo script citado acima temos uma função chamada `_get_app_button`, aqui devemos associar nosso aplicativo à uma variável dentro de `GameData.App`, além de definir o nome do aplicativo em `GameData.apps_name` e seus dados em `GameData.apps_data`.

<img width="823" height="586" alt="image" src="https://github.com/user-attachments/assets/31663c00-f345-49b3-a21a-76e364ed9d00" />

### Criar tela específica do nosso aplicativo

Aqui devemos criar uma cena e desenhar a tela do nosso aplicativo, para isso, NÃO é necessário desenhar a barra superior do aplicativo (botões de fechar, voltar, bateria e relógio) e nem o background da cena. Isso acontece pois nosso `BaseApp` já define todos esses fatores, tendo também uma região chamada de `AppSpecificScreen` onde nosso aplicativo será renderizado

<img width="592" height="544" alt="image" src="https://github.com/user-attachments/assets/136b840f-dd87-45db-ba77-4a4d15925391" />

Ao criar a cena do seu aplicativo você deve priorizar a utilização de nós do tipo `Control`, raras exceções são necessárias, como para emissão de sons com um `AudioListener2D` ou ao utilizar um `Timer`, mas quase todas as demais funções possuem um `Control` capaz de realizá-la. Para inspiração na criação de telas a própria cena `BaseApp.tscn` pode ser visualizada, mas em geral:
- Não altere o atributo `layout.transform.position` dos nós manualmente, isso pode causar problemas ao integrar diferentes telas
  - Em vez disso, utilize containers como `MarginContainer` para criar margens, `HBoxContainer` e `VBoxContainer` para elementos paralelos, e posicione as margens entre si utilizando anchors.
- O nó raíz do seu aplicativo deve ter tamanho 1080 x 2160, que é o tamanho da tela destinado ao aplicativo específico
- Utilize tamanhos consistentes para os elementos da sua cena, no geral, múltiplos de 5 ou 10 do total da tela (1080 x 2400) ou potências de 2
  - Isso permite uma maior consistência entre as diversas telas do app, evitando valores pouco significativos

<img width="255" height="116" alt="image" src="https://github.com/user-attachments/assets/e5127cc3-8663-48be-bfcc-94db2ebc6cd5" />

No fim, a maioria dos apps que você deverá criar serão simples, dado que a maior parte da tela já está implementada no `BaseApp`. Acima temos como exemplo o aplicativo de mensagens, `messages_app_chat.tscn`, consistindo de um nó raíz para se adequar ao tamanho estabelecido, um `ScrollContainer` que permite scrollar as mensagens presentes na `VBoxContainer` MessagesList e uma `HBoxContainer` que armazena as opções de resposta na parte inferior da tela.

<img width="522" height="518" alt="image" src="https://github.com/user-attachments/assets/2f07704a-fdde-4214-82e4-258ccd339b42" />

Acima está outro exemplo de tela, dessa vez do aplicativo de configurações, `settings_app.tscn`, junto de sua prévia de visualização. Apesar de aparentar ser mais complicado, a premissa é a mesma, com um nó raíz que estabelece o tamanho máximo da tela, um `CenterContainer` que cria a distância que vemos na pré-visualização entre os elementos e o retângulo laranja, um `VBoxContainer` para listar todos os botões de cada configuração, separados por `MarginContainer`s.

Aproveitando a oportunidade, o que é um aplicativo? Aplicativos na organização atual do nosso projeto são quase quaisquer telas mostradas, sendo agrupadas por `MainApp`, como veremos ao integrar nosso recém-criado aplicativo ao `BaseApp`.

### Conectar tela específica do nosso aplicativo específico ao aplicativo base, `BaseApp.tscn`

#### O que são aplicativos e como criar sub-telas para os aplicativos

Ao analisar o script `base_app.gd` você verá uma variável chamada `open_apps`. Aqui, armazenamos uma pilha dos aplicativos abertos, onde cada entrada é uma tupla (Como Godot não suporta tuplas, usamos um `Dictionary` com chaves "MainApp" e "SubScreen") que armazena a tela que está aberta e a qual aplicativo ela está relacionada.

Retomando o discutido anterior, podemos considerar quase qualquer tela como um aplicativo, visto que relacionamos ela à um `GameData.App`, mas temos dois tipos de aplicativos:
- Um MainApp é o aplicativo que pode realmente ser aberto a partir do menu, instalado na loja, atualizado, etc
- Uma SubScreen é uma forma de aproveitar o código criado para ser utilizado pelos aplicativos do tipo MainApp na criação de telas aninhadas dentro de um MainApp

Os botões de `back_button` e `close_app_button` nada mais são do que uma função que itera essa pilha, removendo o último elemento (`back_button`) e tornando visível a penúltima SubScreen ou removendo todos os últimos N elementos que possuem o mesmo MainApp associado (`close_app_button`).

Como exemplo, podemos ver que a variável `apps_name` está dividida por comentários de acordo com o MainApp associado a cada aplicativo

<img width="327" height="216" alt="image" src="https://github.com/user-attachments/assets/5d5e9db4-49e5-42ef-85da-be7d414223bb" />

Essa conexão entre MainApp e SubScreen é feita por meio do sinal `subscreen_open_requested`, por exemplo, no script `messages_app_home.gd`, ao clicar em uma `ConversationRow` é requisitado que o chat com o NPC seja aberto, isso é feito por meio de um sinal enviado para o BaseApp e que sobrepõe o MainApp com a SubScreen desejada:

<img width="615" height="100" alt="image" src="https://github.com/user-attachments/assets/21d239aa-d9a3-47d6-ad22-db213b419739" />

#### Criando a conexão
Para criação da conexão do aplicativo com o BaseApp devemos, dentro do script `base_app.gd`:
- Criar uma variável com a cena do nosso aplicativo
- Dentro do método `_ready()`
  - Configurar a visibilidade do nó (futuramente deve não ser necessário e configurado pelo `EventHandler` ao iniciar o dia)
  - Conectar todos os sinais que vêm do aplicativo e devem ser propagados para outro lugar (para cima ou para o lado)
  - Adicionar o nó como filho de `app_specific_screen`
- Atualizar o método `_get_app_by_enum` para vincular a variável criada com o respectivo `GameData.App`
- Atualizar o método `_get_main_app_enum` para vincular o MainApp do seu aplicativo (por ora isso é feito aqui em vez de dentro do `GameData` por ser algo que somente tem utilidade local, caso seja necessário em outros lugares pode ser movido para lá)
  - O MainApp do seu aplicativo pode ser ele mesmo, caso tenha uma única tela ou seja a primeira tela aberta ao se iniciar o aplicativo, caso contrário deve ser vinculado a tela que primeiro é aberta ao se iniciar o aplicativo.

<img width="779" height="123" alt="image" src="https://github.com/user-attachments/assets/5420a144-20fc-43fc-ac77-c5596507e0a6" />

### Se necessário, conectar sistema de notificações
Considerando que você já tenha implementado totalmente a tela do seu aplicativo específico nos passosa anteriores, agora já temos um aplicativo funcional e pronto. Caso você tenha criado somente uma tela de placeholder, agora é a hora de retornar a cena do seu aplicativo e programá-lo completamente.

Caso seu aplicativo precise de notificações push (notificações no topo da tela) o jeito de se fazer isso é por meio da emissão de um sinal `request_message_notification` na tela do seu MainApp. Esse sinal deve então ser conectado no método `_connect_children_to_siblings` do script `ui.gd`, levando a requisição para `notifications_control.add_notification_to_queue`

<img width="604" height="163" alt="image" src="https://github.com/user-attachments/assets/d0d35856-119f-4824-9ed7-ed55bd057ec5" />
