---
icon: id-card
description: A ficha do galpão mostra o dia dele e o que ainda não tem galpão; a ficha do item mostra quanto há em cada local e quem segura o material — inclusive o que a empresa prometeu sem galpão.
---

# As fichas do galpão e do item

Duas fichas contam o estoque de perto: a do **galpão** (o que acontece ali hoje e o que está guardado) e a do **item** (um produto, em cada local, e quem segura ele). As duas seguem a mesma ideia do [Painel de Estoque](estoque-por-galpao.md): um pedido ganho sem roteiro é da **empresa**, não de um galpão — e as fichas mostram isso à parte, em vez de esconder.

## A ficha do galpão {#ficha-do-galpao}

Abra em **Estoque › Galpões** e toque no galpão.

No topo, o número grande diz **quantos itens** o galpão tem, com a legenda do que ele mede:

* *"livres agora, de N físicos"*; ou
* *"previstos pelos roteiros, de N físicos"*, quando a empresa tem mais de um local — o mesmo número que o painel mostra com o botão deste galpão (veja [A previsão pelos roteiros](estoque-por-galpao.md#previsao-pelos-roteiros));
* e, quando há promessa da empresa que este galpão não desconta, *" · N já prometidas sem galpão"*.

Logo abaixo, o resumo do dia — por exemplo, *"6 saídas e 4 voltas hoje"*. Ele conta só o que é **deste** galpão.

A ficha tem três abas: **Hoje**, **Estoque** e **Dados**.

### Aba Hoje

| O que você vê | O que é |
| --- | --- |
| Aviso vermelho **"N movimentos atrasados sem roteiro"** | Pedidos deste galpão cuja data passou sem ninguém planejado para levar ou buscar. O botão **Abrir Operações** leva até eles. |
| Aviso âmbar **"N pedidos atrasados da empresa ainda sem galpão"** | *"A data já passou e nenhum roteiro foi montado. Os pedidos não são deste galpão: eles saem de onde o roteiro for montado."* |
| **HOJE NO GALPÃO** | O resumo do dia, *"N ainda sem roteiro"* (ou *"Tudo de hoje já está em roteiro"*), o que está em reparo e em quarentena, e os atalhos **Operações** e **Mapa**. |
| Lista **"Saídas e voltas de hoje"** | Os movimentos deste galpão: o pedido, o cliente, *"Saída · 08:00–10:00 · ROT-7"* (ou *"Volta"*), com o selo **Sem roteiro** ou **Atrasado, sem roteiro** quando falta planejar. |
| Lista **"Galpão a definir"** | As entregas e os recolhimentos da equipe que ainda não estão em roteiro nenhum — *"Entrega · {quando}"*, *"Recolhimento · {quando}"*, com o selo **Atrasado** quando a data passou. É a **mesma lista em todos os galpões**, porque qualquer um deles pode ser escolhido no roteiro. |

{% hint style="info" %}
**O pedido dividido em viagens aparece por partes.** Se uma viagem do pedido já está num roteiro que sai deste galpão e outra ainda não tem roteiro, a primeira aparece em "Saídas e voltas de hoje" (com o código do roteiro) e a outra em "Galpão a definir".
{% endhint %}

### Aba Estoque

* Se a empresa já prometeu material que ainda não tem galpão, o aviso âmbar **"N unidades de M produtos já prometidas ainda não têm galpão"** abre a aba — *"Elas não estão descontadas deste local. Na visão Empresa, elas já estão no reservado."* Quando algum galpão confere o raio, ele acrescenta que nem todo o livre daqui está disponível para pedidos novos.
* Os números **Produtos**, **Reservado**, **Com o cliente** e **Em reparo**.
* As **Últimas movimentações** do galpão.

### Aba Dados

O cadastro do galpão. Na linha **Raio de entrega**, a legenda diz como o galpão entra nos orçamentos: **"Até onde o galpão atende"** (ele confere o raio), **"Atende qualquer endereço"**, **"Fora das entregas"** ou **"Não confere o raio"**. Entenda cada caso em [O pedido não escolhe galpão](../orcamentos/pedido-sem-galpao.md#quem-nao-confere-o-raio).

## A ficha da loja {#ficha-da-loja}

Para uma loja com estoque próprio, a aba **Balcão** traz o mesmo aviso de **"já prometidas ainda não têm galpão"**, o primeiro número como **"Previstos pelos roteiros"** (ou **"Livres agora"**), o **Reservado**, o **Físico** e a lista **"No balcão"**, produto a produto.

## A ficha do item {#ficha-do-item}

Abra pela lista da seção **Itens** do Painel de Estoque. A ficha mostra o produto **no local escolhido no painel** — a empresa inteira ou um galpão.

### O topo

* A legenda do número: *"previstas pelos roteiros, de N físicos"*, *"livres agora, de N físicos"* ou *"livres na janela, de N físicos"*.
* O selo: **Disponível**, **Esgotado**, **Sem entrada** ou **Arquivado**.
* Numa empresa com mais de um local, a linha **"Prometido sem galpão: N un"** diz quanto deste produto já foi prometido a pedidos que ainda não têm roteiro. Quando o produto tem mais de um estoque (aluguel e venda, por exemplo), ela separa: *"Prometido sem galpão: 20 (Aluguel), 10 (Venda · Novo)"*. Na visão **Empresa**, essa promessa já está no reservado. Com um **galpão** escolhido, ela aparece igual no topo — e ainda **não** está descontada daquele galpão, porque o roteiro ainda não decidiu de onde o material sai. Quando o topo precisa dizer outra coisa (uma falta, por exemplo), a promessa vem numa linha própria: **Prometido sem galpão** · N · *"Na empresa, ainda não descontado deste local"*.

### Aba Agora

* **"N prometidos além do que existe"** — os pedidos pedem mais do que o estoque físico. O botão **Ver quem segura** leva à aba Reservas.
* Os avisos de **abaixo de zero**, separados pela causa: *"Os roteiros contam com mais do que existe aqui"* ou *"O saldo daqui já está abaixo de zero"* (com *"Vale conferir a contagem."*).
* A lista **Por galpão** (ou **Por local**), quando o produto está em mais de um lugar, com o número de cada um e o selo **Abaixo de zero** quando for o caso.
* **"Para pedidos que só este galpão alcança"** — com um galpão escolhido, quando seus galpões conferem o raio e há pedidos que só ele alcança. Diz quanto ainda cabe de um **pedido novo** cujo endereço só este galpão alcança. Pode ser menor que o livre do galpão: parte do que está ali já é de pedidos que não têm outra saída. A explicação fica no menu **Mais do item › Ajuda**.

### Aba Reservas: quem segura {#quem-segura}

A aba mostra o período consultado (*"nos próximos 14 dias"*, ou o período escolhido no painel) e os números **Físico**, **Livres na janela**, **Pico** e **Faltam**.

Abaixo, a lista **"Quem segura"**: cada linha é um pedido (ou uma manutenção programada, ou uma reserva de parceria), com o período em que ele ocupa o produto, a quantidade e, se for o caso, o selo **Atrasado** ou **A conferir**.

Com um galpão escolhido, o que a empresa segura **fora** dele vem em blocos separados:

| Bloco | O que reúne |
| --- | --- |
| **Prometido sem galpão** | Pedidos ganhos que ainda não têm roteiro — a promessa da empresa. |
| **Em outro galpão: {nome}** (ou **Em outro local: {nome}**, para loja) | Pedidos cujo roteiro sai de outro lugar. |
| **Na empresa: pedidos sem galpão ou de outro local** | Quando o sistema não consegue separar os dois casos acima. |

Se ninguém segura o produto no período, a aba diz *"Ninguém segura este produto nos próximos 14 dias."*

## A folha "Quem segura" {#folha-quem-segura}

A mesma pergunta — quem está ocupando este material, e quando — tem uma folha própria, que abre de três lugares:

* No **Painel de Estoque › Visão geral**, pela pílula **Quem segura** do gráfico de disponibilidade. Com um galpão escolhido, ela mostra as reservas dele e os mesmos blocos de fora: **Prometido sem galpão** e **Em outro galpão**.
* Na **ficha do pedido**, aba **Material**, pelo link **Quem segura** da faixa de disponibilidade (ou pelo botão **Ver quem segura** do aviso de falta).
* No **orçamento**, tocando num item em falta.

Cada produto aparece com a situação (**Descoberto**, **No limite**, **Apertado** ou **Tem folga**), quantas unidades estão comprometidas e, por linha, o pedido, o período e a quantidade. A seta abre o outro pedido.

{% hint style="info" %}
**Na ficha de um pedido com entrega pela equipe, a folha olha os galpões que alcançam aquele endereço.** Quando seus galpões conferem o raio, ela mostra uma seção por local que alcança o pedido, mais a **Empresa inteira** — é a mesma conta que decide se o pedido cabe. Na retirada na loja, ela mostra a loja, o galpão dela e a empresa inteira.
{% endhint %}

## Próximo passo

* [Estoque por galpão e previsão pelos roteiros](estoque-por-galpao.md) — o painel que estas fichas detalham.
* [O pedido não escolhe galpão](../orcamentos/pedido-sem-galpao.md) — por que existe a promessa sem galpão.
* [Saldo negativo sem cadastro](saldo-negativo-sem-cadastro.md) — o que o selo **Sem entrada** quer dizer.
