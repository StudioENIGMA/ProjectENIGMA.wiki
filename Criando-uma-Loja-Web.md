## Passo 1: Novas cenas
Primeiramente, é preciso criar um diretório para a nova loja em `res://scenes/apps/browser/shops/`

Exemplo:

<img width="177" height="67" alt="image" src="https://github.com/user-attachments/assets/8f80a5ff-0cf6-4c23-88ac-104ab67781f2" />

***

Então usando as cenas de alguma loja existente, duplicar as cenas `*_shop.tscn` e `*_cart.tscn` para dentro desse novo diretório, alterando os nomes dos arquivos

<img width="656" height="493" alt="image" src="https://github.com/user-attachments/assets/a79fffcd-152a-43ac-b1e5-93d3ee2708ab" />

***

Agora é preciso alterar as cores de fundo, as logos png e as cores do `QuantityCircle` dos `HeaderPanels` das novas cenas `*_shop.tscn` e `*_cart.tscn`

<img width="848" height="199" alt="image" src="https://github.com/user-attachments/assets/62678729-0d53-48e8-b108-4242c4fa722c" />
<img width="848" height="199" alt="image" src="https://github.com/user-attachments/assets/0bce3158-2753-4edd-8a81-6aae7280a41c" />

***

Então vamos alterar a Cor de fundo do `FinishButton` em `*_cart.tscn`

<img width="892" height="133" alt="image" src="https://github.com/user-attachments/assets/fdb629be-260a-4bc8-9af8-f0f45ab324c1" />
<img width="892" height="133" alt="image" src="https://github.com/user-attachments/assets/5508b3c4-bcd3-45dc-847d-a515147b3d79" />

## Passo 2: Adições no singleton `GameData`

Primeiro vamos adicionar novos valores para o enum `GameData.App` com formato `BROWSER*SHOP` E `BROWSER*CART`

<img width="225" height="94" alt="image" src="https://github.com/user-attachments/assets/46afacdb-66c5-42c3-ae75-97671f5442b8" />

***

Então adicionar o nome e o enum de carrinho `BROWSER*CART` referentes ao novo valor enum `BROWSER*SHOP` em `GameData.shops_names` `GameData.cart_enum_to_shop_enum`

<img width="554" height="220" alt="image" src="https://github.com/user-attachments/assets/52b4f5b9-8ad7-4483-af60-4abaaab978db" />

***

Adicionar os nomes referentes aos novos valores do enum em `GameData.apps_name`

<img width="478" height="94" alt="image" src="https://github.com/user-attachments/assets/426c9a07-29ed-4a4c-9b10-3c10da645995" />

## Passo 3: Editar Valor Exportável da Cena
Vamos alterar o campo `shopping_cart_enum` na nova cena criada `*_shop.tscn` com o valor de `GameData.App.BROWSER*CART` criado no [passo anterior](#passo-2-adi%C3%A7%C3%B5es-no-singleton-gamedata)

<img width="279" height="37" alt="image" src="https://github.com/user-attachments/assets/a22900f1-c530-405d-9e36-f8f37515c32c" />

## Passo 4: Editar Scripts dos Itens
Agora é preciso adicionar nesse bloco match dos scripts `res://scripts/apps/browser/shop-site/shop_item.gd` e `res://scripts/apps/browser/shop-site/shop_item_line.gd` as cores HEX para o fundo da `ItemQuantityLabel` e do botão `FinishButton`

<img width="415" height="226" alt="image" src="https://github.com/user-attachments/assets/ab909356-56e7-4bba-898a-a15a22e374a8" />

## Passo 5: Adicionar Cenas no `BaseApp`
inicialmente adicionamos novas variáveis nos modelos `browser_app_*_cart` e `browser_app_*_shop` carregando as cenas criadas no [passo 1](#passo-1-novas-cenas)

<img width="693" height="144" alt="image" src="https://github.com/user-attachments/assets/62ddf5d6-b95a-4642-8fa9-038254585b47" />

***

Agora adicionamos esses blocos na função `_ready` referentes aos novos `browser_app_*_cart` e `browser_app_*_shop` criados

<img width="747" height="184" alt="image" src="https://github.com/user-attachments/assets/e1e1a3a4-afbe-4604-a592-f508b2b4253e" />

***

Então adicionamos no dicionário `app_map` da função `_get_app_by_enum` as ligações entre os valores do enum criados no [passo 2](#passo-2-adi%C3%A7%C3%B5es-no-singleton-gamedata) e as variáveis de instância `browser_app_*_cart` e `browser_app_*_shop`

<img width="589" height="50" alt="image" src="https://github.com/user-attachments/assets/1239a566-1d84-4e9d-b3f5-f8e3ce3b5bee" />

***

Logo depois, adicionamos no dicionário `main_app_map` da função `_get_main_app_by_enum` as ligações entre os valores do enum criados no [passo 2](#passo-2-adi%C3%A7%C3%B5es-no-singleton-gamedata) e o valor `GameData.App.BROWSER`

<img width="552" height="46" alt="image" src="https://github.com/user-attachments/assets/d45ce0a9-cf41-49f8-9b7b-44fb38496d04" />

## Passo 7: Alterar enum `BrowserDirector`

Agora iremos adicionar no dicionário `app_to_site_type` de `res://scripts/utils/browser_director.gd` um relação do valor do enum `BROSWER*SHOP` criado no [passo 2](#passo-2-adi%C3%A7%C3%B5es-no-singleton-gamedata) com o tipo de site `SiteType.SHOP`

<img width="502" height="55" alt="image" src="https://github.com/user-attachments/assets/6d360b79-1d9d-4d99-9a36-a689282c74bf" />

## Passo 8: Adicionar nova loja no arquivo JSON

Então vamos adicionar a loja e seus itens no arquivo json `res://data/browser/shops_items.json`
<img width="1513" height="202" alt="image" src="https://github.com/user-attachments/assets/c22b81d6-d5a4-4754-abdd-e932746a39f0" />

## Passo 9: Adicionar campo em `ShopsDirector`
Nesse passo, vamos adicionar no dicionário `enum_to_string` do código `res://scripts/utils/shops_director.gd` uma relação entre o valor do enum `BROSWER*SHOP` criado no [passo 2](#passo-2-adi%C3%A7%C3%B5es-no-singleton-gamedata), e o nome usado no json no [passo 8](#passo_8_adicionar_nova_loja_no_arquivo_json) para indicar a nova loja criada

<img width="535" height="98" alt="image" src="https://github.com/user-attachments/assets/7a3a0546-6ba7-42f0-8031-5e45b9617d13" />


