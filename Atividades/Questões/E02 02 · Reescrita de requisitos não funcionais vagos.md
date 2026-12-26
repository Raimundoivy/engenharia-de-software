---
lista: "[[Experimento 02 - Requisitos funcionais e não funcionais]]"
resolvida: false
---
## Questão 02 - Reescrita de requisitos não funcionais vagos

### Enunciado

Analise o requisito não funcional abaixo e informe se ele está adequadamente definido. Caso contrário, reescreva-o.

**Caso 1: "O sistema deve ser fácil de usar"**

O sistema deve ser fácil de usar.

**Caso 2: "O sistema deve se recuperar rapidamente de falhas"**

O sistema deve se recuperar rapidamente de falhas.

**Caso 3: "O sistema deve ser rápido"**

O sistema deve ser rápido.

> [!success]- Resposta
>
> Nenhum dos três está bem definido: não têm medida, então não há como testá-los. Os valores abaixo são propostas a confirmar com o cliente.
>
> **Caso 1.** "Fácil" não diz para quem nem como medir.
>
> > Após 2 horas de treinamento, os usuários administrativos devem conseguir agendar, cancelar e consultar horários com, em média, no máximo 1 erro a cada 2 horas de uso.
>
> **Caso 2.** "Rapidamente" não tem unidade nem limite.
>
> > Após uma falha, o sistema deve voltar a operar em até 30 segundos, sem perder consultas já confirmadas.
>
> **Caso 3.** "Rápido" não diz qual operação, em quanto tempo nem sob que carga.
>
> > O sistema deve responder a 95% das buscas, agendamentos e cancelamentos em até 2 segundos, com até 10 mil usuários simultâneos.
