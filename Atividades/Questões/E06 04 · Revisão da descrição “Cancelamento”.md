---
lista: "[[Experimento 06 - Diagrama de casos de uso]]"
resolvida: false
---
## Questão 04 - Revisão da descrição “Cancelamento”

### Enunciado

A seguir é apresentada uma descrição de caso de uso de um serviço de streaming de vídeo, da maneira como foi entregue por um colega de equipe. Faça uma revisão da descrição, apontando problemas encontrados, sejam de campos errados, erros de nomenclatura, contradição etc. Para os problemas identificados, proponha uma solução.

   **ID Caso de Uso:** UC-07

   **Nome do Caso de Uso:** Cancelamento

   **Objetivo:** O cliente cancela assinatura do serviço de streaming.

   **Ator:** Cliente

   **Pré-condição:** o cliente possui uma assinatura ativa.

   **Pós-condição:** --

   **Fluxo Principal:**

   1. O cliente acessa a opção de cancelamento no aplicativo.
   2. O sistema solicita confirmação do cancelamento.
   3. O cliente confirma.
   4. O sistema processa o cancelamento rapidamente.
   5. O sistema mantém o acesso do cliente até o fim do período pago.

   **Fluxo Alternativo:**

   > 1a O cliente está com o pagamento em atraso: o sistema cancela a assinatura imediatamente, sem manter acesso até o fim do período.

   **Exceção:**

   > 3a O cliente decide não confirmar o cancelamento e seleciona Manter Assinatura: o sistema cancela a operação e mantém a assinatura ativa.

   **Observação:**

   > O cancelamento é sempre processado de forma imediata, sem manutenção do acesso.

> [!success]- Resposta
>
> **Problemas e soluções**
>
> | Campo | Problema | Solução |
> | --- | --- | --- |
> | Nome | "Cancelamento" não tem verbo. | Cancelar Assinatura. |
> | Pré-condição | "Assinatura ativa" pode excluir o cliente em atraso, tratado no fluxo alternativo. | Assinatura não encerrada, em dia ou em atraso. |
> | Pós-condição | Está vazia. | Dizer que a renovação foi desativada e que o fim do acesso foi definido. |
> | Passo 4 | "Rapidamente" não é verificável. | Retirar o termo; se houver meta de tempo, ela vira requisito não funcional. |
> | Passo 5 e Observação | O passo mantém o acesso até o fim do período pago; a observação diz que ele nunca é mantido. | Manter o acesso para quem está em dia e encerrá-lo na hora para quem está em atraso, se o responsável pelo negócio confirmar. |
> | Fluxo 1a | O cliente em atraso é cancelado sem confirmar. | Verificar o pagamento antes e pedir confirmação nos dois casos. |
> | Exceção 3a | Desistir é uma escolha normal do cliente, não uma falha. "Cancela a operação" também confunde. | Passar para o fluxo alternativo e escrever "mantém a assinatura sem alteração". |
> | Exceção | Nenhuma falha real é tratada. | Incluir a falha ao registrar o cancelamento. |
>
> **Descrição revisada**
>
> **ID Caso de Uso:** UC-07
>
> **Nome do Caso de Uso:** Cancelar Assinatura
>
> **Objetivo:** Encerrar a renovação da assinatura do serviço de streaming.
>
> **Ator:** Cliente
>
> **Pré-condição:** O cliente possui uma assinatura não encerrada, em dia ou em atraso.
>
> **Pós-condição:** A renovação está desativada e a data de fim do acesso está registrada.
>
> **Fluxo Principal:**
>
> 1. O cliente solicita o cancelamento.
> 2. O sistema verifica que o pagamento está em dia.
> 3. O sistema informa que o acesso continua até o fim do período pago e pede confirmação.
> 4. O cliente confirma.
> 5. O sistema desativa a renovação e registra a data de fim do acesso.
> 6. O sistema informa que o cancelamento foi concluído.
>
> **Fluxo Alternativo:**
>
> - **2a. Pagamento em atraso:** o sistema informa que o acesso terminará na hora e pede confirmação. O fluxo segue para o passo 4.
> - **4a. O cliente não confirma:** o sistema mantém a assinatura sem alteração.
>
> **Exceção:**
>
> - **5a. Falha ao registrar o cancelamento:** o sistema informa a falha e mantém a assinatura sem alteração.
