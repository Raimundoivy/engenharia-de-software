---
lista: "[[Experimento 03 - Elicitação, análise e especificação de requisitos]]"
resolvida: false
---
## Questão 01 - Critérios de qualidade da IEEE 830 em três contextos

### Enunciado

Analise cada contexto descrito a seguir e responda se há violações nos critérios de qualidade para a especificação de requisitos (IEEE Std 830). Caso identifique violações, reescreva o requisito de forma que ele passe a atender os critérios de qualidade.

**Contexto 1: E-commerce, notificação de atraso**

O stakeholder (cliente de um e-commerce) disse, em entrevista: "Eu quero saber quando meu pedido está atrasado, para não ficar esperando à toa."

**Como foi especificado**

Requisito: O sistema deve enviar um e-mail de confirmação ao cliente sempre que um pedido for realizado.

**Contexto 2: Vendas online, carga do catálogo**

Requisito extraído de um sistema de vendas online.

**Como foi especificado**

Requisito: O sistema deve carregar rapidamente o catálogo de produtos, mesmo em períodos de alta demanda.

**Contexto 3: Prontuário eletrônico, exclusão de registros**

Dois requisitos extraídos do mesmo documento de especificação de um prontuário eletrônico.

**Como foi especificado**

Requisitos:

- R1: Apenas usuários com perfil Administrador podem excluir registros de pacientes.
- R7: Qualquer usuário autenticado pode excluir os registros de pacientes que ele mesmo cadastrou.

> [!success]- Resposta
>
> **Contexto 1.** Há violação.
>
> - **Correta:** o cliente pediu aviso de atraso, e o requisito trata da confirmação do pedido.
> - **Completa:** nenhum requisito cobre o atraso.
>
> Reescrita:
>
> > Um pedido está atrasado quando passa do prazo de entrega informado na compra sem ter sido entregue nem cancelado. O sistema deve avisar o cliente por e-mail em até 30 minutos após o início do atraso, com o número do pedido e o novo prazo.
>
> **Contexto 2.** Há violação.
>
> - **Não ambígua:** "rapidamente" e "alta demanda" aceitam várias leituras.
> - **Verificável:** sem tempo nem carga definidos, não há como testar.
>
> Reescrita, com valores a confirmar com o cliente:
>
> > O sistema deve exibir a primeira página do catálogo em até 3 segundos em 95% das requisições, com até 10.000 usuários simultâneos.
>
> **Contexto 3.** Há violação.
>
> - **Consistente:** R1 só deixa o Administrador excluir, e R7 deixa qualquer usuário autenticado excluir os registros que cadastrou.
>
> Reescrita, com a regra a confirmar com o cliente:
>
> > **R1.** Apenas usuários com perfil Administrador podem excluir registros de pacientes.
> >
> > **R7.** Um usuário autenticado pode solicitar a exclusão de um registro de paciente que ele mesmo cadastrou. A exclusão só ocorre após a aprovação de um Administrador.
