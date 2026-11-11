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
    C --> D["Galpão de chegada<br/>Confirmar descarga e sair"]
    D --> E["Volta ao galpão de partida<br/>Confirmar descarga e concluir"]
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

1. Ao chegar, toque em **Cheguei** (opcional — registra a hora da chegada).
2. Confira os itens e ajuste as quantidades, se preciso.
3. Toque em **Confirmar carga e sair**.

Um toque só registra **a carga e a saída** do galpão, com a mesma localização. Aparece **"Carga registrada"**, e o aplicativo segue para o próximo ponto da rota.

### Continuar sem carregar aqui

Se não há nada para pegar naquele galpão, toque em **Continuar sem carregar aqui**. Se você já tinha tocado em **Cheguei**, a passagem também registra a sua saída dali; senão, o aplicativo apenas segue para o próximo ponto.

### Quando a carga sai diferente do plano

O que acontece depende do parâmetro **"Carga diferente do planejado"**, no [Motor de Logística](../configuracoes/motores-operacionais.md#motor-de-logistica):

| Opção | No galpão |
| --- | --- |
| **Livre** | O aplicativo registra a quantidade que você confirmou, sem perguntar. |
| **Com motivo** *(padrão)* | Pede *"Por que a carga saiu diferente?"* — a resposta *"fica junto do registro desta passagem"*, que é onde alguém vai procurar quando for explicar o saldo do galpão. |
| **Bloquear** | Só deixa registrar a quantidade planejada: *"Volte às quantidades do plano — ou peça para alguém ajustar o roteiro."* |

### Longe do galpão

A carga usa a localização do celular. Se você está fora da distância aceita, abre a folha **"Confirmar carga em {galpão}"** com a medição (*"Você está a … m do local · aceito até … m"*), o botão **Verificar de novo** e uma lista de motivos para marcar — *Condomínio/galpão grande*, *Estacionei longe*, *Carregando/descarregando na rua*, entre outros. Marcado o motivo, a carga é registrada, e a justificativa fica no histórico da viagem.

## Num galpão de chegada, na volta {#na-chegada}

Se o roteiro descarrega em outro galpão antes de voltar, o aplicativo leva a equipe até lá — **se houver algo a bordo**. A tela é **"Descarregar em {galpão}"**:

> Desça aqui o que voltou dos clientes. Confira cada item — o estoque deste galpão sobe pelo que você registrar.

Cada item mostra **"A bordo: N"**. Confira e toque em **Confirmar descarga e sair**. Se não for descarregar ali, use **Continuar sem descarregar aqui**.

## De volta ao galpão de partida {#de-volta}

A última parada é a descarga no galpão de onde a equipe saiu:

> Última parada: desça o que voltou no veículo. Confira cada item — o que ficar sem registro também é lançado neste galpão, como não conferido pela equipe.

Toque em **Confirmar descarga e concluir**. O mesmo toque registra a **descarga** e o **retorno**: aparece **"Retorno registrado — Roteiro concluído."**

{% hint style="info" %}
**Descarregou, mas o retorno não passou?** Aparece *"Descarga registrada — Confirme a chegada ao galpão para concluir o roteiro."* É só registrar a chegada para fechar a viagem.
{% endhint %}

Se você tocar em **Continuar sem descarregar aqui**, o aplicativo vai para a tela **"Volte ao {galpão}"**, com **Cheguei ao galpão**. Ao concluir, **o que voltou no veículo é considerado descarregado nesse galpão**, marcado como não conferido pela equipe. Depois, no registro da viagem ("Como foi registrado"), fica escrito: *"A equipe não registrou a descarga em {galpão}. O que voltou no veículo foi considerado descarregado ali."*

## A conferência abre onde o material desceu {#conferencia}

Com a [conferência na devolução](conferencia.md) ligada, o material recolhido **não volta direto para a prateleira**: ele espera a conferência **no galpão onde foi descarregado**. Na fila de conferência, o nome do galpão aparece no cabeçalho de cada retorno e, quando você tem mais de um galpão, numa coluna **Galpão**. Quem confere num galpão vê o que desceu ali.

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
