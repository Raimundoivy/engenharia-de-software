---
lista: "[[Experimento 04 - Verificação, validação e gerência de requisitos]]"
resolvida: false
---
## Questão 03 - Análise de impacto da mudança no frete grátis

### Enunciado

Considere a matriz de rastreabilidade a seguir sobre um sistema de e-commerce.

**Matriz de rastreabilidade**

| ID Requisito | Descrição | Rastreado de (StRS) | Módulo de código | Caso de teste |
| --- | --- | --- | --- | --- |
| RF-01 | O sistema deve calcular o valor do frete com base no peso e destino do pedido. | REQ-STK-01 | CalculoFrete | TC-01 |
| RF-02 | O sistema deve oferecer frete grátis quando o valor do carrinho for igual ou superior a R$ 150. | REQ-STK-02 | RegraFreteGratis | TC-02 |

**Solicitação de mudança**

O cliente solicitou a seguinte mudança, depois que esses requisitos estavam aprovados:

"Queremos aumentar o valor mínimo para frete grátis de R$ 150 para R$ 200. E também queremos adicionar uma barra no carrinho mostrando: 'Faltam R$ X para você ganhar frete grátis!', atualizada automaticamente conforme o cliente adiciona itens."

Como Engenheiro de Requisitos, faça a análise de impacto dessa mudança:

- a) Qual requisito existente é diretamente alterado pela mudança de valor (R$ 150 para R$ 200)?
- b) A nova funcionalidade da barra de progresso é um requisito novo ou uma alteração de requisito existente? Justifique.
- c) Esse requisito novo (ou alterado) depende de alguma informação que existe em outro requisito? Qual, e por que essa dependência é inevitável (aponte exatamente de onde vem o número que a barra precisa exibir)?
- d) O que precisa ser esclarecido com o stakeholder antes de aprovar essa mudança?

> [!success]- Resposta
>
> **a)** RF-02, o único que contém o valor de R\$ 150.
>
> **b)** É um requisito novo. RF-02 define quando o frete é grátis; nenhum requisito aprovado fala em mostrar ao cliente quanto falta. A barra exige outro comportamento, outro módulo e outro caso de teste.
>
> **c)** Sim, depende de RF-02. A barra exibe
>
> $$X = \text{valor mínimo de RF-02} - \text{valor do carrinho}$$
>
> O valor mínimo só está definido em RF-02, então não há como calcular X sem ele. Se RF-02 mudar, a barra muda junto.
>
> **d)**
>
> - O valor do carrinho é contado antes ou depois de descontos e cupons?
> - A partir de quando valem os R\$ 200, e o que acontece com os carrinhos já montados?
> - Há produtos ou regiões sem direito a frete grátis?
> - O que a barra mostra com o carrinho vazio e depois que o mínimo é atingido?
> - Em quanto tempo a barra deve se atualizar, e ela também reage à remoção de itens?
> - Em quais telas a barra aparece?
