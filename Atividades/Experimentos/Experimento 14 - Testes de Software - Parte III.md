# Experimento 14 - Testes de Software - Parte III

Considere ainda o contexto do BiblioCampus, do IFAM-CMC, que trabalhamos na lista de exercícios anterior.

> [!info] Contexto do BiblioCampus
> O sistema BiblioCampus possui:
>
> - **Camada de interface:** as telas web de consulta, retirada e devolução;
> - **Camada de regras de negócio:** os módulos Acervo (cadastro e consulta de livros), Circulação (retiradas, devoluções, renovações e multas) e Usuários (cadastro e login);
> - **Camada de acesso a dados:** o componente que lê e grava as informações no banco de dados.
>
> O BiblioCampus também se comunica com dois sistemas que existem no IFAM: o sistema acadêmico, para saber se o aluno tem matrícula ativa, e o servidor de e-mail institucional, para enviar comprovantes e avisos de devolução.
>
> O sistema está quase pronto para entrar em uso. O IFAM-CMC tem cerca de 4 mil usuários (entre alunos, docentes e administrativos), e o pico de uso acontece nas primeiras e últimas semanas de cada semestre.

^bibliocampus

![[E14 01 · Testes funcional e não funcional da renovação e da consulta]]

![[E14 02 · Quatro mil usuários simultâneos]]

![[E14 03 · Aumento gradual de usuários até a falha]]

![[E14 04 · Relatório anual que trava com 2 milhões de empréstimos]]

![[E14 05 · Queda de energia durante a devolução]]

![[E14 06 · Matrícula trocada no endereço da página]]

![[E14 07 · Bibliotecários cronometrados na devolução]]

![[E14 08 · Tela de reserva no Safari do celular]]

![[E14 09 · Função de datas alterada para corrigir a multa]]

![[E14 10 · Sistema que não inicia nos servidores do núcleo de TI]]

![[E14 11 · Associação entre problemas e tipos de teste]]

![[E14 12 · Fila de reservas da versão 2.0]]
