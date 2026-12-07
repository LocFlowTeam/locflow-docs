---
icon: warehouse
description: No planejamento, o roteiro diz de onde a equipe sai, onde carrega e onde descarrega. O sistema reparte a carga entre esses galpões, e na janela "Carga da rota" você muda só o que for exceção.
---

# Galpões da rota

O [pedido não escolhe galpão](../orcamentos/pedido-sem-galpao.md): quem decide de onde o material sai é o **roteiro**. No planejamento, o bloco **"Galpões da rota"** fica sempre à vista, no alto do momento **"O que levar"** do [planejamento](planejando-o-roteiro.md), com três linhas, uma para cada papel:

| Linha | O que ela diz | Para mudar |
| --- | --- | --- |
| **Sai de** | O galpão de onde a equipe parte. | **Trocar** |
| **Carrega em** | Os galpões onde a equipe pega o material, cada um com quanto sai dali — por exemplo, *"Central · 24 itens"* e *"Norte · 1 item"*. | **Mudar** |
| **Descarrega em** | Onde desce o que a equipe recolhe dos clientes, e onde a viagem termina. | **Mudar** |

Você escolhe **por onde** a equipe passa. **Quanto** sai de cada galpão o sistema reparte sozinho, conferindo o estoque de cada um. Quando precisar, você muda essas quantidades na janela [Carga da rota](#carga-da-rota).

{% hint style="info" %}
Tocar no nome de um galpão do bloco leva o mapa até ele. Se a sua empresa tem **um galpão só**, o bloco continua à vista, com o nome dele e sem nada para trocar.
{% endhint %}

## Sai de: de onde a equipe parte {#saida}

O roteiro novo já vem com a equipe saindo de um galpão marcado como **"Ponto de partida de roteiros"** no cadastro do galpão. Com mais de um galpão marcado, o sistema escolhe o último que você usou, e a linha diz isso: *"O último que você usou · há mais 2 pontos de partida"*. Para mudar, toque em **Trocar**: o galpão novo **substitui** o antigo, e os pedidos que você já escolheu continuam no roteiro.

* Os galpões marcados como ponto de partida aparecem primeiro. Os outros ficam em **"Outros galpões"** e também podem ser escolhidos.
* Um galpão sem ponto no mapa aparece apagado, com *"Sem ponto no mapa — ajuste o endereço no cadastro do galpão."*
* Com a equipe já na rua, a linha diz *"A equipe já saiu daqui"* e não muda.

## Carrega em: onde a equipe pega o material {#carga}

Toque em **Mudar** para escolher em quais galpões a equipe carrega. A lista começa por **"Alcançam os pedidos desta rota"**, cada um com quantos pedidos ele alcança (*"alcança 3 de 4 pedidos"*). Os que não alcançam nenhum ficam recolhidos em **"Outros galpões"**.

* Os galpões de carga aparecem na ordem em que a equipe passa por eles. As **setas** de cada galpão o levam mais cedo ou mais tarde na viagem. O galpão de partida não se move.
* Enquanto você não mexe, o sistema põe os galpões na ordem de proximidade. Depois que você mexe, vale a sua ordem.
* A rota carrega em **até 10 galpões** além do de partida.

## Descarrega em: onde desce o que volta {#chegada}

A linha **Descarrega em** diz para qual galpão vai o que a equipe recolheu e termina com *"A viagem termina no Galpão …"*. Sem nada escolhido, a equipe descarrega e termina no galpão de onde partiu. Para descarregar em outro lugar, toque em **Mudar**. Um mesmo galpão pode carregar na ida e receber na volta, e cada passagem conta como uma parada. A rota descarrega em **até 10 galpões**.

**A viagem termina no último galpão de descarga.** É para lá que o aplicativo leva a equipe no fim, é ali que ela confirma o retorno e é ali que desce o que voltou dos clientes, inclusive o que ninguém registrou. Se você puser a descarga no meio da rota, com clientes depois dela, a viagem termina no galpão de partida: a descarga do meio recebe o que foi recolhido antes dela, e o que for recolhido depois desce no galpão de partida. Na linha do tempo, cada galpão mostra só o que desce nele. Veja [Carga e descarga nos galpões](carga-e-descarga-nos-galpoes.md#de-volta).

## Os galpões no mapa {#no-mapa}

O mapa do planejamento mostra **todos os seus galpões**, não só os da rota. O **quadrado** é galpão ou loja, e o **círculo** é parada de cliente (cheio na entrega, vazado no recolhimento, com o número da ordem). Os galpões da rota aparecem maiores, com o nome e o que fazem nela: *"Central · sai e carrega"*, *"Norte · carrega"*, *"Sul · descarrega · fim"*. No celular, o nome é curto: *"Central · sai"*, *"Sul · fim"*.

**Toque no quadrado de um galpão** para abrir a folha dele. Ela diz, antes de você decidir:

* quantos pedidos desta rota ele alcança e o que tem livre no dia dos materiais que a rota leva;
* o que muda se ele entrar — por exemplo, *"Resolve a falta de 12 unidades de Cadeira Tiffany."* ou *"Nada muda na carga: os galpões da rota já têm tudo."*

Em **"Usar nesta rota para"**, escolha **Carregar aqui**, **Descarregar aqui** ou **Sair daqui**. Para um galpão que já está na rota, aparecem **Parar de carregar aqui**, **Parar de descarregar aqui** e **Tirar da rota**. A folha também abre a janela **Carga da rota**.

## A linha da carga {#a-linha-da-carga}

Logo abaixo do bloco, uma linha diz se a carga fecha:

| A linha diz | O que significa | O que ela oferece |
| --- | --- | --- |
| **"Os galpões da rota têm o material · a carga cabe no Fiorino"** (em verde) | Tudo o que os pedidos levam está nos galpões da rota e cabe no veículo. | **Ver carga da rota** |
| **"Faltam 12 unidades de Cadeira Tiffany nos galpões da rota"** | Falta material. Embaixo, o que resolve: *"O Galpão Norte tem 20 livres no dia…"* | **Carregar no Norte** e **Ver o que falta** |
| **"A carga depende de outro pedido"** | A carga só fecha se outro pedido voltar a tempo. Veja [mais abaixo](#depende-de-outro-pedido). | **Ver carga da rota** |
| **"O ajuste de Cadeira Tiffany voltou ao que o sistema repartiu"** | Uma quantidade que você mudou deixou de caber, e a linha diz por quê. Veja [Quando um ajuste volta ao automático](#ajuste-volta-ao-automatico). | **Ver carga da rota** |
| **"Não deu para conferir o estoque"** | A conferência não respondeu. | **Tentar de novo** |

Enquanto o sistema confere, a linha diz *"Conferindo a carga da rota…"*. Na **revisão** (passo 4), a mesma linha aparece e abre a mesma janela, e o resumo diz quantos materiais têm ajuste valendo.

## A janela "Carga da rota" {#carga-da-rota}

A janela abre por **Ver carga da rota**, por **Ver o que falta** ou pela folha de um galpão. No topo, ela diz: *"O sistema repartiu a carga entre os galpões da rota. Mude só o que for exceção."* Depois vêm as seções:

* **O que falta, por pedido** — só quando falta material, com quem precisa e por quê.
* **O que sai de cada galpão** — um cartão por galpão de carga, na ordem da viagem, com cada material, a quantidade e *"de N livres no dia"*.
* **O que volta** — um cartão por galpão de descarga, com o que desce ali.
* **Depende de outro pedido** — só quando alguma carga depende de outro pedido voltar a tempo.

O caso comum é não mexer em nada: o sistema já repartiu. Mexa só no que for exceção.

### Mudar uma quantidade {#quantidade}

Toque na quantidade de um material num galpão. Abre uma folha com **−** e **+**, o número para digitar, os atalhos **Metade** e **Tudo**, e até quanto cabe ali (*"Até N neste galpão"*). Toque em **Pronto**.

O número é o **total** que sai daquele galpão. O que você tira de um galpão e ainda não pôs em outro vai para [Ainda sem galpão](#deixar-o-sistema-repartir).

### Mudar de galpão {#mudar-de-galpao}

Em cada linha, **Mudar de galpão** abre **"De onde sai?"**: os galpões que podem dar aquele material, os da rota primeiro, cada um com o que tem livre no dia. Escolha um e a linha inteira vai para ele. O que não couber no galpão escolhido fica onde estava.

* Um galpão de **fora da rota** aparece com *"entra na rota como carga"*. Ao escolhê-lo, ele passa a fazer parte da rota. Se você desfizer o ajuste que o trouxe, ele sai da rota junto, e a tela avisa.
* Um galpão que não pode receber aparece apagado, com o motivo: *"sem registro aqui"*, *"sem livre no dia"* ou *"no limite"*.

### Dividir entre galpões {#dividir}

Para tirar só uma parte de um galpão, use **Dividir entre dois galpões**. Escolha o outro galpão e quanto vai para ele. O resto continua no galpão de antes.

### Ainda sem galpão e "Deixar o sistema repartir" {#deixar-o-sistema-repartir}

O que você tira de um galpão e ainda não pôs em outro fica em **"Ainda sem galpão"**, com o número de cada material. Toque no material para escolher para onde ele vai.

* Enquanto sobrar material sem galpão, o rodapé diz *"Ainda falta escolher o galpão de N unidades."* e o **Pronto** fica apagado. Fechar pelo **X** descarta o que não fechou.
* **Deixar o sistema repartir** devolve o resto ao sistema, que o distribui entre os galpões que você não escolheu para aquele material.

### O que volta e onde desce {#o-que-volta}

Em **"O que volta"**, cada galpão de descarga diz quanto recebe de cada material (*"recebe tudo"* ou *"recebe N"*). Você muda as quantidades do mesmo jeito: toque no número, ou em **Mudar de galpão** para escolher entre os galpões onde a rota descarrega.

* O material só desce num galpão por onde a equipe passa **depois** de recolhê-lo. Um galpão que vem antes do recolhimento aparece apagado, com *"a equipe passa aqui antes de recolher"*.
* O que você não pôs em lugar nenhum desce num galpão de descarga da rota que você não escolheu para o material. Se não houver nenhum, a janela pergunta **"Onde desce?"** e espera a sua escolha.
* Isto é a previsão de onde o material desce. Na volta, a equipe conta o que desce em cada galpão, e é esse registro que entra no estoque.

### O que você ajustou {#ajustado}

O material que você mudou leva a marca **"ajustado por você"** (*"ajustado"*, quando você edita um roteiro já salvo), com **Voltar ao que o sistema repartiu**. No rodapé, **Desfazer todos os ajustes** volta tudo ao que o sistema reparte.

{% hint style="info" %}
O sistema confere cada mudança na hora, com a janela aberta. Durante esse meio segundo, a janela mostra *"Conferindo as quantidades…"* e espera antes de aceitar o próximo toque.
{% endhint %}

### Quando o galpão só terá o material depois que outro pedido voltar {#depende-de-outro-pedido}

Às vezes o galpão não tem agora o que você quer pôr nele, mas vai ter antes da saída: outro pedido é recolhido a tempo, ou o material sai da manutenção direto para o galpão. Quando você pede num galpão mais do que ele tem livre, a janela confere (*"Conferindo se Norte pode dar 10 de Cadeira…"*) e responde:

* **Com condição:** *"Até 10, se o ORC-A for recolhido até 08:30."* Toque em **Confirmar** para usar, ou **Cancelar**. A rota passa a mostrar *"A carga depende de outro pedido"*, e o salvar diz de quem ela depende.
* **Sem condição que ajude:** *"Norte já está no limite deste material."*

O sistema também aceita sozinho essa condição: quando o material de outro pedido volta a tempo, o roteiro salva e avisa (*"A carga do ORC-B em Galpão Norte depende de recolher o ORC-A até 08:30"*). Se a rota sai antes de o material voltar, a carga continua em falta.

## Quando um ajuste volta ao automático {#ajuste-volta-ao-automatico}

Um ajuste seu **nunca impede o roteiro de salvar**. Se ele deixar de caber, aquele material volta ao que o sistema reparte, e a tela diz qual voltou e por quê. Isso acontece quando:

* o estoque do galpão mudou e ele não tem mais o material;
* saiu um pedido, e a rota não leva mais tanto daquele material;
* saiu da rota o galpão que você tinha escolhido, ou ele deixou de carregar ou de receber;
* a ordem das paradas mudou, e a equipe passa pelo galpão depois de entregar (ou, na volta, antes de recolher).

A linha da carga diz, por exemplo: *"O ajuste de 20 unidades de Cadeira Tiffany em Norte deixou de valer: Norte saiu da rota. As quantidades voltaram ao que o sistema repartiu."* O salvar avisa o mesmo.

* Se o ajuste caiu sem ninguém na tela (por exemplo, quando alguém editou o roteiro pelo aplicativo antigo), o aviso aparece quando o roteiro é aberto. Na janela **Carga da rota**, **Entendi** tira o aviso no próximo salvar.
* Na edição, quando o ajuste deixou de valer agora, o botão se chama **Aceitar o que o sistema repartiu**. Ao salvar, o estoque é conferido de novo.
* Se o pedido que trazia um galpão sai da rota e volta antes de você salvar, o ajuste volta junto.

## Com a equipe já na rua {#em-rota}

Dá para ajustar as quantidades dos galpões por onde a equipe **ainda não passou**, na carga e no que volta. O galpão de onde ela já saiu aparece como **"Já carregado"**, e o galpão onde ela já descarregou aparece como **"Já descarregado"**. Nenhum dos dois muda.

Ao salvar, o sistema confere de novo se os galpões da rota têm o material para tudo. Se não tiverem, a falta aparece, como em qualquer edição — e, como em qualquer edição, ela **avisa sem impedir o salvar** (veja [Ao salvar: a falta avisa](#ao-salvar)). A carga de um pedido novo nunca vai para um galpão de onde a equipe já saiu.

É o que deixa **acrescentar a entrega de outro pedido a uma rota que já está na rua**. Se nenhum galpão por onde a equipe ainda vai passar carrega o material dele, o aviso âmbar diz, por pedido, o que o veículo precisa levar — por exemplo: *"O veículo precisa levar 3 unidades de Cadeira para o pedido ORC-12: elas não são carregadas em nenhum galpão desta rota."* O roteiro salva; **confira esse material com a equipe** antes de seguir.

{% hint style="warning" %}
**Depois que a equipe saiu, a rota não ganha outro galpão.** Não dá para mandar a equipe de volta a um galpão para carregar o que falta. Por isso, com a rota na rua, a linha da carga não sugere **Carregar no …** e diz: *"A equipe já saiu: a rota não ganha outro galpão. Tire da rota o pedido que falta."* Se o veículo já leva o material, siga; se não leva, tire o pedido da rota e planeje-o em outro roteiro.
{% endhint %}

## Quando os galpões escolhidos não têm o material {#falta}

A linha da carga diz o que falta, e **Ver o que falta** abre o detalhe por pedido: quem precisa, quanto e por quê — por exemplo, que os galpões em que a rota carrega não têm o material livre. Quando outro galpão tem o que falta, a linha sugere **Carregar no …**, e um toque põe o galpão na rota.

Material sem estoque registrado em nenhum galpão que atende o pedido é um aviso, não uma trava: veja [Saldo negativo sem cadastro](../estoque/saldo-negativo-sem-cadastro.md).

### Ao salvar: a falta avisa {#ao-salvar}

A falta de material nos galpões da rota **não impede salvar o roteiro**. A linha da carga fica **âmbar**, o roteiro salva e a mensagem diz **"Roteiro … criado, com aviso de estoque"** (ou *"Roteiro atualizado, com aviso de estoque"*). O aviso diz de qual pedido é a falta e o que fazer. Quando quem deixou o material sem galpão foi um ajuste seu, ele diz *"O ajuste deixou material sem galpão: deixe o sistema repartir ou escolha outro galpão."*

Isso vale com a chave **"Bloquear orçamento sem estoque"** (em Regras de estoque) ligada ou desligada. A chave continua valendo para **orçamentos e reservas novas**: um pedido sem estoque continua sendo recusado na hora de reservar. Veja [Bloquear ou permitir orçamento sem estoque](../estoque/galpoes-e-disponibilidade.md#bloquear-ou-permitir-orcamento-sem-estoque).

{% hint style="info" %}
**No aplicativo 4.0.0 do celular**, a ajuda do **?** da carga da rota ainda diz que a falta impede salvar. O salvar funciona normalmente; o texto se corrige quando você atualiza o aplicativo.
{% endhint %}

A **capacidade** do veículo nunca impede salvar: ela só avisa, e a decisão de sair é sua.

## Pedidos que um galpão não alcança {#alcance}

Quando seus galpões [conferem o raio de entrega](../orcamentos/pedido-sem-galpao.md#conferir-o-raio), o material de um pedido só sai de um galpão que alcança o endereço dele. A linha da carga avisa quando um galpão de carga não alcança algum pedido (*"O Galpão Sul não alcança o pedido ORC-104"*), e o material desse pedido sai de outro galpão da rota.

E se **nenhum** galpão alcança aquele endereço? O pedido não fica preso: **o roteiro aceita** o pedido, que pode sair de qualquer galpão da rota. A ficha do pedido avisa isso desde o orçamento: *"Nenhum galpão alcança este endereço — O roteiro pode sair de qualquer galpão, com aviso."*

## Otimizar a ordem dos galpões {#otimizar}

Com **dois galpões** — o de partida e mais um —, a ordem é decisão sua. No momento **"Ordenar a rota"**, as setas do galpão escolhem em que altura da viagem a equipe passa nele.

A partir de **3 galpões diferentes**, aparece **Otimizar a ordem dos galpões**. Um galpão que carrega e também recebe conta uma vez só para chegar a esse número.

O botão abre a **otimização inteligente** — a mesma que ordena os clientes, agora ordenando também as passagens pelos galpões. Ela é paga, e a folha de confirmação mostra a conta **antes**:

| Linha da estimativa | O que é |
| --- | --- |
| **Reordenar pelo trajeto real** | A ordem dos clientes, como em toda otimização inteligente. |
| **Ordenar as N passagens pelos galpões** | **1 crédito por passagem**. O galpão de partida não conta. Um galpão que carrega e recebe são **duas** passagens. |
| **Traçar o trajeto real** | O traçado no mapa, que já vem ligado. |

Abaixo, o total (**"até N créditos"**), o **Saldo atual** e como ele fica **Após a operação**. Você só paga ao tocar em **Confirmar e otimizar**. Sem saldo, o app avisa antes: *"Saldo insuficiente — Pode custar até N créditos; você tem M."* Ao terminar, o aviso diz quanto foi usado — por exemplo, *"5 paradas em sequência · 7 créditos usados"*.

{% hint style="info" %}
**Exemplo.** A rota parte do galpão A, carrega também em B e descarrega em C, onde a viagem termina. São 3 galpões diferentes: o botão aparece. As passagens cobradas são B e C — **2 créditos** além da ordem dos clientes. Se B também recebesse o que volta, seriam 3.
{% endhint %}

Se você já tinha arrumado a ordem à mão e a otimização encontrar outra, ela **não passa por cima**: aparece o cartão **"A otimização sugere outra ordem"**, com **Aplicar** e **Manter a minha**.

## Próximo passo

* [Carga e descarga nos galpões](carga-e-descarga-nos-galpoes.md) — o que o motorista faz em cada galpão da rota.
* [Planejando o roteiro](planejando-o-roteiro.md) — os outros passos do planejamento.
* [O pedido não escolhe galpão](../orcamentos/pedido-sem-galpao.md) — a promessa ao cliente e o alcance de cada galpão.
* [Minha assinatura e créditos](../configuracoes/assinatura-e-creditos.md) — de onde saem os créditos.
