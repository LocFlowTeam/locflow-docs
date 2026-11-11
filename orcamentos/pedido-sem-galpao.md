---
icon: warehouse
description: O orçamento não escolhe de qual galpão o material sai — quem decide é o roteiro. Veja como o LocFlow promete ao cliente só o que os galpões que alcançam o endereço conseguem levar.
---

# O pedido não escolhe galpão

Ao montar um orçamento, você responde a uma pergunta só: **a empresa consegue atender este pedido, nestas datas?** De **qual galpão** o material sai não é assunto da venda. É decidido pela operação, quando alguém monta o [roteiro](../logistica/galpoes-da-rota.md).

Por isso a seção de movimentos do orçamento pede só **onde** e **quando**:

* **"Quem leva o material?"** — **Equipe entrega** ou **Cliente retira**.
* Na entrega pela equipe: o **endereço**, a marcação **"Este é o local do evento"** (no aluguel) e a **janela de horário**. Não há escolha de galpão.
* **"Quem traz de volta?"** (só no aluguel) — **Equipe recolhe** ou **Cliente devolve**. O recolhimento pela equipe pode usar o **"Mesmo endereço da entrega"**.
* Quando o cliente vem até você, aí sim você escolhe o lugar: **"Onde o cliente retira?"** abre **"Escolha a loja"**. A retirada e a devolução no balcão continuam presas à loja escolhida.

{% hint style="info" %}
**Um pedido que mais de um galpão alcança pode sair de qualquer um deles.** O sistema reserva o material do grupo de galpões, e o roteiro escolhe de onde sai. É a mesma frase que aparece ao lado da conferência de cobertura, no cadastro do galpão.
{% endhint %}

{% hint style="warning" %}
**Ainda usa o aplicativo antigo?** O galpão que ele deixa escolher no orçamento é **ignorado**: o pedido é salvo sem galpão, e de onde o material sai é decidido no roteiro. Acrescentar galpões à rota de um pedido pelo aplicativo antigo também não funciona mais. **Atualize o aplicativo** pela loja do seu celular.
{% endhint %}

## A promessa ao cliente: só com os galpões que alcançam o endereço {#a-promessa}

Cada galpão pode **conferir o raio de entrega** (veja [como ligar](#conferir-o-raio)). Quando algum galpão confere, um pedido com entrega pela equipe conta **só com o estoque dos galpões que alcançam o endereço dele** — o de entrega e, se for outro, o de recolhimento.

É a conta que você faria de cabeça. O próprio aplicativo explica, em Regras de estoque:

> Se o Norte tem 100 e o Sul tem 100, mas só o Norte chega ao cliente, o pedido pode ter no máximo 100.

Cem cadeiras no Norte e cem no Sul **não viram 200** para um cliente que só o Norte alcança. Mandar o caminhão do Sul atravessar a cidade não é uma promessa que a sua operação consegue cumprir — então o LocFlow não a faz.

E quem já foi prometido **continua prometido**. Se um galpão está todo comprometido com pedidos que só ele atende, o pedido novo é que fica sem. A tela diz isso com todas as letras, por exemplo:

> O Norte, único galpão que alcança este endereço, já tem as 100 unidades de Cadeira prometidas a pedidos que só ele atende. Falta 1 unidade para este pedido.

> O Sul, único galpão que alcança este endereço, tem 100 unidades de Cadeira, mas elas são necessárias a pedidos que também podem sair do Norte, e o Norte já está todo prometido. Falta 1 unidade para este pedido.

No aluguel, a frase diz também **quando** falta: num dia específico, ou "durante todo o período deste pedido".

{% hint style="success" %}
**Por que isso protege você:** a promessa que o vendedor faz no balcão é a mesma que o caminhão consegue cumprir. Sem ela, o estoque da empresa inteira parecia sobrar, o pedido fechava, e o problema só aparecia na véspera, quando ninguém tinha como levar o material até o cliente.
{% endhint %}

## Como a tela avisa {#como-a-tela-avisa}

| O que acontece | O que você vê no orçamento |
| --- | --- |
| **Falta material nos galpões que alcançam** (a empresa inteira teria) | A linha do item mostra **"Só N nos galpões que alcançam a entrega"** ou **"Nenhum nos galpões que alcançam a entrega"**. Abaixo, a frase que explica quem alcança e quanto falta, e como contar outro galpão: *"Para contar outro galpão, aumente o raio de atendimento dele ou desligue nele a conferência de cobertura."* |
| **Nenhum galpão alcança o endereço** | A linha mostra **"Fora da cobertura de entrega"**, e o aviso lista cada galpão com a distância e o raio dele: *"Nenhum galpão alcança este pedido: o endereço de entrega fica fora do raio de atendimento — …"*. As saídas: corrigir o endereço, aumentar o raio de um galpão ou desligar nele a conferência. |
| **O endereço não pôde ser localizado** | *"Não foi possível localizar o endereço de entrega para conferir o raio de atendimento dos galpões. Marque o ponto no mapa ou confira o logradouro, o município e a UF — e o CEP, se houver."* (A mesma frase existe para o endereço de recolhimento.) |
| **Sem crédito para localizar, ou o mapa não respondeu** | Sempre um aviso, nunca uma trava: *"Cobertura de entrega não conferida: não há crédito para localizar o endereço salvo."* — seguido de quais galpões o estoque contou: os que conferem o raio contam como se alcançassem o endereço, e os outros seguem a regra **"Locais que contam nas entregas"** (veja [Quem não confere o raio](#quem-nao-confere-o-raio)). |
| **Ainda sem endereço** | *"A cobertura de entrega será conferida quando houver endereço de entrega."* |

Depois de salvo, a [ficha do pedido](acompanhando-e-fechando.md) mantém o aviso enquanto a entrega pela equipe não sai: **"Nenhum galpão alcança este endereço"** — *"O roteiro pode sair de qualquer galpão, com aviso."* Ele fica sempre à vista na ficha, mesmo quando há outros avisos — nunca escondido no **"+N avisos"**.

{% hint style="info" %}
**Quer ver quem segura o material?** Toque no item em falta. A folha **"Quem segura"** mostra, para a entrega pela equipe, os galpões que alcançam aquele pedido e a empresa inteira, com os pedidos que ocupam cada um no período. Veja [As fichas do galpão e do item](../estoque/fichas-do-galpao-e-do-item.md#folha-quem-segura).
{% endhint %}

## Recusa ou aviso: a chave "Bloquear orçamento sem estoque" {#recusa-ou-aviso}

A mesma chave que decide o que fazer quando falta estoque decide o que fazer quando falta **alcance**. Ela fica em **Regras de estoque › Disponibilidade** (veja [Bloquear ou permitir orçamento sem estoque](../estoque/galpoes-e-disponibilidade.md#bloquear-ou-permitir-orcamento-sem-estoque)).

| Situação | Chave **ligada** (padrão) | Chave **desligada** |
| --- | --- | --- |
| Falta material nos galpões que alcançam | **Recusa.** A linha fica em vermelho e o orçamento não salva: *"Sem estoque para alguns itens nos locais que atendem o endereço de entrega…"* | Segue as regras de overbooking: até o teto passa; com teto em 0%, o app pergunta **"Sem estoque — reservar mesmo assim?"** |
| Nenhum galpão alcança o endereço | **Recusa:** *"… O orçamento não pode ser salvo assim."* | **Aviso** em âmbar — o orçamento salva. |
| Endereço que não se deixa localizar | **Recusa**, até você marcar o ponto ou corrigir o endereço. | **Aviso** em âmbar. |
| Cobertura não conferida (sem crédito, mapa fora) | Aviso | Aviso |

{% hint style="info" %}
**Pedido ganho que já estava fora do alcance.** Se você edita um pedido ganho sem mexer no endereço, a edição passa — com a frase *"O pedido já estava assim, e esta alteração não muda o endereço: dá para salvar. Ao trocar o endereço, ele precisa ficar dentro do raio de algum galpão."*
{% endhint %}

## Ligar a conferência do raio num galpão {#conferir-o-raio}

A conferência é do **galpão**, não do pedido. No cadastro do galpão, na seção **Cobertura**, fica o interruptor **"Sempre avaliar cobertura de entrega nos orçamentos"** — que já vem **ligado** num galpão novo e na configuração inicial. Logo abaixo, o aplicativo diz o que ele faz:

> O orçamento só conta o estoque deste galpão para entregas dentro do raio de atendimento. Para conferir, usamos o ponto do endereço no mapa; um endereço salvo sem ponto é localizado automaticamente, por 1 crédito.

O raio é o campo **"Raio máximo de atendimento"**, no mesmo cadastro (em quilômetros; aceita casas decimais, como 1,2 para 1.200 m).

Para ver de relance quem confere:

* Na **lista de galpões**, a coluna **"Nos orçamentos"** diz, para cada um: **Confere o raio**, **Atende qualquer endereço**, **Fora das entregas** ou **Não confere o raio**.
* Em **Regras de estoque › Disponibilidade › "Cobertura de entrega dos galpões"**, o resumo mostra quantos conferem (ex.: *"2 de 3 galpões conferem o raio"*) e o atalho **Ver galpões**. Se não houver crédito para localizar endereços, o aviso aparece ali, com **Comprar créditos**.

{% hint style="info" %}
**A retirada na loja não confere raio.** O cliente vem até você: não há distância a medir.
{% endhint %}

## Quem não confere o raio {#quem-nao-confere-o-raio}

### Nenhum galpão confere

É o caso de quem atende qualquer pedido de qualquer galpão. Desligue a conferência em todos, e **todo pedido conta com o estoque da empresa inteira**. Nenhum endereço é localizado para isso, e nenhum crédito é gasto.

### Alguns conferem, outros não

Aí a organização precisa decidir **uma regra para todos os pedidos**. O LocFlow pergunta na primeira vez que isso acontece — ao salvar o galpão que deixa a empresa nessa situação, na folha **"Locais que contam nas entregas"** (*"Para o estoque dos orçamentos com entrega, considerar:"*) — e a resposta pode ser mudada depois em **Regras de estoque**, no parâmetro de mesmo nome:

| Opção | O que o aplicativo diz |
| --- | --- |
| **Todos os locais** *(padrão)* | *"Nas entregas, os galpões que conferem o raio entram quando alcançam o endereço, e os outros galpões entram sempre. As lojas contam só para a retirada no balcão."* |
| **Só os galpões que conferem o raio e alcançam o endereço** | *"Nas entregas da equipe, os outros galpões e as lojas ficam de fora."* |

Passar para a segunda opção pede confirmação (**"Contar só os galpões que conferem o raio?"**), porque pedidos que hoje fecham somando material dos outros locais deixam de fechar.

{% hint style="warning" %}
**Sob "Só os galpões que conferem o raio", desligar a conferência num galpão o tira das entregas.** O cadastro avisa na hora: *"Pela regra de estoque da organização, só os galpões que conferem o raio contam nas entregas: desligado, este galpão fica de fora delas."* Na lista, ele aparece como **Fora das entregas**.
{% endhint %}

### E a loja?

**A loja não entrega.** O estoque dela conta para a **retirada no balcão**, nunca para um pedido com entrega pela equipe — sob qualquer uma das duas regras.

## Situações reais

* **Dois galpões em lados opostos da cidade.** Os dois conferem o raio. Um cliente que só o galpão do Norte alcança pede 120 cadeiras; o Norte tem 100. A linha mostra *"Só 100 nos galpões que alcançam a entrega"*, mesmo com mais cadeiras no Sul. Você reduz a quantidade ou, se o Sul de fato atende aquele endereço, aumenta o raio dele.
* **Um galpão só, que atende a região inteira.** Desligue a conferência. O pedido conta com todo o estoque e nada é localizado.
* **O cliente vem buscar.** Escolha **Cliente retira** e a loja. A cobertura não entra na conta.

## Próximo passo

* [Galpões da rota](../logistica/galpoes-da-rota.md) — onde se decide de qual galpão o material sai.
* [Estoque por galpão e previsão pelos roteiros](../estoque/estoque-por-galpao.md) — onde ver o que a empresa já prometeu e ainda não tem galpão.
* [Movimentos e janelas](movimentos-e-janelas.md) — o resto da seção de movimentos do orçamento.
