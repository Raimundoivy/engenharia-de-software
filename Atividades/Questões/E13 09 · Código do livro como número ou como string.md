---
lista: "[[Experimento 13 - Testes de Software - Parte II]]"
resolvida: false
---
## Questão 09 - Código do livro como número ou como string

### Enunciado

Os módulos Circulação e Acervo foram testados separadamente e passaram em todos os testes. Quando foram colocados para funcionar juntos, porém, o empréstimo de um livro não atualizava sua disponibilidade: a Circulação enviava o código do livro como número (1520), enquanto o Acervo esperava o código como string com prefixo ("LIV-1520"). Sobre essa situação, é correto afirmar:

**a)** O defeito deveria ter sido encontrado no teste de unidade, pois cada módulo tinha um defeito interno.

**b)** O defeito só poderia ser encontrado no teste de aceitação, quando os usuários usassem o sistema.

**c)** É um defeito de interface entre módulos, típico do que o teste de integração busca revelar, pois cada módulo funciona isoladamente, mas a comunicação entre eles falha.

**d)** Não se trata de um defeito, pois os dois módulos passaram nos testes de unidade.

> [!success]- Resposta
>
> **Alternativa c)** É um defeito de interface entre módulos, típico do que o teste de integração busca revelar, pois cada módulo funciona isoladamente, mas a comunicação entre eles falha.
