---
lista: "[[Experimento 13 - Testes de Software - Parte II]]"
resolvida: false
---
## Questão 05 - Qual testador revela a falha do cinema

### Enunciado

A especificação do cinema diz: "Crianças de 0 a 11 anos pagam meia-entrada. Pessoas de 12 a 59 anos pagam inteira. Pessoas com 60 anos ou mais pagam meia-entrada. Idade negativa deve gerar erro." O programador escreveu:

```python
def preco_ingresso(idade, preco):
    if idade < 0:
        print("Idade inválida")
    elif idade < 12 or idade > 60:
        print("Meia-entrada: R$", preco * 0.5)
    else:
        print("Inteira: R$", preco)
```

Quatro testadores escreveram casos de teste com as seguintes idades:

| Testador | Idades testadas | Nº de testes |
| --- | --- | --- |
| Ana | 5, 10, 30, 40, 70, 80 | 6 |
| Bruno | -1, 0, 11, 12, 59, 60 | 6 |
| Carla | 20, 25, 30, 35, 45, 50, 55 | 7 |
| Davi | 1, 30, 65 | 3 |

Qual testador revela a falha presente no código?

**a)** Ana, porque testou idades em várias faixas.

**b)** Bruno, porque testou as fronteiras entre as classes de equivalência.

**c)** Carla, porque executou o maior número de testes.

**d)** Davi, porque cobriu todas as faixas com o menor número de testes.

> [!success]- Resposta
>
> **Alternativa b)** Bruno, porque testou as fronteiras entre as classes de equivalência.
