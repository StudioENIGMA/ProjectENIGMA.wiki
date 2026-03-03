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

## Passo 2: Editar Scripts dos Itens
Agora é preciso alterar algumas coisa nos scripts `res://scripts/apps/browser/shop-site/shop_item.gd` e `res://scripts/apps/browser/shop-site/shop_item_line.gd`