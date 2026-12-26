---
lista: "[[Experimento 01 - Introdução à Engenharia de Software]]"
resolvida: false
---
## Questão 01 - Áreas de conhecimento do SWEBOK em oito casos

### Enunciado

A partir da análise dos casos descritos abaixo, identifique qual(is) Área(s) de Conhecimento (KA) do SWEBOK melhor explica(m) o problema ou a decisão descrita; justifique a escolha, descrevendo qual conceito, prática ou responsabilidade daquela KA está relacionado ao caso; indique se existe uma segunda KA relevante, mesmo que secundária; e proponha ações práticas para corrigir ou mitigar o problema identificado.

**Caso 1: Entrega conforme o pedido, mas não conforme a necessidade**

O time terminou o sistema exatamente como o cliente havia pedido. Mas, ao receber o produto, o cliente disse que aquilo não era o que ele realmente precisava.

**Caso 2: Travamento do banco com 5 mil usuários simultâneos**

O sistema funcionava bem com 100 usuários. Ao atingir 5 mil usuários simultâneos, o banco de dados travou, porque toda a lógica estava concentrada em um único módulo.

**Caso 3: Funções duplicadas com nomes diferentes**

Dois desenvolvedores escreveram funções praticamente idênticas com nomes diferentes. Ninguém percebeu, até o código ficar difícil de manter.

**Caso 4: Módulo sem documentação e sem o desenvolvedor original**

Depois de 5 anos, a empresa quis adicionar uma nova funcionalidade. O único desenvolvedor que entendia aquele módulo havia saído da empresa e não havia documentação do sistema.

**Caso 5: Alterações sobrescritas e versão de produção desconhecida**

Dois desenvolvedores sobrescreveram as alterações um do outro porque não usavam controle de versão corretamente. Ninguém sabia qual era a versão "oficial" em produção.

**Caso 6: Projeto atrasado por subestimativa de esforço**

O projeto está atrasado 4 meses porque o gerente subestimou o esforço necessário e não acompanhou o progresso real da equipe.

**Caso 7: Sem bugs, mas lento e com interface confusa**

O software funciona sem bugs conhecidos, mas os usuários reclamam constantemente da lentidão e da interface confusa.

**Caso 8: Falha de segurança ignorada para não atrasar o lançamento**

Um engenheiro percebeu uma falha de segurança grave, mas o gerente pediu para ele não mexer naquilo para não atrasar o lançamento.

> [!success]- Resposta
>
> **Caso 1**
>
> - **KA principal:** Software Requirements. O time cumpriu o que estava escrito, mas o que estava escrito não era a necessidade do cliente: faltou validar os requisitos.
> - **KA secundária:** Software Quality, porque atender à especificação não basta para o produto servir ao uso.
> - **Ações:** mostrar protótipos ao cliente antes de fechar os requisitos, revisar o documento com ele e entregar em incrementos.
>
> **Caso 2**
>
> - **KA principal:** Software Architecture. Com toda a lógica em um módulo, não dá para distribuir a carga, e isso é decisão de arquitetura.
> - **KA secundária:** Software Testing, porque nenhum teste de carga chegou perto de 5 mil usuários.
> - **Ações:** medir onde está o gargalo, separar e replicar os componentes mais exigidos, escrever um requisito de carga com número e testar com 5 mil usuários simultâneos.
>
> **Caso 3**
>
> - **KA principal:** Software Construction. Código duplicado é falha de reúso e de padronização na codificação.
> - **KA secundária:** Software Quality, porque uma revisão de código teria mostrado a duplicação.
> - **Ações:** cobrir as duas funções com testes, unificá-las, adotar revisão por pares e usar uma ferramenta que detecte duplicação.
>
> **Caso 4**
>
> - **KA principal:** Software Maintenance. Acrescentar uma função depois de 5 anos é manutenção, e ela depende de entender o sistema existente.
> - **KA secundária:** Software Engineering Management, porque a empresa deixou o conhecimento do módulo com uma pessoa só.
> - **Ações:** escrever testes que registrem o comportamento atual antes de mexer, documentar estrutura e dependências do módulo, refatorar aos poucos e ter mais de uma pessoa por módulo.
>
> **Caso 5**
>
> - **KA principal:** Software Configuration Management. Cabe a ela impedir que uma alteração apague a outra e identificar a versão em produção.
> - **KA secundária:** Software Engineering Operations, pela implantação sem registro da versão.
> - **Ações:** usar Git com branches e revisão antes do merge, marcar cada release com uma tag e gerar a versão de produção por build automatizado a partir dela.
>
> **Caso 6**
>
> - **KA principal:** Software Engineering Management. O gerente estimou mal o esforço e não acompanhou o progresso.
> - **KA secundária:** Software Engineering Economics, pela decisão entre prazo, escopo e custo.
> - **Ações:** reestimar o que falta com a equipe, acompanhar o progresso a cada iteração e negociar com o cliente corte de escopo ou nova data.
>
> **Caso 7**
>
> - **KA principal:** Software Quality. Qualidade inclui desempenho e usabilidade, além da ausência de bugs.
> - **KA secundária:** Software Requirements, porque tempo de resposta e facilidade de uso não foram definidos de forma mensurável.
> - **Ações:** definir metas de tempo de resposta e de uso, medir onde está a lentidão, fazer testes de desempenho e testar a interface com usuários.
>
> **Caso 8**
>
> - **KA principal:** Software Engineering Professional Practice. Lançar com uma falha conhecida expõe os usuários e fere a responsabilidade ética do engenheiro.
> - **KA secundária:** Software Security, pela vulnerabilidade em si.
> - **Ações:** avaliar a gravidade, comunicar o risco por escrito a quem decide e corrigir antes do lançamento ou, se não der, lançar sem a parte afetada.
