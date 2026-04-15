# Work Center Desk — Desafio Frontend

## Decisões de UI/UX (Público: Gestores Tech)

Para o público de gestores de tecnologia, priorizei a **eficiência e a clareza**. O objetivo foi criar uma interface que transmita modernidade e confiabilidade, respeitando o tempo de um profissional que busca soluções diretas para a gestão de seus times.

### Versão Desktop
* **Hierarquia e Escaneabilidade:** Utilizei uma hierarquia visual clara com a fonte **Plus Jakarta Sans** para títulos e **Inter** para o corpo de texto. Essa combinação facilita a "leitura em F", permitindo que o gestor identifique os benefícios principais em poucos segundos.
* **Estética Clean:** O uso estratégico de *white space* e uma paleta de cores sóbria visa reduzir o ruído visual, refletindo o senso de organização que o gestor busca implementar em sua equipe.
* **Redução de Carga Cognitiva:** Estruturei a seção "Simples de começar" com passos numerados e tabelas de preços objetivas para acelerar o processo de tomada de decisão.

### Versão Mobile
* **Design de Interação (Thumb Zone):** Os botões de ação (CTAs) foram expandidos para a largura total da tela (100%). Isso facilita o clique com o polegar, tornando a navegação fluida em dispositivos móveis.
* **Empilhamento Vertical:** Adaptei os componentes laterais do desktop para um empilhamento vertical otimizado para 375px, garantindo que o conteúdo seja consumido de forma linear e sem distrações.
* **Otimização da "Dobra":** Ajustei a escala do H1 para garantir que, logo no viewport inicial, o usuário visualize a proposta de valor e o CTA principal sem necessidade de scroll.

**[Acesse o Protótipo no Figma](https://www.figma.com/design/IOoFmCy4TfD01sVXQABXq1/Work-Center-desk-%E2%80%94-Desafio-Frontend?node-id=0-1&t=ozOx1qFKdt2cV5Uz-1)**

---

## Orgulho Técnico

A parte do projeto de que mais me orgulho é a **estratégia de modularização e o uso de recursos avançados no Figma**, como Variáveis e Componentes.

* **Componentes com Variáveis de Hover:** Criei componentes interativos utilizando variáveis para os estados de *hover*. Isso permite simular com precisão o comportamento real do código no protótipo, definindo mudanças de cor e elevação de forma sistemática.
* **Organização por Seções:** Estruturei o arquivo organizando os componentes dentro de seções que correspondem exatamente à arquitetura da página (Hero, Features, Pricing, etc.), facilitando o *handoff* técnico.
* **Lógica de Empilhamento:** Planejei a transição do desktop para o mobile com foco em componentes reutilizáveis, garantindo que a identidade visual e a hierarquia de informações permanecessem intactas em qualquer dispositivo.

---

## Autocrítica

**O que eu faria diferente com mais tempo?**

Sendo honesto, com mais tempo disponível, meu foco seria o **desenvolvimento completo do código do projeto**.

* **Implementação Funcional:** Gostaria de ter transformado este protótipo em uma aplicação funcional utilizando **HTML5/CSS3 semântico**.
* **Design Tokens na Prática:** Teria aplicado os *Design Tokens* documentados diretamente em variáveis de CSS (`:root`), garantindo uma transição técnica perfeita do design para o código real e facilitando a escalabilidade do projeto.
