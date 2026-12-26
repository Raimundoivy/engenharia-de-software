---
lista: "[[Experimento 13 - Testes de Software - Parte II]]"
resolvida: false
---
## Questão 08 - Nível do teste da função de multa

### Enunciado

Uma equipe de TI está desenvolvendo, para o IFAM-CMC, o BiblioCampus, sistema de gestão da biblioteca, organizado em três camadas:

- Camada de interface: as telas web de consulta, retirada e devolução;
- Camada de regras de negócio: os módulos Acervo (cadastro e consulta de livros), Circulação (retiradas, devoluções, renovações e multas) e Usuários (cadastro e login);
- Camada de acesso a dados: o componente que lê e grava as informações no banco de dados.

O BiblioCampus também se comunica com dois sistemas que existem no IFAM: o sistema acadêmico, para saber se o aluno tem matrícula ativa, e o servidor de e-mail institucional, para enviar comprovantes e avisos de devolução.

O desenvolvedor Rafael terminou a função `calcular_multa(dias_atraso)`, do módulo Circulação. Antes de juntá-la ao restante do sistema, ele escreveu casos de teste que executam apenas essa função, com diferentes quantidades de dias de atraso, comparando o valor retornado com o previsto na regra. Esse teste é de qual nível?

**a)** Integração.

**b)** Unidade.

**c)** Sistema.

**d)** Aceitação.

> [!success]- Resposta
>
> **Alternativa b)** Unidade.
