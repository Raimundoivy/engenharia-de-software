---
lista: "[[Experimento 14 - Testes de Software - Parte III]]"
resolvida: false
---
## Questão 12 - Fila de reservas da versão 2.0

### Enunciado

A equipe do BiblioCampus lançou a versão 2.0, com uma novidade que é a fila de reservas. Quando um livro está emprestado, o aluno pode entrar na fila; quando o livro é devolvido, o primeiro da fila recebe um e-mail avisando que pode retirá-lo. A regra diz: cada aluno pode ter no máximo 3 reservas ativas ao mesmo tempo.

A versão passou nos testes da equipe no ambiente de homologação. Nele, para não enviar e-mails reais, o servidor de e-mail institucional foi substituído por um stub que sempre respondia "e-mail enviado". O documento de requisitos previa até 3.000 usuários simultâneos.

Na primeira semana do semestre, foram registrados cinco problemas:

1. Dois alunos entraram na fila do mesmo livro quase no mesmo instante. Os dois receberam a mensagem "Reserva realizada", mas, no dia seguinte, apenas um deles aparecia na fila. A reserva do outro havia desaparecido, sem nenhum aviso.
2. Um aluno conseguiu fazer uma quarta reserva.
3. Os empréstimos de professores, que antes eram de 30 dias, passaram a ser de 14 dias, como os dos alunos. Ninguém mexeu nessa regra diretamente; a mudança veio de uma função de prazos alterada para a fila de reservas.
4. Na manhã de segunda-feira, com cerca de 3.500 acessos simultâneos, as consultas passaram a levar 12 segundos.
5. Alguns avisos de "livro disponível" foram enviados para o e-mail de outro aluno, revelando nome e título do livro reservado.

Responda:

**a)** Para cada um dos cinco problemas, indique o tipo de teste mais adequado para revelá-lo e o nível em que ele poderia ter sido detectado mais cedo. Justifique cada resposta em uma ou duas frases.

**b)** Para o problema 2, escreva o menor conjunto de casos de teste (situação inicial, ação e resultado esperado) que aplique classes de equivalência e análise de valor-limite à regra das reservas.

**c)** Os problemas 4 e 5 passaram por todos os testes da equipe. Explique por que cada um deles não foi revelado, mesmo com os testes sendo executados corretamente.

**d)** A equipe tem 5 dias úteis para lançar a versão 2.1 com as correções. Para ganhar tempo, foi sugerido: Instalem as correções direto na produção no sábado, quando a biblioteca está fechada, e testem lá mesmo. Posicione-se sobre essa proposta, apresentando argumentos fundamentados.

> [!success]- Resposta
>
> **a)**
>
> | Problema | Tipo de teste | Nível | Justificativa |
> | --- | --- | --- | --- |
> | 1 | Concorrência | Integração | Cada reserva sozinha funciona. O erro aparece quando duas são gravadas no banco quase ao mesmo tempo. |
> | 2 | Funcional, com valor-limite | Unidade | O limite de 3 reservas é uma regra de um único módulo. |
> | 3 | Regressão | Unidade | Repetir os testes da função de prazos depois da alteração mostraria a mudança de 30 para 14 dias. |
> | 4 | Estresse | Sistema | Os 3.500 acessos passam dos 3.000 previstos, e o tempo de resposta depende do sistema inteiro. |
> | 5 | Segurança | Integração | Dados de um aluno chegaram a outro. O erro está no destinatário que o sistema passa ao servidor de e-mail. |
>
> **b)** Classes, pelo número de reservas ativas antes da ação: de 0 a 2 (válida, aceita mais uma) e 3 (inválida, recusa).
>
> | Caso | Situação inicial | Ação | Resultado esperado |
> | --- | --- | --- | --- |
> | CT1 | Aluno com 0 reservas ativas | Reservar um livro emprestado | Reserva aceita; fica com 1 |
> | CT2 | Aluno com 2 reservas ativas | Reservar outro livro emprestado | Reserva aceita; fica com 3 |
> | CT3 | Aluno com 3 reservas ativas | Reservar outro livro emprestado | Reserva recusada; continua com 3 |
>
> **c)**
>
> - **Problema 4:** os testes seguiram o requisito, que previa até 3.000 usuários. O pico real foi de 3.500, e ninguém testou acima do previsto.
> - **Problema 5:** o stub respondia "e-mail enviado" para qualquer destinatário. Como nenhum teste conferia o endereço, o erro não apareceu.
>
> **d)** Sou contra testar direto na produção:
>
> - Os testes alterariam empréstimos e reservas reais, e um erro poderia corromper esses dados.
> - A produção usa o servidor de e-mail real, então os testes mandariam avisos a alunos e poderiam repetir o vazamento do problema 5.
> - Com a biblioteca fechada, não há 3.500 acessos, então o problema 4 não seria testado.
> - O problema 3 veio de uma alteração sem regressão, e a versão 2.1 correria o mesmo risco.
>
> Nos 5 dias, a equipe corrige os problemas e testa em homologação: os casos do item b, reservas simultâneas, destinatário do e-mail, regressão e carga acima de 3.500 usuários. O sábado serve para a implantação, com backup, um plano para voltar à versão anterior e um teste de instalação.
