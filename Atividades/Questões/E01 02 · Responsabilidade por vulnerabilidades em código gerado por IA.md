---
lista: "[[Experimento 01 - Introdução à Engenharia de Software]]"
resolvida: false
---
## Questão 02 - Responsabilidade por vulnerabilidades em código gerado por IA

### Enunciado

A adoção de ferramentas de IA tem acelerado a construção de software e a geração automática de testes, mas tem gerado discussões sobre quem é responsável quando o código gerado por IA introduz uma vulnerabilidade de segurança. Isso desloca esforço da escrita de código para outras atividades. Neste contexto, reflita sobre o seguinte: Se um código gerado por IA causar um incidente de segurança em produção, qual(is) KA(s) do SWEBOK deveriam ter evitado isso?

> [!success]- Resposta
>
> **Principal:** Software Security. O código gerado por IA deveria passar pelos mesmos controles de segurança que qualquer outro: requisitos de segurança, análise estática e teste de segurança.
>
> **Também deveriam ter evitado:**
>
> - **Software Construction:** revisão humana do código gerado antes de integrá-lo.
> - **Software Testing:** testes que exercitem entradas maliciosas. Se a IA também gerou os testes, eles precisam de revisão.
> - **Software Quality:** critério de liberação que barre código sem revisão.
> - **Software Engineering Professional Practice:** a responsabilidade é de quem aceitou o código e da organização, não da ferramenta.
