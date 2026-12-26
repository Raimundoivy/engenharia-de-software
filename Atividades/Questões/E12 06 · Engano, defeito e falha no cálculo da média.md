---
lista: "[[Experimento 12 - Testes de Software - Parte I]]"
resolvida: false
---
## Questão 06 - Engano, defeito e falha no cálculo da média

### Enunciado

Ao implementar o cálculo da média de um aluno, o programador se confundiu e escreveu a linha de código a seguir, escrita em Python:

```python
media = soma / (n + 1)  # o correto seria soma / n
```

Um aluno recebeu quatro notas 6,0. Ao consultar o sistema, o boletim exibiu "Reprovado", quando deveria exibir "Aprovado". Associe cada elemento ao conceito correspondente:

- **(A)** A confusão do programador ao pensar na fórmula da média.
- **(B)** A linha `soma / (n + 1)` presente no código.
- **(C)** O boletim exibindo "Reprovado" para um aluno que deveria estar aprovado.

Conceitos: 1 = engano humano; 2 = defeito; 3 = falha.

**a)** A-2, B-1, C-3

**b)** A-1, B-2, C-3

**c)** A-1, B-3, C-2

**d)** A-3, B-2, C-1

> [!success]- Resposta
>
> **Alternativa b)** A-1, B-2, C-3.
