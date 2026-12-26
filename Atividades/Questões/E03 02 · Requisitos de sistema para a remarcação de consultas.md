---
lista: "[[Experimento 03 - Elicitação, análise e especificação de requisitos]]"
resolvida: false
---
## Questão 02 - Requisitos de sistema para a remarcação de consultas

### Enunciado

A partir do requisito do stakeholder apresentado a seguir, faça um trabalho de análise do que está sendo solicitado e especifique requisitos do sistema.

**Requisitos da secretária de uma clínica**

Eu preciso conseguir remarcar uma consulta rapidamente, mesmo com a agenda cheia, sem correr o risco de colocar dois pacientes no mesmo horário por engano.

> [!success]- Resposta
>
> **Análise**
>
> | Trecho | O que exige |
> | --- | --- |
> | "remarcar uma consulta" | Trocar o horário sem cancelar e agendar de novo |
> | "rapidamente" | Meta de tempo mensurável |
> | "mesmo com a agenda cheia" | Busca de horários livres e lista de espera |
> | "sem correr o risco de colocar dois pacientes no mesmo horário" | Bloqueio do conflito; um aviso poderia ser ignorado |
>
> **Requisitos funcionais**
>
> - **RF-01.** O sistema deve localizar uma consulta agendada por nome, CPF ou telefone do paciente.
> - **RF-02.** O sistema deve listar os horários livres do profissional nos próximos 30 dias, do mais próximo ao mais distante, com filtro por período do dia.
> - **RF-03.** Ao confirmar a remarcação, o sistema deve ocupar o novo horário e liberar o anterior em uma única operação. Se uma parte falhar, o agendamento original permanece.
> - **RF-04.** O sistema deve recusar um agendamento que se sobreponha a outro do mesmo profissional e exibir os horários livres atualizados.
> - **RF-05.** Se não houver horário livre, o sistema deve permitir incluir o paciente na lista de espera do profissional e avisar a secretária quando um horário for liberado.
>
> **Requisitos não funcionais**
>
> - **RNF-01.** A lista de horários livres deve aparecer em até 2 segundos em 95% das consultas.
> - **RNF-02.** Uma secretária treinada deve concluir a remarcação em até 60 segundos.
> - **RNF-03.** Se vários usuários confirmarem o mesmo horário ao mesmo tempo, o sistema deve aceitar um só e recusar os demais.
>
> Os prazos e limites são propostas a confirmar com a secretária.
