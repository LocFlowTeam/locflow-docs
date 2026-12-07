---
icon: truck-ramp-box
description: Na rua, o aplicativo leva o motorista a cada galpão da rota na hora certa — para carregar antes dos clientes e descarregar na volta. O estoque de cada galpão muda pelo que a equipe registra ali.
---

# Carga e descarga nos galpões

Quando o roteiro foi planejado com os [galpões da rota](galpoes-da-rota.md), a execução segue a mesma ordem: o aplicativo leva o motorista a **cada galpão na hora dele**, mostra o que carregar (ou descarregar) ali e registra o que de fato subiu ou desceu do veículo.

{% hint style="info" %}
**O que a equipe registra é o que o estoque baixa.** A carga de cada galpão sai do estoque **daquele** galpão pelo que o motorista confirmar — não por estimativa. É por isso que cada passagem pede conferência item a item.
{% endhint %}

```mermaid
flowchart LR
    A["Galpão de partida<br/>Registrar carga"] --> B["Outro galpão de carga<br/>Confirmar carga e sair"]
    B --> C["Clientes"]
    C --> D["Galpão de chegada no caminho<br/>Confirmar descarga e sair"]
    D --> E["Onde a viagem termina<br/>Confirmar descarga e concluir"]
```

## No galpão de partida, antes de sair {#na-partida}

No preparo, o aplicativo abre **"Carregar em {galpão}"** com o que sai dali. O texto de cima diz se tudo sai deste galpão ou só uma parte:

* *"Todo o material deste roteiro sai daqui."*
* *"Daqui sai parte do material; o resto você carrega nos outros galpões da rota."*

Cada item aparece com a foto e **"Esperado: N"**, e um seletor **−/+** para ajustar ao que de fato subiu. Confira e toque em **Registrar carga em {galpão}**.

Depois disso a tela vai para **"Pronto para sair de {galpão}"**, com **"Carga registrada"** (e, se a rota carrega em outros lugares, *"O restante você pega nos outros galpões da rota."*). Registre a saída como sempre, em **Registrar saída do galpão** — veja [Execução em campo](execucao-em-campo.md#sair-do-galpao).

{% hint style="info" %}
Quando todo o material está nos outros galpões, a partida mostra **"Nada a carregar aqui"** — *"Todo o material deste roteiro está nos galpões de coleta. Siga para a primeira parada."*
{% endhint %}

## Num galpão de carga, no caminho {#no-caminho}

Quando chega a vez de um galpão de carga — sempre **antes** do próximo cliente que depende dele —, ele toma a tela: **"Carregar em {galpão}"**, com *"Parte do material deste roteiro sai daqui. Confira o que está subindo no veículo — o estoque deste galpão é baixado pelo que você registrar."*

1. Ao chegar, toque em **Cheguei** (opcional — registra a hora da chegada). O celular guarda esse toque até a sua saída daquele galpão ser registrada (por **Confirmar carga e sair** ou por **Continuar sem carregar aqui**) ou até o roteiro terminar: se o aplicativo fechar antes, ao reabrir ele não pede de novo.
2. Confira os itens e ajuste as quantidades, se preciso.
3. Toque em **Confirmar carga e sair**.

Um toque só registra **a carga e a saída** do galpão, com a mesma localização. Aparece **"Carga registrada"**, e o aplicativo segue para o próximo ponto da rota.

### Continuar sem carregar aqui

Se não há nada para pegar naquele galpão, toque em **Continuar sem carregar aqui**. Se você já tinha tocado em **Cheguei**, a passagem também registra a sua saída dali; senão, o aplicativo apenas segue para o próximo ponto.

### Quando a saída do galpão não passa

Se o sistema recusar a saída de um galpão, o aplicativo nunca esconde isso:

* Em **Confirmar carga e sair** (ou **Confirmar descarga e sair**), a carga fica registrada e o aviso diz **"Carga registrada — a saída não"** (ou **"Descarga registrada — a saída não"**), com o galpão e o motivo.
* Em **Continuar sem carregar aqui** (ou **Continuar sem descarregar aqui**), aparece **"A saída de {galpão} não foi registrada"**, com o motivo. A equipe segue para o próximo ponto.
* Se outro celular da equipe **já registrou** a saída daquele galpão, não é erro: aparece **"A saída de {galpão} já estava registrada"**, o **Cheguei** guardado é liberado e a equipe segue.

### Quando a carga sai diferente do plano

O que acontece depende do parâmetro **"Carga diferente do planejado"**, no [Motor de Logística](../configuracoes/motores-operacionais.md#motor-de-logistica):

| Opção | No galpão |
| --- | --- |
| **Livre** | O aplicativo registra a quantidade que você confirmou, sem perguntar. |
| **Com motivo** *(padrão)* | Pede *"Por que a carga saiu diferente?"* — a resposta *"fica junto do registro desta passagem"*, que é onde alguém vai procurar quando for explicar o saldo do galpão. |
| **Bloquear** | Só deixa registrar a quantidade planejada: *"Volte às quantidades do plano — ou peça para alguém ajustar o roteiro."* |

### Longe do galpão

A carga usa a localização do celular. Se você está fora da distância aceita, abre a folha **"Confirmar carga em {galpão}"** com a medição (*"Você está a … m do local · aceito até … m"*), o botão **Verificar de novo** e uma lista de motivos para marcar — *Condomínio/galpão grande*, *Estacionei longe*, *Carregando/descarregando na rua*, entre outros. Marcado o motivo, a carga é registrada, e a justificativa fica no histórico da viagem.

## Num galpão de chegada, no caminho {#na-chegada}

Quando o roteiro descarrega em **mais de um** galpão, os que vêm antes do último são paradas no caminho: o aplicativo leva a equipe até cada um — **se houver algo a bordo**. A tela é **"Descarregar em {galpão}"**:

> Desça aqui o que voltou dos clientes. Confira cada item — o estoque deste galpão sobe pelo que você registrar.

Cada item mostra **"A bordo: N"**. Confira e toque em **Confirmar descarga e sair**. Se não for descarregar ali, use **Continuar sem descarregar aqui**.

## Onde a viagem termina {#de-volta}

A viagem da equipe termina no **último galpão de chegada** do roteiro. Sem nenhum escolhido, é o galpão de partida, como sempre. Se a descarga nesse galpão ficar no meio da rota, com clientes depois dela, ela é uma parada do caminho, e a viagem termina no galpão de partida. É para lá que a tela do retorno leva a equipe (**"Volte ao {galpão}"**), é ali que a localização do retorno é conferida e é ali que acontece a última parada, a descarga:

> Última parada: desça o que voltou no veículo. Confira cada item — o que ficar sem registro também é lançado neste galpão, como não conferido pela equipe.

Toque em **Confirmar descarga e concluir**. O mesmo toque registra a **descarga** e o **retorno**: aparece **"Retorno registrado — Roteiro concluído."** Quando a viagem termina num galpão que não é o de partida, a tela final diz *"A viagem terminou. Todos os movimentos foram finalizados."*

{% hint style="info" %}
**E o caminho de volta ao galpão de partida?** A distância, o tempo e o preço calculados no planejamento continuam contando a volta do veículo ao galpão de partida — é um trajeto real. O que muda é onde a equipe descarrega e confirma o fim da viagem.
{% endhint %}

{% hint style="info" %}
**Voltaram para o galpão de partida?** O cartão avisa: *"Voltaram para {galpão}? A descarga fica lá — o app confere pelo GPS ao confirmar."* Se a localização mostrar que vocês estão mais perto do galpão de partida, a descarga e o retorno ficam nele, e aparece *"Descarga em {galpão}. Roteiro concluído."* O que não foi contado desce no mesmo galpão: o caminhão nunca fica dividido entre dois.
{% endhint %}

{% hint style="info" %}
**Descarregou, mas o retorno não passou?** Aparece *"Descarga registrada — Confirme a chegada ao galpão para concluir o roteiro."* É só registrar a chegada para fechar a viagem.
{% endhint %}

Se você tocar em **Continuar sem descarregar aqui**, o aplicativo vai para a tela **"Volte ao {galpão}"**, com **Cheguei ao galpão**. Ao concluir, **o que voltou no veículo é considerado descarregado no galpão onde vocês estão** (entre esse galpão e o de partida, o mais perto pela localização; sem localização, o de partida), marcado como não conferido pela equipe. Depois, no registro da viagem ("Como foi registrado"), fica escrito: *"A equipe não registrou a descarga em {galpão}. O que voltou no veículo foi considerado descarregado ali."*

{% hint style="info" %}
**Quem ainda usa o aplicativo antigo** não vê os galpões de chegada e volta ao galpão de partida. A chegada ali continua aceita — e o que voltou no veículo é considerado descarregado no galpão onde a equipe está, o mais perto pela localização (sem localização, o galpão de partida).
{% endhint %}

## A conferência abre onde o material desceu {#conferencia}

Com a [conferência na devolução](conferencia.md) ligada, o material recolhido **não volta direto para a prateleira**: ele espera a conferência **no galpão onde foi descarregado**. A tela da descarga avisa: *"… o que foi recolhido entra na conferência do retorno deste galpão e só volta ao estoque quando ela for concluída; o que não foi entregue volta ao estoque pelo que você registrar."* A frase segue a regra que cada pedido tinha quando saiu, e não a configuração de hoje: com pedidos de regras diferentes no mesmo roteiro, ela diz que *"parte do que foi recolhido entra na conferência"*. Só a sobra de entrega — o que saiu e não foi entregue — volta direto. Na fila de conferência, o nome do galpão aparece no cabeçalho de cada retorno e, quando você tem mais de um galpão, numa coluna **Galpão**. Quem confere num galpão vê o que desceu ali.

## Sem sinal no galpão {#sem-sinal}

Galpão costuma ter sinal ruim. A carga e a descarga **são guardadas no celular** e enviadas quando a conexão voltar:

* *"Carga salva sem sinal — será enviada antes das próximas paradas, ao reconectar."*
* *"Descarga salva sem sinal — será enviada ao reconectar. Depois, confirme a chegada para concluir."*

Se um registro voltar recusado, a faixa **"Um registro não foi enviado"** (ou *"N registros não foram enviados"*) mostra qual — por exemplo, *"Carga · Galpão Norte"* — com **Justificar**, **Tentar** e **Descartar**. A viagem não conclui com registro pendente: *"Reenvie ou descarte o registro acima antes de concluir."*

## Execução em lote (retroativa) {#execucao-em-lote}

Ao [registrar uma viagem depois](execucao-em-lote.md), um roteiro planejado com mais de um galpão ganha a seção **"O que saiu de cada galpão"**: um resumo por galpão (*"… — como o plano previa"*) e o botão **Conferir**, que abre a carga de cada um para ajustar. O galpão de partida aparece como **"{galpão} · de onde a rota saiu"**. As mesmas regras de "Carga diferente do planejado" valem aqui.

## Próximo passo

* [Galpões da rota](galpoes-da-rota.md) — como o roteiro decide por onde a equipe passa.
* [Execução em campo](execucao-em-campo.md) — o resto da execução, parada a parada.
* [Conferência na devolução](conferencia.md) — a triagem do que voltou.
