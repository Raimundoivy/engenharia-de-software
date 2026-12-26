---
lista: "[[Experimento 09 - Processo de software]]"
resolvida: false
---
## Questão 08 - Investigação de reconhecimento facial em uma fintech

### Enunciado

Analise contexto a seguir.

Contexto: Uma fintech consolidada, com um aplicativo de pagamentos estável e em produção há anos, quer avaliar a viabilidade de incorporar reconhecimento facial como autenticação adicional em transações de alto valor, usando uma biblioteca de terceiros que a equipe nunca utilizou antes. A diretoria tem dúvidas concretas e específicas: o algoritmo terá precisão suficiente com a qualidade de câmera dos celulares mais usados pelos clientes? O tempo de resposta será aceitável numa rede móvel comum, e não apenas em Wi-Fi? A equipe tem duas semanas para responder a essas perguntas, antes de a diretoria decidir se investe recursos reais no projeto, tendo sido deliberado que o sistema de pagamentos não deve ser alterado nesse processo.

Como líder técnico responsável por essa investigação, que estratégia você adotaria para responder objetivamente às perguntas da diretoria dentro do prazo de duas semanas, antes de qualquer decisão de investimento real no projeto? Justifique sua escolha e descreva os cuidados necessários no planejamento dessa estratégia.

> [!success]- Resposta
>
> **Estratégia:** um protótipo descartável, separado do sistema de pagamentos, que só responda às duas perguntas da diretoria.
>
> **Justificativa:** a dúvida é técnica, a biblioteca é desconhecida e o prazo é curto. Um protótipo mede precisão e tempo de resposta sem o custo de desenvolver a funcionalidade e sem tocar no sistema em produção.
>
> **Cuidados no planejamento:**
>
> - Combinar com a diretoria, antes de começar, a precisão mínima e o tempo máximo aceitáveis.
> - Limitar o escopo a capturar a imagem, chamar a biblioteca e registrar resultado e tempo, sem interface acabada.
> - Testar nos celulares mais usados pelos clientes, em rede móvel e com iluminação variada.
> - Medir separadamente a aceitação da pessoa errada e a rejeição da pessoa certa.
> - Usar imagens de pessoas que autorizaram o teste e nenhuma transação real.
> - Reservar a segunda semana para testes e para o relatório à diretoria.
> - Deixar combinado que o código será descartado, mesmo que o resultado seja bom.
