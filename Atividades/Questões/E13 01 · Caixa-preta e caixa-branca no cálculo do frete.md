---
lista: "[[Experimento 13 - Testes de Software - Parte II]]"
resolvida: false
---
## Questão 01 - Caixa-preta e caixa-branca no cálculo do frete

### Enunciado

Dois testadores trabalham na função que calcula o frete de uma loja virtual, cuja regra é: "Frete grátis para compras acima de R$ 200,00; R$ 15,00 nos demais casos."

O testador A não tem acesso ao código-fonte. A partir da regra, ele elabora casos de teste com valores de compra e o frete esperado para cada um, executa a função com esses valores e compara os resultados.

O testador B lê o código-fonte, identifica os `if` da função e elabora casos de teste para que cada um seja executado tanto no caso verdadeiro quanto no falso. Em seguida, executa a função e compara os resultados com o esperado.

As abordagens de A e B são, respectivamente:

**a)** Caixa-preta e caixa-branca.

**b)** Caixa-branca e caixa-preta.

**c)** Caixa-preta nas duas situações, pois ambos executam a função.

**d)** V&V estática e caixa-branca.

> [!success]- Resposta
>
> **Alternativa a)** Caixa-preta e caixa-branca.
