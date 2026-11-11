---
icon: warehouse
description: No planejamento, o roteiro diz de quais galpões sai, em que ordem carrega e onde descarrega na volta. O sistema confere se esses galpões têm o material e reparte a carga entre eles.
---

# Galpões da rota

O [pedido não escolhe galpão](../orcamentos/pedido-sem-galpao.md): quem decide de onde o material sai é o **roteiro**. No planejamento, o bloco **"Galpões da rota"** responde três perguntas:

* **De onde a equipe parte.**
* **Em quais outros galpões ela carrega**, e em que ordem, antes dos clientes.
* **Onde ela descarrega** o que recolheu — e onde a viagem termina.

Você escolhe **por onde** a equipe passa. **Quanto** sai de cada galpão o sistema calcula ao salvar, conferindo o estoque de cada um.

{% hint style="info" %}
O bloco aparece no passo 3, no momento **"O que levar"** do [planejamento](planejando-o-roteiro.md). Se a sua empresa tem **um galpão só**, ele some: não há o que escolher.
{% endhint %}

## Saída: de onde a equipe parte {#saida}

A primeira linha, **SAÍDA**, mostra o galpão de partida com o número de ordem — por exemplo, **"1º Galpão Centro"**. É dele que a equipe sai e, se nenhum outro galpão de chegada for escolhido, é nele que a viagem termina.

* Enquanto ninguém escolheu, aparece **"Saída a definir"** e o link **Escolher**.
* Para mudar, toque em **Trocar**. O galpão novo **substitui** o antigo — não se soma a ele. Os pedidos que você já escolheu continuam no roteiro.
* Um galpão sem ponto no mapa aparece apagado na lista, com *"Sem ponto no mapa — ajuste o endereço no cadastro do galpão."*

### Carregar em mais de um galpão

Toque em **Carregar em outro galpão** para acrescentar uma parada de carga. Os galpões extras ficam sob a legenda **"Carrega também, antes dos clientes:"**, na ordem em que a equipe vai passar por eles.

* Use as **setas** de cada linha para carregar num galpão mais cedo ou mais tarde. O galpão de partida nunca se move.
* Enquanto você não mexe, o sistema põe os galpões extras na ordem de proximidade. Depois que você mexe, vale a sua ordem.
* O **X** tira o galpão da rota.
* A rota carrega em **até 10 galpões** além do de partida.

## Chegada: onde a equipe descarrega {#chegada}

A seção **CHEGADA** diz onde desce o que a equipe recolheu dos clientes. Sem nada escolhido, ela mostra **"Descarrega em {galpão de partida}, ao voltar."**

Para descarregar em outro lugar, toque em **Descarregar em outro galpão**. Um mesmo galpão pode estar **nas duas listas** — a equipe carrega ali na ida e descarrega ali na volta. Cada passagem conta como uma parada.

**A viagem termina no último galpão de chegada.** É para lá que o aplicativo leva a equipe no fim, é ali que ela confirma o retorno e é ali que desce o que voltou dos clientes — inclusive o que ninguém registrou. Se você puser a descarga no meio da rota, com clientes depois dela, a viagem termina no galpão de partida: a descarga do meio recebe o que foi recolhido antes dela, e o que for recolhido depois desce no galpão de partida, onde fica o retorno. Na linha do tempo, cada um desses galpões mostra só o que desce nele. Na linha do tempo, esse galpão mostra o **"Descarrega N"** da volta; o galpão de partida continua no fim, sem descarga, porque a distância, o tempo e o preço da rota contam a volta do veículo até ele. Veja [Carga e descarga nos galpões](carga-e-descarga-nos-galpoes.md#de-volta).

## A carga de cada galpão {#a-carga-de-cada-galpao}

Na linha do tempo do roteiro, cada galpão aparece como um ponto da viagem com o que a equipe faz ali: **"Carrega N"** ou **"Descarrega N"**. Toque nele para ver item a item. Enquanto o sistema confere o estoque, o ponto mostra **"conferindo carga…"**.

Na **revisão** (passo 4), o resumo diz a rota inteira: o galpão de partida e as coletas (*"Galpão Centro + 1 coleta"*), **"Coleta em …"** e **"Descarga em …"**.

{% hint style="info" %}
**Por que o sistema reparte, e não você.** Você move galpões, não quantidades. Ao salvar, o LocFlow confere o que cada galpão tem livre e decide quanto sai de cada um, na ordem da viagem. É essa carga que o motorista encontra no aplicativo em cada parada — veja [Carga e descarga nos galpões](carga-e-descarga-nos-galpoes.md).
{% endhint %}

## Quando os galpões escolhidos não têm o material {#falta}

Um cartão no planejamento diz se a rota fecha:

| O que o cartão diz | O que significa |
| --- | --- |
| **"Os galpões da rota cobrem a carga"** | Tudo o que os pedidos precisam está nos galpões escolhidos. |
| **"A rota não cobre N de {produto}"** | Falta material. O detalhe, em **"O que falta, por pedido"**, diz quem precisa e por quê — por exemplo, *"faltam 5 unidades de Cadeira — os galpões de saída que alcançam o endereço não têm o material livre."* |
| **"Sem estoque registrado de {produto} em nenhum galpão que atende o pedido"** | O sistema não sabe quanto existe. É um aviso, não uma trava: veja [Saldo negativo sem cadastro](../estoque/saldo-negativo-sem-cadastro.md). |

Quando outro galpão tem o que falta, o próprio cartão sugere: **"Passar em {galpão} resolve."** (ou *"cobre parte do que falta"*), com o botão **Acrescentar à rota**. Um toque e o galpão entra na lista de carga.

### Ao salvar: recusa ou aviso

Vale a mesma chave do orçamento, **"Bloquear orçamento sem estoque"** (em Regras de estoque):

* **Ligada:** com falta confirmada pelo estoque, o roteiro **não salva**. O app volta ao planejamento com o detalhe aberto: *"Os galpões da rota não têm o material — Acrescente um galpão à saída ou troque a saída antes de salvar."* Ao editar um roteiro, a trava só vale se você mexeu nos galpões ou nos pedidos dele.
* **Desligada:** o roteiro salva, e a mensagem diz **"Roteiro … criado, com aviso de estoque"** (ou *"Roteiro atualizado, com aviso de estoque"*).

A ajuda (**?**) do cartão diz o mesmo, na página **Falta de material**, conforme a chave da sua empresa. A **capacidade** do veículo, ao contrário, nunca impede salvar: ela só avisa, e a decisão de sair é sua.

{% hint style="warning" %}
**Depois que a equipe saiu, a rota não ganha outro galpão.** Se algo falta num roteiro já em andamento, o app diz: *"A equipe já saiu: a rota não ganha outro galpão. Tire da rota o pedido que falta."*
{% endhint %}

## Pedidos que um galpão não alcança {#alcance}

Quando seus galpões [conferem o raio de entrega](../orcamentos/pedido-sem-galpao.md#conferir-o-raio), o material de um pedido só sai de um galpão que alcança o endereço dele. No bloco, um galpão da rota que não alcança algum pedido ganha um aviso em âmbar: **"Não cobre o pedido …"**.

E se **nenhum** galpão alcança aquele endereço? O pedido não fica preso: **o roteiro aceita** o pedido, que pode sair de qualquer galpão da rota. A ficha do pedido avisa isso desde o orçamento: *"Nenhum galpão alcança este endereço — O roteiro pode sair de qualquer galpão, com aviso."*

## Otimizar a ordem dos galpões {#otimizar}

Com **dois galpões** — o de partida e mais um —, a ordem é decisão sua: não há o que otimizar no bloco. No momento **"Ordenar a rota"**, as setas do ponto do galpão escolhem em que altura da viagem a equipe passa nele.

A partir de **3 galpões diferentes**, aparece **Otimizar a ordem dos galpões**. Um galpão que está nas duas listas conta uma vez só para chegar a esse número.

O botão abre a **otimização inteligente** — a mesma que ordena os clientes, agora ordenando também as passagens pelos galpões. Ela é paga, e a folha de confirmação mostra a conta **antes**:

| Linha da estimativa | O que é |
| --- | --- |
| **Reordenar pelo trajeto real** | A ordem dos clientes, como em toda otimização inteligente. |
| **Ordenar as N passagens pelos galpões** | **1 crédito por passagem**. O galpão de partida não conta. Um galpão que é saída e chegada são **duas** passagens. |
| **Traçar o trajeto real** | O traçado no mapa, que já vem ligado. |

Abaixo, o total (**"até N créditos"**), o **Saldo atual** e como ele fica **Após a operação**. Você só paga ao tocar em **Confirmar e otimizar**. Sem saldo, o app avisa antes: *"Saldo insuficiente — Pode custar até N créditos; você tem M."* Ao terminar, o aviso diz quanto foi usado — por exemplo, *"5 paradas em sequência · 7 créditos usados"*.

{% hint style="info" %}
**Exemplo.** A rota parte do galpão A, carrega também em B e descarrega em C, onde a viagem termina. São 3 galpões diferentes: o botão aparece. As passagens cobradas são B e C — **2 créditos** além da ordem dos clientes. Se B também fosse chegada, seriam 3.
{% endhint %}

Se você já tinha arrumado a ordem à mão e a otimização encontrar outra, ela **não passa por cima**: aparece o cartão **"A otimização sugere outra ordem"**, com **Aplicar** e **Manter a minha**.

## Próximo passo

* [Carga e descarga nos galpões](carga-e-descarga-nos-galpoes.md) — o que o motorista faz em cada galpão da rota.
* [Planejando o roteiro](planejando-o-roteiro.md) — os outros passos do planejamento.
* [O pedido não escolhe galpão](../orcamentos/pedido-sem-galpao.md) — a promessa ao cliente e o alcance de cada galpão.
* [Minha assinatura e créditos](../configuracoes/assinatura-e-creditos.md) — de onde saem os créditos.
