---
lista: "[[Experimento 04 - Verificação, validação e gerência de requisitos]]"
resolvida: false
---
## Questão 02 - Revisão da reserva de salas com checklist

### Enunciado

Utilize o checklist de verificação indicado para proceder com a revisão dos requisitos listados abaixo. Nesta revisão, aponte os defeitos encontrados, identificando o(s) requisito(s) envolvido(s), o tipo de defeito e faça a correção. Nem todos os requisitos contêm defeitos. Para auxiliar a leitura por outros profissionais do time, organize os dados em um quadro, como segue:

| Requisito | Tipo de defeito | Por quê | Correção |
| --- | --- | --- | --- |

**Checklist de Verificação de Requisitos**

**Ambiguidade**
O requisito usa termo cujo significado pode ter diferentes interpretações dependendo de quem possa ler. Por exemplo: o requisito permite mais de uma interpretação sobre quem, quando, quanto ou em que condição?

**Omissão**
O requisito apresenta falta de informações, dificultando o seu entendimento. Por exemplo: o requisito descreve apenas o caminho de sucesso, sem tratar exceções ou falhas? Há um limite, prazo ou janela de tempo que deveria estar definido, mas não está? Existem entradas ou situações mencionadas sem definição do que fazer com elas?

**Contradição/Inconsistência**
Há requisitos que se contradizem ou são apresentados de forma inconsistente. Por exemplo: o requisito define uma regra (valor, prazo, condição) que outro requisito define de forma diferente?

**Inverificabilidade**
Há requisito que não é possível planejar um teste para verificar o atendimento. Por exemplo: existe uma métrica, unidade e valor de referência explícitos?

**Requisitos para Revisão**

Sistema de Reserva de Salas de Estudo — Biblioteca do IFAM.

- **R1.** O sistema deve permitir que o aluno reserve uma sala de estudo em grupo por até 2 horas por dia.
- **R2.** O aluno pode cancelar uma reserva com antecedência mínima de 30 minutos do horário reservado.
- **R3.** O sistema deve enviar uma confirmação por e-mail ao aluno imediatamente após a reserva ser efetuada.
- **R4.** O sistema deve processar a solicitação de reserva de forma rápida, mesmo em horários de pico.
- **R5.** Apenas alunos regularmente matriculados podem reservar salas de estudo.
- **R6.** O aluno pode cancelar uma reserva com antecedência mínima de 15 minutos do horário reservado.
- **R7.** O sistema deve permitir que o aluno reserve uma sala de estudo em grupo por até 3 horas consecutivas.
- **R8.** O sistema deve permitir que o aluno faça login utilizando número de matrícula e senha.
- **R9.** O sistema deve bloquear novas reservas para alunos que estejam com pendências junto à biblioteca.
- **R10.** O sistema deve exibir, em tempo real, as salas de estudo disponíveis para reserva.
- **R11.** A interface do sistema deve ser amigável e agradável para o aluno.
- **R12.** O sistema deve garantir a satisfação dos usuários com o processo de reserva.
- **R13.** O sistema deve permitir que o aluno visualize o histórico de suas reservas anteriores.

> [!success]- Resposta
>
> | Requisito | Tipo de defeito | Por quê | Correção |
> | --- | --- | --- | --- |
> | R1 e R7 | Contradição | Um limita a reserva a 2 horas por dia; o outro permite 3 horas consecutivas. | Manter só R1: "O sistema deve permitir que o aluno reserve uma sala de estudo em grupo por até 2 horas por dia, consecutivas ou não." Eliminar R7. |
> | R2 e R6 | Contradição | A antecedência mínima é de 30 minutos em um e de 15 no outro. | Manter só R2, com 30 minutos. Eliminar R6. |
> | R3 | Inverificabilidade e omissão | "Imediatamente" não tem medida, e não se diz o que fazer se o envio falhar. | "O sistema deve enviar a confirmação por e-mail em até 2 minutos após a reserva. Se o envio falhar, deve tentar de novo até 3 vezes e manter a confirmação visível na tela de reservas." |
> | R4 | Inverificabilidade e ambiguidade | "Forma rápida" não tem medida, e "horários de pico" não está definido. | "O sistema deve processar 95% das solicitações de reserva em até 2 segundos, com até 300 alunos simultâneos." |
> | R9 | Ambiguidade | "Pendências" pode ser atraso, multa ou dano a material. | "O sistema deve bloquear novas reservas de alunos com empréstimo em atraso ou multa em aberto e informar o motivo do bloqueio." |
> | R10 | Ambiguidade e inverificabilidade | "Em tempo real" não diz em quanto tempo a lista se atualiza. | "O sistema deve exibir as salas disponíveis e refletir cada reserva ou cancelamento em até 5 segundos." |
> | R11 | Inverificabilidade | "Amigável e agradável" é opinião. | "Um aluno sem treinamento deve conseguir reservar uma sala em até 3 minutos, com no máximo 1 erro." |
> | R12 | Inverificabilidade | Satisfação não é comportamento do sistema e não tem medida. | Eliminar o requisito e registrar a meta do projeto: "pelo menos 80% dos alunos dão nota 4 ou 5, de 1 a 5, ao processo de reserva". |
>
> R5, R8 e R13 não têm defeito. Os valores propostos dependem da aprovação da biblioteca.
