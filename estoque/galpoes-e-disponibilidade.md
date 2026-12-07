---
icon: warehouse
description: Crie seus galpões e entenda o bloqueio de estoque — a janela em que um item fica reservado e não pode ser alugado para dois clientes ao mesmo tempo.
---

# Galpões e disponibilidade

O galpão é o **lugar de onde seus [bens móveis](../primeiros-passos/glossario.md) saem e para onde voltam**. No LocFlow, cadastrar o galpão dá ao sistema o ponto de partida das entregas (o endereço e o alcance) e a base para calcular o **bloqueio de estoque** — a regra que impede você de alugar o mesmo item para dois clientes no mesmo período.

## Criando um galpão

O cadastro é guiado e simples:

- **Nome** — como sua equipe chama o galpão (ex.: "Galpão Nordeste").
- **Localização** — informe o CEP e o LocFlow completa o endereço; você confirma ou ajusta o pino no mapa.
- **Tipo de local** — Comercial, Industrial ou Rural.
- **Raio máximo de atendimento** — a distância máxima, a partir do galpão, para as entregas (ex.: 1,2 km).
- **Cobertura** — o interruptor **"Sempre avaliar cobertura de entrega nos orçamentos"**, que já vem ligado. Com ele, o estoque deste galpão só conta nos orçamentos para entregas dentro do raio. Veja [abaixo](#cobertura-de-entrega).
- **Fuso horário** — preenchido automaticamente pelas coordenadas do endereço.

{% hint style="info" %}
O endereço vira a **origem das rotas** e o raio define até onde você atende. Por isso vale posicionar o pino com capricho — é dele que sai o cálculo de frete e o traçado das entregas.
{% endhint %}

{% hint style="info" %}
**Galpão e loja são cadastros diferentes.** O galpão **guarda** o material; a **loja** (em **Estoque › Lojas**) é onde o cliente **retira e devolve**. Toda loja é ligada a um galpão. Os dois podem ficar no **mesmo endereço** — a primeira loja nasce sozinha junto do primeiro galpão — ou em **endereços diferentes**: aí o material que o cliente vai buscar precisa chegar à loja antes, e o app mostra a transferência pendente. Veja [Lojas](lojas.md).
{% endhint %}

{% hint style="success" %}
**Por que isso te faz faturar mais:** com galpão e raio definidos, o LocFlow já sabe de onde sai a entrega e até onde compensa atender. Você cota frete na hora, não promete entrega fora do alcance e organiza as rotas a partir do ponto certo — menos viagem perdida, mais pedido fechado.
{% endhint %}

## Cobertura de entrega: o galpão confere o raio {#cobertura-de-entrega}

Com o interruptor **"Sempre avaliar cobertura de entrega nos orçamentos"** ligado, o galpão **confere o raio**: num pedido com entrega pela equipe, o estoque dele só conta se o endereço do cliente estiver dentro do raio de atendimento. É o que impede o orçamento de prometer cadeiras que estão num galpão que não chega até o cliente.

> Se o Norte tem 100 e o Sul tem 100, mas só o Norte chega ao cliente, o pedido pode ter no máximo 100.

E o pedido **não fica preso a um galpão**: um pedido que mais de um galpão alcança pode sair de qualquer um deles — o sistema reserva do grupo, e o roteiro escolhe de onde sai.

| Situação | O que vale |
| --- | --- |
| **Algum galpão confere o raio** | Cada pedido com entrega conta só com os galpões que alcançam o endereço dele. |
| **Nenhum galpão confere** | Todo pedido conta com o **estoque da empresa inteira**. Nenhum endereço é localizado para isso. |
| **Alguns conferem, outros não** | Vale a regra que você escolher em **Regras de estoque › "Locais que contam nas entregas"**: **Todos os locais** (padrão) ou **Só os galpões que conferem o raio e alcançam o endereço**. |
| **Loja** | Não entrega: o estoque dela conta só para a retirada no balcão. |

Para conferir, o LocFlow usa o ponto do endereço no mapa; um endereço salvo sem ponto é localizado automaticamente, por 1 crédito. Os avisos que o orçamento mostra, e o que muda com o bloqueio de estoque ligado ou desligado, estão em [O pedido não escolhe galpão](../orcamentos/pedido-sem-galpao.md).

## Bloqueio de estoque: o coração da disponibilidade

O **bloqueio de estoque** é a **janela de tempo em que um item fica reservado** para um cliente e, portanto, **indisponível para outro**. É o que impede o erro mais clássico de uma locadora: alugar a mesma tenda para duas festas no mesmo fim de semana.

### O bloqueio acompanha a saída e a volta do material

A base do cálculo **não se configura**, porque ela é ditada pela realidade: o item fica bloqueado **do momento em que sai do galpão até o momento em que volta**. É a saída que tira o item de circulação — não o evento. O material sai **antes** de o evento começar (para dar tempo de montar) e volta **depois** de ele acabar (porque alguém precisa ir buscar).

```mermaid
flowchart LR
    A["Item disponível"] --> B["Sai do galpão<br/>a entrega ou a retirada pelo cliente"]
    B --> C["Fora — o evento acontece aqui dentro"]
    C --> D["Volta ao galpão<br/>o recolhimento ou a devolução"]
    D --> E["Preparo"] --> F["Item disponível de novo"]
```

{% hint style="info" %}
**Quando a ponta é do cliente, vale o dia todo.** Se ele retira ou devolve na loja, existe uma data contratada mas não existe hora garantida — então o LocFlow reserva o dia inteiro. Combine um horário com o cliente e a janela aperta sozinha.
{% endhint %}

### A política: quanta folga somar

Em **Regras de estoque** (em Ajustes > Motores, ou no menu do Estoque) você escolhe **uma política**, que vale para a operação inteira. São **duas** opções, e a única diferença entre elas é a folga:

| Política | Quando o item fica reservado | Indicada para |
| --- | --- | --- |
| **Mínimo justo** | Exatamente da saída até a volta, sem nenhuma folga | Operação bem previsível, com horário confirmado nas duas pontas |
| **Com folga** *(recomendada)* | O mesmo período, esticado por um tempo extra antes e depois | Praticamente todo mundo — é o padrão de uma locadora nova |

{% hint style="warning" %}
**Use folga.** O "Mínimo justo" é apertado demais para a maioria: ele assume que tudo acontece no horário previsto, e o LocFlow libera o item para o próximo cliente no minuto seguinte ao retorno esperado. Um atraso de trânsito vira problema de dois pedidos em vez de um.
{% endhint %}

### As duas folgas: equipe e cliente

A folga não é um número só, porque o atraso tem **naturezas diferentes**. São quatro campos, todos **em minutos**:

| A folga de… | Cobre o quê | Padrão |
| --- | --- | --- |
| **Equipe** (antes / depois) | Você entrega e recolhe: trânsito, rota mais lenta que o previsto, uma parada que demorou. | **60 min** de cada lado |
| **Cliente** (antes / depois) | Ele retira e devolve na loja: aparece mais tarde, remarca, devolve só no dia seguinte. | **0** — a ponta dele já vale o dia todo |

Numa operação **mista**, cada ponta usa a folga do seu grupo: se a sua equipe entrega e o cliente devolve, a abertura do bloqueio usa a folga de **equipe** e o fechamento usa a de **cliente**.

**Como estimar sem ter os dados?** Pense no **pior atraso comum do último mês** (não o desastre isolado — o que se repete toda semana), ou no tempo de **uma volta extra até o galpão**. Se o retorno de rota leva 45 minutos, é isso que vai na folga de equipe *depois*. E se o cliente às vezes devolve no dia seguinte, uma folga de cliente de **1440 minutos** (um dia) te protege disso.

{% hint style="success" %}
**Por que isso protege seu faturamento:** o bloqueio certo evita o pior pesadelo da locação — prometer o que você não tem. Sem reserva dupla, sem cliente na mão na hora do evento, sem prejuízo de remarcar às pressas. A folga ainda te dá fôlego para conferir e preparar o material entre uma locação e outra.
{% endhint %}

### O sistema avisa quando as datas não fecham

Existe uma regra que o LocFlow passou a cobrar: **o bloqueio precisa cobrir toda a operação, e a operação precisa cobrir o evento**. Se um orçamento sair disso — a janela ajustada à mão para menos do que o vai e volta real, ou um recolhimento agendado antes de o evento terminar —, o app **avisa e pede correção antes de você seguir**, em vez de deixar passar calado.

{% hint style="success" %}
Isso é proteção, não burocracia: cada aviso desses representa um pedido que você teria fechado prometendo um item que ainda estaria na rua. Entenda a regra inteira em [Duração, cobrança e bloqueio de uso](../orcamentos/duracao-e-bloqueio.md#a-regra-que-o-locflow-cobra-de-voce).
{% endhint %}

## Bloquear (ou permitir) orçamento sem estoque {#bloquear-ou-permitir-orcamento-sem-estoque}

Nas mesmas Regras de estoque existe uma chave que decide **o que acontece quando falta item para fechar um pedido**: **"Bloquear orçamento sem estoque"**.

- **Ligada (padrão):** o LocFlow **não deixa fechar** um orçamento se algum item não tem estoque disponível na janela de bloqueio. É a regra da casa "não aluga o que não tem" — segura, recomendada para a maioria.
- **Desligada:** você **permite** fechar mesmo sem estoque cheio — mas de forma **controlada**, não ilimitada.

A chave vale para **orçamentos e reservas**. No roteiro, a falta de material nos galpões da rota **só avisa**, com a chave ligada ou desligada. Veja [Galpões da rota](../logistica/galpoes-da-rota.md#ao-salvar).

{% hint style="warning" %}
**Desligar cobra um termo de responsabilidade.** Com a chave desligada, o app passa a pedir, no fechamento do pedido, que você **assuma explicitamente** o compromisso de suprir o que falta. Não é uma formalidade: é o momento em que você declara que consegue comprar, sublocar ou remanejar o material a tempo. Se não consegue, o lugar de resolver isso é antes — mantendo a chave ligada.
{% endhint %}

### Teto de overbooking: sobre-reservar com limite

Ao **desligar** o bloqueio, aparece o campo **"Teto de overbooking"** — quanto você aceita reservar **acima** do estoque físico, em porcentagem. É o mesmo modelo de companhias aéreas e hotéis: aceitar um pouco além do que se tem, sabendo que dá para suprir a diferença (comprando, sublocando ou remanejando).

- O padrão é **10%** — um valor conservador e bastante usado no mercado.
- Exemplo: com **10 cadeiras** e teto de **10%**, você pode reservar até **11**. A 12ª já é barrada.
- Use **0%** para permitir **sem limite** (o LocFlow nunca barra por falta de estoque).

| Chave "Bloquear sem estoque" | Comportamento ao fechar |
| --- | --- |
| **Ligada** | Barra qualquer pedido acima do estoque disponível |
| **Desligada, teto 10%** | Permite reservar até 10% acima do físico; barra além disso |
| **Desligada, teto 0%** | Permite qualquer quantidade (sem limite) |

### Quando o negócio já foi fechado e o estoque não cobre

Um pedido pode ser **ganho** e, só depois, o estoque deixar de cobrir — por exemplo, dois orçamentos diferentes reservam o mesmo item, ou você deu baixa/avaria entre a proposta e o fechamento. Nesse caso o LocFlow **nunca cancela a venda** (negócio fechado é compromisso): a reserva é aplicada mesmo assim e você recebe um aviso **"Estoque descoberto"** na Central de Notificações, com o pedido e a quantidade que faltou — para providenciar o suprimento a tempo.

{% hint style="warning" %}
Mantenha o bloqueio **ligado** se você não quer correr o risco de sobrevender. Só desligue (com um teto) se a sua operação realmente consegue suprir a diferença na hora — a responsabilidade de honrar o pedido passa a ser sua.
{% endhint %}

## Situação real: o mesmo item, dois clientes, datas que encostam

A Maria aluga **30 cadeiras**. O Cliente A faz uma festa no **sábado**; o Cliente B, um almoço no **domingo**.

A equipe da Maria entrega sexta de manhã e recolhe **domingo às 18h**. Repare que o evento do Cliente A é só no sábado, mas as cadeiras ficam fora de sexta a domingo — é a **operação**, não o evento, que define o bloqueio.

- **Mínimo justo:** as cadeiras contam como livres às 18h de domingo, cravado. Se a rota atrasar uma hora, o LocFlow já terá oferecido as mesmas cadeiras para o almoço do Cliente B.
- **Com folga de equipe (60 min depois):** o bloqueio só fecha às 19h. A hora de trânsito está coberta e ninguém promete cadeira que está na estrada.
- **Se o Cliente B devolvesse na loja:** a ponta seria dele, e valeria o dia inteiro — porque não há hora garantida de devolução.

O resultado: a Maria fecha os dois pedidos **com tranquilidade** ou sabe, na hora, que precisa de mais cadeiras — em vez de descobrir o problema no domingo de manhã.

## Acompanhando o estoque no dia a dia

O bloqueio protege você **na hora de fechar** o pedido. Para ver o que existe no galpão agora e o que estará livre numa data futura, use o [Painel de Estoque](painel.md): ele abre no **agora** (o que está na prateleira, pronto para sair) e, quando você escolhe um período, mostra a **previsão** — com os pedidos que seguram cada item, do dia da entrega até o dia em que o item fica livre de novo (o retorno mais o tempo de preparo).

Veja [O estoque de agora e a previsão](posicao-e-previsao.md). Para ver o que cada galpão vai ter depois dos roteiros em aberto — e o que a empresa já prometeu sem galpão —, veja [Estoque por galpão e previsão pelos roteiros](estoque-por-galpao.md).

## Próximo passo

Cadastre o ponto de atendimento do cliente em [Lojas](lojas.md), veja como o pedido caminha em [O ciclo de um pedido](../conceitos/ciclo-de-um-pedido.md) e ajuste suas regras em [Motores operacionais](../configuracoes/motores-operacionais.md#motor-de-estoque). Para entender a janela de bloqueio por dentro, veja [Duração, cobrança e bloqueio de uso](../orcamentos/duracao-e-bloqueio.md). Em dúvida sobre um termo? Consulte o [Glossário](../primeiros-passos/glossario.md) ou veja [Onde tirar dúvidas](../primeiros-passos/onde-tirar-duvidas.md).
