---
lista: "[[Experimento 06 - Diagrama de casos de uso]]"
resolvida: false
---
## Questão 05 - Leitura da descrição “Manter Cliente”

### Enunciado

Leia atentamente a descrição de casos de uso referente à funcionalidade Manter Cliente, encaminhada juntamente com este exercício prático, e observe atentamente aspectos de descrição quanto aos relacionamentos `<<include>>` e `<<extend>>`. A partir de suas observações, discutiremos boas práticas em sala de aula.

> [!success]- Resposta
>
> O diagrama tem quatro `<<extend>>` e nenhum `<<include>>`: Cadastrar e Consultar estendem Pesquisar Cliente, e Alterar e Excluir estendem Consultar Cliente. A direção das setas está certa.
>
> **Problemas nos relacionamentos**
>
> - As condições das extensões não aparecem no diagrama, como `{cliente não encontrado}` em Cadastrar Cliente.
> - Os passos 5 e 6 do cenário principal de Pesquisar Cliente chamam os casos que o estendem, e os fluxos 5a e 6a repetem as chamadas.
> - O texto usa `extends`; o estereótipo é `<<extend>>`.
> - Cadastrar Cliente pode ser iniciado direto pelo Atendente no texto, mas o diagrama não mostra essa associação.
>
> **Problemas na descrição**
>
> - O texto cita Atendente e Gestor; o diagrama, só o Atendente.
> - O mesmo caso aparece como "Consultar Cliente" e "Consultar Registro".
> - Faltam as descrições de Consultar, Alterar e Excluir Cliente.
> - Cadastrar Cliente não tem ID, e a pós-condição de Pesquisar Cliente está vazia.
> - Não há seção de exceções, embora existam campos obrigatórios e dados inválidos a tratar.
> - Os passos descrevem telas e botões em vez do que o ator quer fazer.
>
> **Boas práticas**
>
> - Usar `<<include>>` para o comportamento que sempre ocorre, com a seta do caso base para o incluído.
> - Usar `<<extend>>` para o comportamento que só ocorre sob uma condição, com a seta do caso que estende para o caso base e a condição escrita.
> - Não usar esses relacionamentos para mostrar a navegação entre telas.
> - Manter os mesmos nomes, atores e relacionamentos no diagrama e no texto.
