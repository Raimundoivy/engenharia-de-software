---
lista: "[[Experimento 06 - Diagrama de casos de uso]]"
resolvida: false
---
## Questão 01 - Revisão dos diagramas fornecidos

### Enunciado

Observe os diagramas de casos de uso a seguir. Para cada um, verifique se há erro na modelagem. Caso haja, notifique o erro encontrado.

   a)

   ![Diagrama de casos de uso — item a](<../Figuras/Experimento 06 - Questão 01 item a.png>)

   b)

   ![Diagrama de casos de uso — item b](<../Figuras/Experimento 06 - Questão 01 item b.png>)

   c)

   ![Diagrama de casos de uso — item c](<../Figuras/Experimento 06 - Questão 01 item c.png>)

   d)

   ![Diagrama de casos de uso — item d](<../Figuras/Experimento 06 - Questão 01 item d.png>)

> [!success]- Resposta
>
> | Item | Erro | Correção |
> | --- | --- | --- |
> | a | Nome inadequado: `Saque` não tem verbo. | Renomear para **Realizar Saque**. |
> | b | Os casos de uso não têm ator. | Ligar o ator **Cliente** a **Realizar Depósito** e a **Realizar Saque**. |
> | c | `Saque` não tem verbo, e linhas simples ligam casos de uso entre si. | Renomear para **Realizar Saque** e trocar as linhas por `<<include>>`, de **Realizar Depósito** e **Realizar Saque** para **Registrar Movimento**. |
> | d | As setas de `<<include>>` estão invertidas. | Apontar as setas de **Realizar Depósito** e **Realizar Saque** para **Registrar Movimento**. |
