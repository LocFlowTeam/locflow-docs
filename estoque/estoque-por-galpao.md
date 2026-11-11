---
icon: warehouse
description: No Painel de Estoque, veja o que a empresa inteira pode prometer e o que cada galpão vai ter depois dos roteiros em aberto — agora ou num período que você escolher.
---

# Estoque por galpão e previsão pelos roteiros

O **Painel de Estoque** responde duas perguntas diferentes, e é importante não confundi-las:

* **"O que a empresa pode prometer?"** — a visão **Empresa**, que soma todos os seus locais e já desconta o que foi prometido a pedidos ganhos.
* **"O que este galpão vai ter quando a equipe chegar para carregar?"** — a visão de **um galpão**, que olha para os roteiros em aberto.

A diferença existe porque um pedido ganho [não escolhe galpão](../orcamentos/pedido-sem-galpao.md): enquanto ninguém monta o roteiro dele, o material está prometido pela **empresa**, mas ainda não saiu de **nenhum** galpão em particular.

## Empresa ou um galpão: os botões de local {#empresa-ou-um-galpao}

No topo do painel fica uma fileira de botões: **Empresa** e um por local.

| Botão | O que mostra |
| --- | --- |
| **Empresa** | Todos os seus locais juntos. É o número que vale para **prometer**: o reservado já inclui os pedidos ganhos que ainda não têm roteiro. |
| **Um por galpão** | Só aquele galpão, com o que os roteiros vão levar dali e trazer para lá. |
| **Um por loja** (com o ícone de loja) | Só aquela loja — aparece apenas para loja com estoque próprio. |

{% hint style="info" %}
**Com um local só, não há botões.** Se a sua empresa tem um único galpão, o painel mostra só a empresa — que é o próprio galpão. Nesse caso a promessa dos pedidos sem roteiro já está descontada do galpão, porque não há outro lugar de onde o material possa sair.
{% endhint %}

## Agora ou um período {#agora-ou-um-periodo}

Nas seções **Visão geral** e **Itens**, junto dos botões de local, fica o controle de tempo. Ele mostra **Agora** ou **Previsão · {datas}** e abre a folha **"De quando estamos falando?"**:

* **Agora** — *"O que está na prateleira neste momento, pronto para sair."*
* **Próximos 14 dias** — *"Previsão: desconta o que já está prometido nas duas semanas."*
* **Previsão para um período** — escolha **Entrega → retorno** e, se quiser, a **Hora da entrega** e a **Hora do retorno**. O retorno precisa ser depois da entrega.

Com um período escolhido, uma faixa avisa **"Previsão para {datas}"** — *"Os números abaixo já descontam o que está prometido nesse período — não são o que está na prateleira agora."* — e o botão **Ver agora** volta ao presente.

O número grande da Visão geral muda de nome conforme o que ele mede:

| Você vê | Quando |
| --- | --- |
| **Livre agora** | No agora, na visão Empresa. |
| **Livre no período**, com o selo **PREVISÃO** e as datas | Com um período escolhido. |
| **Previsto neste galpão** (ou **nesta loja**), com o selo **PELOS ROTEIROS** | No agora, com um galpão escolhido, numa empresa com mais de um local. |

## A previsão pelos roteiros {#previsao-pelos-roteiros}

Escolha um galpão, no **Agora**, e o número dele deixa de ser só o que está na prateleira. Ele passa a ser o que o galpão **vai ter depois dos roteiros em aberto**. O próprio painel explica a conta:

> O que está neste galpão, menos o que os roteiros em aberto vão levar daqui, mais o que eles vão descarregar aqui e o que já vem para cá por transferência.

Na prática:

* **Um roteiro que leva material daqui já separa esse material:** ele sai do número na hora em que o roteiro é salvo, antes de o caminhão sair.
* **O que um recolhimento vai descarregar aqui entra no número** desde já. Conta o galpão onde o material de fato desce: com uma descarga no meio da rota, o que a equipe recolhe antes dela conta naquele galpão, e o que ela recolhe depois conta no galpão de partida, onde a viagem termina.
* **Uma transferência de outro galpão para cá** também entra, desde que é registrada.
* **Roteiros com a saída atrasada também contam.** Um roteiro que deveria ter saído e não saiu ainda vai levar aquele material.

Na lista de itens, a coluna principal passa a se chamar **Previsto**, e cada cartão do celular diz **"previstas"**. O **?** ao lado do número abre a explicação completa.

### A faixa "Previsto pelos roteiros" {#faixa}

Acima da lista aparece a faixa **"Previsto pelos roteiros"**. Ao lado do título, sempre à vista, ficam os fatos que pedem atenção, separados por pontos — por exemplo, *"3 roteiros atrasados · 1 produto abaixo de zero"*. Toque na faixa para abrir o detalhe:

| No detalhe | O que significa |
| --- | --- |
| *"Conta também N roteiros com saída atrasada."* | Roteiros que já deveriam ter saído entram na conta. Vale olhar se eles ainda vão sair. |
| *"N produtos ficam abaixo de zero: os roteiros contam com mais do que existe aqui."* | Os roteiros salvos vão levar daqui mais do que o galpão tem. Confira antes que a equipe chegue para carregar. |
| *"N produtos já estão com o saldo abaixo de zero aqui: saiu mais do que o sistema tinha. Vale conferir a contagem."* | O problema não é dos roteiros: o saldo do galpão já estava negativo. Uma contagem resolve. |
| *"Vão chegar também N unidades de M produtos que este galpão ainda não tem registrado."* | Um recolhimento ou uma transferência vai trazer para cá um produto que o galpão nunca registrou. |

Se a previsão não puder ser calculada (por exemplo, com roteiros demais em aberto), a faixa diz **"Previsão pelos roteiros não calculada"**, e os números voltam a ser os de agora.

{% hint style="info" %}
**A previsão pelos roteiros é do agora.** Ao escolher um período, o número de cada galpão volta a ser o **livre no período**.
{% endhint %}

## O que já foi prometido e ainda não tem galpão {#prometido-sem-galpao}

Um pedido ganho sem roteiro não é de nenhum galpão. Por isso, quando você olha **um galpão** numa empresa com mais de um local, o painel avisa o que a empresa já prometeu e ainda não está descontado dali:

> **N unidades de M produtos já prometidas ainda não têm galpão**
> Elas não estão descontadas deste local. Na visão Empresa, elas já estão no reservado.

Quando algum galpão confere o raio de entrega, a faixa de um galpão acrescenta:

> Alguns desses pedidos só podem sair deste galpão, então nem todo o livre daqui está disponível para pedidos novos.

{% hint style="warning" %}
**Para prometer, olhe a visão Empresa.** O número de um galpão diz o que vai estar na prateleira dele depois dos roteiros — não o que você pode vender. Parte desse material pode já estar prometida a pedidos que ainda esperam roteiro.
{% endhint %}

Quer saber **quais** pedidos são esses? Na Visão geral, toque em **Quem segura**: com um galpão escolhido, a folha mostra as reservas dele e, à parte, o bloco **"Prometido sem galpão"** e os pedidos que estão **"Em outro galpão: {nome}"**. Veja [As fichas do galpão e do item](fichas-do-galpao-e-do-item.md#folha-quem-segura).

## A loja {#a-loja}

Uma loja com estoque próprio ganha o seu botão no painel, com a mesma conta (*"nesta loja"*). Mas lembre: **a loja não entrega**. O estoque dela conta para a **retirada no balcão**, não para um pedido com entrega pela equipe — é o que o aplicativo diz em Regras de estoque. Veja [O pedido não escolhe galpão](../orcamentos/pedido-sem-galpao.md#quem-nao-confere-o-raio).

## "Galpão a definir" {#galpao-a-definir}

Uma entrega ou um recolhimento da equipe que ainda não está em nenhum roteiro não tem galpão. Em vez de inventar um, o LocFlow diz isso:

* No **Painel Logístico**, a linha do movimento mostra **"Galpão a definir"**. Ao filtrar por **Loja ou base**, esses movimentos aparecem em qualquer base escolhida — eles ainda podem sair dali.
* Na **ficha do galpão**, a aba **Hoje** tem a lista **"Galpão a definir"**, a mesma em todos os galpões. Quando a data deles já passou, um aviso em âmbar diz *"N pedidos atrasados da empresa ainda sem galpão"* — *"Os pedidos não são deste galpão: eles saem de onde o roteiro for montado."*

O galpão aparece assim que alguém monta o roteiro e escolhe os [galpões da rota](../logistica/galpoes-da-rota.md).

## Situações reais

* **"Por que o galpão Norte mostra 80, se tem 100 na prateleira?"** Um roteiro de amanhã já vai levar 20 dali. O número é o **previsto**, e a faixa diz de onde ele vem.
* **"O galpão mostra 100 livres, mas o orçamento recusou 90."** Há pedidos ganhos sem roteiro que só aquele galpão alcança. Olhe a faixa **"já prometidas ainda não têm galpão"** e a visão **Empresa**.
* **"Apareceu −4 num produto."** Abra a faixa: ela diz se são os roteiros contando com mais do que existe ou se o saldo já estava abaixo de zero. No segundo caso, faça uma contagem — veja [Saldo negativo sem cadastro](saldo-negativo-sem-cadastro.md).

## Próximo passo

* [As fichas do galpão e do item](fichas-do-galpao-e-do-item.md) — o detalhe de cada galpão e de cada produto.
* [Galpões da rota](../logistica/galpoes-da-rota.md) — onde o pedido ganha galpão.
* [Posição e previsão de estoque](posicao-e-previsao.md) — o histórico de movimentações e o estoque sem cadastro.
