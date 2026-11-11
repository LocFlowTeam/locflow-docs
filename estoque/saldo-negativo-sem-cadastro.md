---
icon: scale-unbalanced
description: Um produto que o galpão nunca registrou pode ficar negativo quando o próprio pedido tira o material — na entrega, na carga do roteiro ou na venda. Uma saída lançada à mão, não. Veja por quê, como a tela mostra e como acertar.
---

# Saldo negativo sem cadastro

Quando você começa a usar o LocFlow, é comum o material existir na prateleira antes de existir no sistema. O caminhão sai com 5 cadeiras de um galpão onde ninguém nunca registrou cadeira nenhuma. O que o estoque deve dizer?

O LocFlow separa dois casos:

* **O pedido tirou o material** — a entrega aconteceu, o roteiro carregou, a venda foi feita. O material saiu de verdade, e o estoque **registra a saída**, mesmo que o saldo daquele galpão fique **negativo**. Recusar seria fingir que o caminhão não saiu.
* **Alguém lançou uma saída à mão** — uma baixa, uma avaria. Aí não há prova de que o material estava ali, e o LocFlow **recusa e explica** o que fazer.

## O que conta como "registro" {#o-que-conta-como-registro}

Um produto tem estoque registrado num local quando alguém já disse ao sistema quanto havia ali:

* uma **entrada** (**Registrar entrada** — a compra ou o estoque inicial);
* uma **contagem** (**Conferir contagem**);
* a **chegada de uma transferência** de outro local;
* uma **reclassificação** que trouxe o material para aquele estoque.

Sem nada disso, o produto aparece no Painel de Estoque com **"?"** no lugar do número e o selo **sem cadastro**. Na ficha do item, o selo é **Sem entrada**, com o aviso **"Nenhuma entrada registrada"** — *"Os números deste produto só valem depois da primeira entrada no estoque."*

{% hint style="info" %}
**"?" e um número negativo no mesmo cartão.** O **"?"** no lugar do número de livres diz que o produto não tem entrada registrada naquele local — por isso o sistema não afirma quantos estão livres. O número negativo em **"no local ao todo"** (por exemplo, *"−5 no local ao todo"*) é quanto saiu além do que estava registrado: uma entrega, uma carga do roteiro ou uma venda. Faça uma [contagem](#como-acertar) para o número voltar a valer.
{% endhint %}

## Quais saídas podem deixar o saldo negativo {#saidas-automaticas}

Só as que o **próprio pedido** faz, sem ninguém digitar quantidade:

| Saída | Quando acontece |
| --- | --- |
| **A entrega** | O pedido foi entregue ao cliente (ou retirado por ele no balcão). |
| **A carga do roteiro** | A equipe registrou a carga num [galpão da rota](../logistica/carga-e-descarga-nos-galpoes.md). |
| **A venda do pedido** | O material vendido saiu. |

O retorno desse mesmo material — a conferência do que voltou — também passa sem trava, para o pedido conseguir fechar.

{% hint style="info" %}
**No registro da viagem, fica dito.** Quando uma carga do roteiro sai de um galpão sem registro do produto, o histórico do roteiro ("Como foi registrado") mostra *"Saiu sem estoque registrado em {galpão}: {produtos}"*.
{% endhint %}

## As saídas à mão são recusadas {#saidas-manuais}

**Dar baixa**, **Registrar avaria**, **Registrar saída** e **Enviar para reparo** pedem que o produto tenha estoque registrado naquele local. Sem registro, e sem nada na prateleira, o botão fica travado e o rodapé da janela explica:

> Este produto ainda não tem estoque registrado neste local. Registre a entrada ou faça uma contagem antes de lançar esta saída.

É a mesma frase com que o servidor recusa, caso o pedido chegue a ser enviado.

Em **Dar baixa** e **Registrar avaria** abertas pelo menu, o produto nessa situação **aparece** na lista **"Qual item?"** — apagado, no fim da lista, com **"?"** e **"sem cadastro"** no lugar do número, e sem poder ser escolhido —, com a mesma frase embaixo. Assim você não fica procurando um item que não aparece: ele está ali, e a tela diz por que não dá para lançar a saída. Um estoque **com** registro e zerado continua fora da lista, porque não há o que baixar.

Nas outras operações que tiram material — **Transferir entre locais**, **Registrar saída**, **Enviar para reparo** e **Reclassificar** — abertas num estoque sem cadastro, a linha do estoque no topo, o item escolhido em **"Qual item?"** e o campo de quantidade também mostram **"?"** e **"sem cadastro"** no lugar do número. O sistema não sabe quantas unidades há ali; o limite do campo continua valendo, mas o número não é mostrado como se fosse o estoque.

**Na contagem de vários itens de uma vez**, os estoques sem cadastro ficam de fora — sem uma entrada registrada, não há número para conferir. A folha avisa quais ficaram de fora, por exemplo: *"1 lote sem cadastro ficou de fora (Banqueta no galpão Sul) — sem uma entrada registrada, não há número para conferir. Conte-o pela ficha do item."* Faça a contagem deles pela ficha do item.

{% hint style="info" %}
**E o ajuste?** O ajuste é a **contagem**: você diz quantas unidades contou, e o sistema grava a diferença. Ela nunca deixa o saldo abaixo de zero — e, de quebra, **registra** o produto naquele local.
{% endhint %}

## O aviso no sino {#aviso-no-sino}

Uma saída sem registro pode ser só começo de uso. Mas pode também ser **material que saiu do galpão errado** — o produto está registrado no Norte, e o sistema baixou do Sul. Para esse caso, o LocFlow avisa.

A notificação **"Saída de galpão sem registro"** (ou **"Saída de loja sem registro"**, na retirada no balcão) chega quando:

1. uma saída do pedido tirou de um galpão mais do que ele tinha registrado; **e**
2. **outro galpão que também atende aquele pedido** tem o produto registrado.

O texto diz exatamente o que aconteceu, por exemplo:

> Saíram 5 unidades de Cadeira do galpão Sul para o pedido ORC-12, e o galpão não tem registro desse produto. O produto está registrado no galpão Norte, que também atende o pedido: confira de onde o material saiu e faça a contagem no galpão Sul.

Os botões levam direto ao que conferir: **Ver orçamento** e **Ver o produto no estoque**.

Se nenhum galpão do pedido conhece o produto, não há o que comparar — a saída fica registrada, sem aviso.

| Na Central de Notificações | |
| --- | --- |
| **Módulo** | Logística |
| **Aviso** | Saída de galpão sem registro |
| **Para quem** | Operadores logísticos |
| **Nível** | Importante |
| **Quando** | *"Quando sai material de um galpão sem registro do produto, e ele está registrado em outro galpão do pedido"* |

Ele vem **ligado** e pode ser desligado como qualquer outro aviso — veja [Central de Notificações](../configuracoes/central-de-notificacoes.md).

{% hint style="info" %}
**O aviso nunca impede a saída.** Ele é para você conferir depois. O material já saiu; o que importa é o estoque voltar a dizer a verdade.
{% endhint %}

## Como acertar o saldo {#como-acertar}

1. Vá ao galpão (ou peça para alguém de lá) e **conte** o produto.
2. No Painel de Estoque, abra o item e faça a **contagem** (**Conferir contagem**). A prévia mostra a correção — por exemplo, *"Sobra: +8 (de −5 para 3)"*.
3. Pronto: o saldo passa a valer, e o produto deixa de ser "sem cadastro" naquele local.

{% hint style="warning" %}
**Com o saldo já negativo, prefira a contagem à entrada.** A contagem diz o número certo de uma vez. Uma **entrada** soma ao saldo que está lá: com −5, registrar a entrada de 10 cadeiras deixa 5, não 10. A ficha do item avisa isso antes do toque em **Registrar entrada**: *"Saiu mais do que havia registro: o saldo aqui está em −5. Uma entrada soma a esse saldo (10 que entram deixam 5). Para registrar quanto há de fato, faça uma contagem."* O aviso vale para cada estoque — também quando o produto tem cadastro em outro galpão, como a Cadeira do exemplo, cadastrada no Norte e em −5 no Sul —, e se repete ao tocar no estoque e na prévia da entrada: *"O saldo deste estoque está em −5 (saiu mais do que havia registro): a entrada soma, e ele fica em 5."*
{% endhint %}

Se o produto **está registrado** no galpão e mesmo assim ficou abaixo de zero, o painel avisa na faixa da [previsão pelos roteiros](estoque-por-galpao.md#faixa): *"… já estão com o saldo abaixo de zero aqui: saiu mais do que o sistema tinha. Vale conferir a contagem."* O caminho é o mesmo: contar.

## Próximo passo

* [Posição e previsão de estoque](posicao-e-previsao.md#sem-cadastro) — o histórico de cada movimentação.
* [Estoque por galpão e previsão pelos roteiros](estoque-por-galpao.md) — o painel por galpão.
* [Carga e descarga nos galpões](../logistica/carga-e-descarga-nos-galpoes.md) — onde a carga do roteiro é registrada.
