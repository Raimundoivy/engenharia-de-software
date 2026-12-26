---
lista: "[[Experimento 02 - Requisitos funcionais e não funcionais]]"
resolvida: false
---
## Questão 01 - Classificação de requisitos funcionais e não funcionais

### Enunciado

Classifique o requisito abaixo como Requisito Funcional (RF) ou Requisito Não Funcional (RNF), com justificativa.

**Caso 1: Lembrete de consulta por SMS**

O sistema deve enviar um lembrete por SMS 24h antes da consulta.

**Caso 2: Disponibilidade do sistema**

O sistema deve estar disponível 99,5% do tempo.

**Caso 3: Cancelamento de consulta com antecedência**

O paciente deve poder cancelar uma consulta com até 2h de antecedência.

**Caso 4: Criptografia de dados em repouso**

Os dados devem ser criptografados em repouso utilizando o algoritmo AES-256.

**Caso 5: Usuários simultâneos**

O sistema deve suportar até 10 mil usuários simultâneos.

**Caso 6: Agendamento por especialidade médica**

O sistema deve permitir agendar consultas com diferentes especialidades médicas.

> [!success]- Resposta
>
> | Caso | Classificação | Justificativa |
> | --- | --- | --- |
> | 1. Lembrete por SMS | RF | Enviar o lembrete é um serviço do sistema, disparado 24h antes da consulta. |
> | 2. Disponibilidade | RNF | Os 99,5% são uma restrição de disponibilidade sobre o sistema inteiro. |
> | 3. Cancelamento | RF | Cancelar é uma função oferecida ao paciente. As 2h são a regra que a limita. |
> | 4. Criptografia AES-256 | RNF | É uma restrição de segurança sobre como os dados são guardados. |
> | 5. Usuários simultâneos | RNF | É uma restrição de capacidade: diz quanta carga o sistema suporta, sem descrever função. |
> | 6. Agendamento por especialidade | RF | Agendar consultas é um serviço do sistema. |
