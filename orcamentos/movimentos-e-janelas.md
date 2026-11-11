---
icon: calendar-clock
description: Como o orçamento organiza a ida e a volta dos seus itens — os movimentos, quem leva e as janelas de horário.
---

# Movimentos e janelas

Quando você monta um orçamento, não basta dizer **o que** vai sair: o LocFlow também ajuda a definir **quando** os itens se movem e **quem** os leva. Essa parte do formulário é a seção de **movimentos logísticos** — o "vai e volta" do pedido.

A boa notícia: você não precisa preencher tudo de uma vez. Dá para começar com um "ainda não sei" e refinar depois. E o que muda entre **locação** e **venda** o sistema já cuida sozinho.

{% hint style="info" %}
Esta página fala da seção de movimentos **dentro do orçamento**. Para entender a operação em campo depois que o pedido é fechado, veja [Visão geral da logística](../logistica/visao-geral.md).
{% endhint %}

## O conceito: um movimento logístico

Um **movimento logístico** é cada deslocamento dos seus itens. O LocFlow descreve cada movimento com três informações, na própria ajuda da tela:

> **Entrega** é quando os itens são levados ao local do evento. **Retirada** é quando são recolhidos após o evento. Cada movimento tem uma **data** e um **intervalo de horário**.

Ou seja, todo movimento responde a três perguntas:

- **Para onde vai?** (o destino — de qual galpão sai é decidido no [roteiro](pedido-sem-galpao.md))
- **Quando?** (a data e a janela de horário)
- **Quem faz?** (a sua equipe leva/busca, ou o cliente vai até a loja)

### Locação tem duas pontas; venda tem uma

A diferença mais importante depende da **natureza** do orçamento (entenda em [Locação e venda](../conceitos/locacao-e-venda.md)):

| | Locação (aluguel) | Venda |
| --- | --- | --- |
| **Movimentos** | **Saída** (entrega) **e** retorno (retirada) | Só a **saída** (entrega) |
| **O item** | Vai e **volta** | Sai em **definitivo** |
| **Na tela** | Dois grupos: saída → retorno | Um grupo só |

Em locação, a seção mostra dois blocos encadeados — primeiro a **saída do material**, depois o **retorno** —, com um separador entre eles indicando que um acontece **depois** do outro. Em venda, o ciclo termina na entrega, então o segundo bloco simplesmente não aparece.

## Quem leva e quem busca

Cada ponta do movimento tem uma decisão simples — **"Quem leva o material?"** na saída e **"Quem traz de volta?"** no retorno:

- **Equipe entrega** / **Equipe recolhe** (o padrão): seus itens vão até o destino. Esse é o movimento "com deslocamento". Aqui você informa **onde** e **quando** — não de qual galpão, que é [decisão do roteiro](pedido-sem-galpao.md).
- **Cliente retira** (na saída) ou **Cliente devolve** (no retorno, só em locação): o cliente vem até você. Aqui não há endereço de destino — basta dizer **em qual loja** e **em que data**.

{% hint style="info" %}
Quando o cliente retira, a entrega "pela equipe" some — não há trajeto para montar. O mesmo vale para a devolução no retorno. Você só escolhe a loja e a data.
{% endhint %}

{% hint style="info" %}
Se você definiu uma **[forma de operação](../configuracoes/motores-operacionais.md#motor-de-logistica)** no Motor de Logística (só balcão ou só rota), esses botões já vêm no formato certo e ficam recolhidos em **"Operação avançada"** — abra só quando um pedido fugir do padrão. Na forma **mista** (padrão), eles ficam sempre à mão.
{% endhint %}

## As janelas de horário

Aqui está o coração da seção: a **janela** de cada movimento — a data mais a faixa de horário em que ele deve acontecer. Ao tocar no "?" ao lado de **Janela de Entrega** (ou de Retirada), o LocFlow explica os três conceitos abaixo. Os textos a seguir são exatamente os da ajuda do app.

### Movimento

> Entrega é quando os itens são levados ao local do evento. Retirada é quando são recolhidos após o evento. Cada movimento tem uma data e um intervalo de horário.

### Intervalo Salvo

> Selecione um horário predefinido: o **Horário Comercial** da organização para aquele dia da semana, ou um **Período** cadastrado (ex.: Manhã, Tarde). As opções são ordenadas pelo horário de encerramento.

Na prática, ao escolher "Intervalo Salvo" você vê uma lista de opções prontas. A opção de **Horário Comercial** aparece com a faixa daquele dia (por exemplo, *Horário Comercial (08:00–18:00)*) e os **Períodos** que você cadastrou (Manhã, Tarde…) aparecem logo abaixo. Se o dia escolhido cair fora do expediente, a opção de horário comercial aparece **desabilitada** como *Fora do Horário Comercial* — é o sistema te avisando que aquele dia não tem expediente.

{% hint style="success" %}
**Por que isso te poupa tempo:** ao trocar a data, o LocFlow já re-seleciona a primeira janela salva disponível para o novo dia. Você cadastra seus horários uma vez (em [Horários e sazonalidades](../configuracoes/horarios-e-sazonalidades.md)) e o resto vira clique.
{% endhint %}

### Intervalo Exclusivo

> Defina uma **janela personalizada**. Informe o horário **máximo** de entrega/retirada. O sistema calcula automaticamente o **início** com base no **intervalo mínimo logístico** configurado.

É a opção para quando o caso foge do padrão. Você informa só o horário-limite ("Entregar até no máximo…") e o LocFlow recua o início sozinho, usando o **intervalo mínimo logístico** que você configurou (o tempo de folga que sua operação precisa). Se quiser, depois ajusta o início manualmente.

{% hint style="info" %}
Se você não tem horário comercial nem períodos cadastrados, o seletor "Salvo × Exclusivo" nem aparece — a janela já entra direto no modo exclusivo (você informa o horário-limite).
{% endhint %}

### As validações da janela

Ainda na mesma ajuda, o LocFlow resume as regras que ele cobra de você:

> A data de **entrega não pode ser posterior à data do evento**. Se entrega e evento forem **no mesmo dia** e o evento tiver horário definido, a entrega deve ser **concluída antes** do horário do evento.

Além dessas, há a checagem óbvia de coerência: no intervalo exclusivo, **o início precisa ser anterior ao fim**.

#### Quando o intervalo fica apertado

Se você montar um intervalo exclusivo **menor** que o seu intervalo mínimo logístico, o LocFlow não te bloqueia — ele te **avisa**. Aparece a mensagem *"Intervalo mínimo não respeitado"* com duas saídas:

- **Aceito correr o risco** — mantém a janela apertada (você assume o risco de atraso).
- **Definir novo intervalo** — limpa a janela para você refazer com folga.

{% hint style="warning" %}
Janela apertada é uma decisão sua, não um erro. Mas é por isso que existe o aviso: uma entrega sem folga vira atraso em campo, e atraso com o cliente custa caro. Use "correr o risco" com consciência.
{% endhint %}

### Combinei a janela com o cliente?

Logo abaixo da janela há um detalhe pequeno que rende muito: o botão **"Já combinei esta janela com o cliente"**. Marcar isso diz ao LocFlow que aquele horário é um **combinado**, não só uma estimativa sua — informação que o planejamento de roteiro usa depois para tratar a parada com mais firmeza. Deixe desmarcado enquanto for só um palpite seu.

### O que essas janelas fazem com o seu estoque

Vale saber: **é daqui que sai o bloqueio de estoque**. O LocFlow não olha as datas do evento para decidir por quanto tempo um item fica indisponível — ele olha estes movimentos, porque é a **saída** que tira o item do galpão e o **retorno** que o traz de volta.

| O que você preenche aqui | O que vira lá no bloqueio |
| --- | --- |
| Janela da **entrega** pela equipe | O **início** da janela abre o bloqueio |
| Janela do **recolhimento** pela equipe | O **fim** da janela fecha o bloqueio |
| **Retirada ou devolução no galpão** pelo cliente | Vale o **dia inteiro** — não há hora garantida |
| Movimento sem horário definido | Vale o **dia inteiro** daquela data |

Sobre esse período as Regras de estoque ainda somam a **folga** configurada. Por isso, definir o horário de um movimento não é burocracia: **quanto mais preciso o horário, mais apertado (e mais rentável) o bloqueio**. Uma retirada marcada para "terça, das 14h às 18h" libera o item na terça à noite; a mesma retirada sem horário trava a terça inteira.

{% hint style="warning" %}
**As datas precisam fazer sentido entre si.** O material tem de sair **antes** de o evento começar e voltar **depois** de ele terminar. Se você agendar um recolhimento antes do fim do evento, o LocFlow avisa e pede correção — não deixa passar. Entenda a regra em [Duração, cobrança e bloqueio de uso](duracao-e-bloqueio.md#a-regra-que-o-locflow-cobra-de-voce).
{% endhint %}

#### E se eu mudar a janela depois de fechar o pedido? {#mudar-a-janela-depois}

O bloqueio **não fica congelado** no que valia no dia do fechamento: ao editar um pedido **já ganho**, ele é **recalculado sobre as datas novas**. Adiou a entrega em uma semana? O item deixa de ficar preso na semana antiga e passa a ficar preso na nova, liberando aquela agenda para outro cliente.

Duas consequências que vale conhecer **antes** de remarcar:

* **Se você definiu um bloqueio manual** para aquele pedido, é ele que prevalece — e ele precisa **cobrir a logística nova**. Se não cobrir, a edição é recusada até você ajustá-lo.
* **A remarcação passa por uma nova checagem de disponibilidade.** Se a data nova cair numa janela em que o material já está comprometido, o LocFlow **não deixa salvar** (*"Não há estoque disponível para todos os itens na janela de uso"*).

Os efeitos completos de mexer num pedido fechado — no roteiro, no estoque e no parceiro — estão em [Quando um pedido muda depois de fechado](../logistica/quando-um-pedido-muda.md#mudar-a-data).

## "Ainda não sei quando" (o a definir)

Nem todo orçamento já nasce com data fechada. Por isso, ao definir a data de um movimento, existe a saída **"Ainda não sei"** — o movimento passa a ser lido como *"Entrega a definir"* (ou *"Recolha a definir"*), com um lembrete discreto do prazo e um **Editar** para fechar a data quando o cliente confirmar:

| Situação | O que o LocFlow lembra |
| --- | --- |
| Entrega, locação | *Defina a entrega até a reserva do orçamento* |
| Entrega, venda | *Defina a entrega até a venda do orçamento* |
| Retirada (equipe) | *Defina a retirada até a reserva do orçamento* |
| Retirada no galpão (locação) | *Defina a data da retirada no galpão até a reserva do orçamento* |
| Retirada no galpão (venda) | *Defina a data da retirada no galpão até a venda do orçamento* |
| Devolução no galpão | *Defina a data da devolução no galpão até a reserva do orçamento* |

Em outras palavras: você pode mandar o orçamento para o cliente **sem** a data ainda fechada, mas precisa defini-la **antes de ganhar o pedido** (reservar, na locação; vender, na venda). O sistema te cobra na hora certa — não antes.

{% hint style="success" %}
**Para quem está começando:** não trave seu orçamento esperando o cliente decidir a data. Deixe "ainda não sei", envie a proposta e refine quando ele confirmar. O prazo só aperta no fechamento.
{% endhint %}

## De onde sai o material {#de-onde-sai}

O orçamento **não escolhe galpão**. Ele responde se a empresa consegue atender o pedido nas datas pedidas; de **qual galpão** o material sai é decidido depois, por quem monta o [roteiro](../logistica/galpoes-da-rota.md).

### Um pedido pode contar com o estoque de vários galpões {#varios-galpoes}

Ao conferir a disponibilidade, o LocFlow olha o estoque da **empresa**, não o de um galpão só. Um pedido de 200 com 180 num galpão e 20 noutro é atendido — e o roteiro passa nos dois para carregar.

Quando seus galpões **conferem o raio de entrega**, a conta fica mais justa: um pedido com entrega conta só com os galpões que **alcançam o endereço** dele. Cem cadeiras no Norte e cem no Sul não viram 200 para um cliente que só o Norte alcança. Os avisos do orçamento, a regra para quem não confere o raio e o que muda com o bloqueio de estoque ligado ou desligado estão em [O pedido não escolhe galpão](pedido-sem-galpao.md).

{% hint style="info" %}
**Como isso fica na rua.** No planejamento, o roteiro declara de quais galpões sai e onde descarrega na volta; ao salvar, o LocFlow confere o estoque de cada um e reparte a carga. Em cada galpão, o motorista registra o que carregou ali — e é por isso que o estoque de cada galpão baixa pelo que de fato saiu dele. Veja [Galpões da rota](../logistica/galpoes-da-rota.md) e [Carga e descarga nos galpões](../logistica/carga-e-descarga-nos-galpoes.md).
{% endhint %}

{% hint style="warning" %}
**Ainda usa o aplicativo antigo?** O galpão que ele deixa escolher no orçamento é ignorado — o pedido é salvo sem galpão. Atualize o aplicativo pela loja do seu celular.
{% endhint %}

## O recolhimento no mesmo endereço (locação)

Na locação, o recolhimento costuma ser no **mesmo lugar** da entrega. Por isso, quando a sua equipe entrega **e** recolhe, o bloco do retorno já vem com **"Mesmo endereço da entrega"** ligado: o endereço não aparece de novo, e você só define **quando** buscar.

Desligue a opção quando o recolhimento for em outro lugar: o retorno ganha um endereço próprio, que começa como uma cópia do endereço da entrega, só para este pedido.

{% hint style="info" %}
Se o cliente **retira na loja** (não há entrega pela equipe), não há o que acompanhar: o recolhimento pela equipe pede o endereço direto.
{% endhint %}

## Por porte: como cada operação usa esta seção

| Seu perfil | Como aproveitar |
| --- | --- |
| **Autônomo / pequeno** | Um galpão, datas no "ainda não sei" até o cliente confirmar, janela no Intervalo Salvo. O sistema escolhe a janela por você. |
| **Médio** | Vários galpões com raios bem cadastrados, períodos do dia (Manhã/Tarde) para padronizar janelas, e o "já combinei com o cliente" para o roteiro confiar nos horários. |
| **Grande** | O orçamento promete com os galpões que alcançam cada endereço, e o roteiro escolhe de onde sai; intervalos exclusivos para casos especiais; o intervalo mínimo logístico protege a operação de janelas apertadas em escala. |

## Situações reais

**"Vendi um lote de cadeiras usadas."** Orçamento de **venda**: só há o bloco de **entrega**. Escolha o destino e a data — de qual galpão sai fica para o roteiro. Sem retorno — o item sai em definitivo.

**"Aluguel de palco, o cliente busca e devolve."** Escolha **Cliente retira** e **Cliente devolve**. Some o endereço de destino dos dois lados; você só informa a loja e as datas de retirada e devolução.

**"Entrega e recolhimento no mesmo endereço."** Deixe **"Mesmo endereço da entrega"** ligado (o padrão na locação). Mexa só na data/janela do recolhimento.

**"O cliente ainda não decidiu a data."** Desligue **"Você sabe quando?"** nos movimentos. Envie o orçamento; defina as datas antes de **reservar** (locação) ou **vender** (venda).

**"O endereço ficou longe e nenhum galpão atende."** Confira o ponto do endereço no mapa. Se estiver certo, talvez seja o caso de ampliar o raio de um galpão — veja [O pedido não escolhe galpão](pedido-sem-galpao.md#como-a-tela-avisa).

## Próximo passo

- [Criando um orçamento](criando-um-orcamento.md) — a seção de movimentos no contexto do orçamento inteiro.
- [O pedido não escolhe galpão](pedido-sem-galpao.md) — a promessa com os galpões que alcançam o endereço.
- [Galpões e disponibilidade](../estoque/galpoes-e-disponibilidade.md) — cadastrar raio e endereço dos seus galpões.
- [Horários e sazonalidades](../configuracoes/horarios-e-sazonalidades.md) — montar o horário comercial e os períodos do dia.
- [Visão geral da logística](../logistica/visao-geral.md) — o que acontece com os movimentos depois do pedido fechado.
