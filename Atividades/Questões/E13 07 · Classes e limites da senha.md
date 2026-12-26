---
lista: "[[Experimento 13 - Testes de Software - Parte II]]"
resolvida: false
---
## Questão 07 - Classes e limites da senha

### Enunciado

A especificação do cadastro de um sistema acadêmico diz: "A senha deve ter entre 8 e 16 caracteres e conter pelo menos um dígito numérico."

**a)** Identifique as classes de equivalência válidas e inválidas para o tamanho da senha e para a presença de dígito.

**b)** Indique os valores-limite que devem ser testados para o tamanho.

**c)** Monte o menor conjunto de casos de teste completos (entrada e resultado esperado) que cubra todas as classes e limites identificados.

> [!success]- Resposta
>
> **a)**
>
> | Condição | Classe | Tipo |
> | --- | --- | --- |
> | Tamanho | C1: de 8 a 16 caracteres | Válida |
> | Tamanho | C2: menos de 8 | Inválida |
> | Tamanho | C3: mais de 16 | Inválida |
> | Dígito | C4: pelo menos um | Válida |
> | Dígito | C5: nenhum | Inválida |
>
> **b)** 7, 8, 16 e 17.
>
> **c)**
>
> | Caso | Entrada | Tamanho | Cobre | Resultado esperado |
> | --- | --- | --- | --- | --- |
> | CT1 | `abcdefg1` | 8 | C1, C4 | Senha aceita |
> | CT2 | `abcdefghijklmno1` | 16 | C1, C4 | Senha aceita |
> | CT3 | `abcdef1` | 7 | C2, C4 | Rejeitada: menos de 8 caracteres |
> | CT4 | `abcdefghijklmnop1` | 17 | C3, C4 | Rejeitada: mais de 16 caracteres |
> | CT5 | `abcdefghij` | 10 | C1, C5 | Rejeitada: sem dígito |
