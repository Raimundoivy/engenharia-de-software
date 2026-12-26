---
lista: "[[Experimento 06 - Diagrama de casos de uso]]"
resolvida: false
---
## Questão 03 - Descrição do caso de uso incluído “Verificar pré-requisito”

### Enunciado

Considere um sistema de matrícula acadêmica, no qual o caso de uso base Efetuar matrícula em Disciplina está devidamente documentado. Porém esse caso de uso inclui Verificar pré-requisito, que deve funcionar da seguinte maneira:

   Sempre que um aluno tenta se matricular em uma disciplina, o sistema precisa verificar se ele já cumpriu o pré-requisito daquela disciplina e essa verificação acontece em toda tentativa de matrícula, sem exceção.

   Elabore a descrição do caso de uso Verificar pré-requisito. Sua descrição deve conter:

   **ID Caso de Uso:**

   **Nome do caso de uso:**

   **Objetivo:**

   **Ator:**

   **Pré-condição:**

   **Pós-Condição:**

   **Cenário Principal:**

   **Cenário Alterativo:**

   **Exceção:**

   **Observação (se necessário):**

> [!success]- Resposta
>
> **ID Caso de Uso:** UC-02
>
> **Nome do caso de uso:** Verificar pré-requisito
>
> **Objetivo:** Verificar se o aluno cumpriu os pré-requisitos da disciplina em que tenta se matricular.
>
> **Ator:** Aluno, por meio de Efetuar matrícula em Disciplina.
>
> **Pré-condição:** O aluno e a disciplina estão identificados na tentativa de matrícula.
>
> **Pós-condição:** O resultado da verificação foi devolvido a Efetuar matrícula em Disciplina.
>
> **Cenário Principal:**
>
> 1. O sistema busca os pré-requisitos da disciplina.
> 2. O sistema busca no histórico as disciplinas em que o aluno foi aprovado.
> 3. O sistema constata que todos os pré-requisitos foram cumpridos.
> 4. O sistema informa que a matrícula pode prosseguir.
>
> **Cenário Alternativo:**
>
> - **1a. A disciplina não tem pré-requisito:** o fluxo segue para o passo 4.
> - **3a. Falta algum pré-requisito:** o sistema informa quais disciplinas faltam e que a matrícula não pode prosseguir.
>
> **Exceção:**
>
> - **1b ou 2a. Os pré-requisitos ou o histórico não podem ser consultados:** o sistema informa que a verificação falhou, e a matrícula não prossegue.
>
> **Observação:** Efetuar matrícula em Disciplina inclui (`<<include>>`) este caso de uso em toda tentativa.
