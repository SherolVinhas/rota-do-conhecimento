# 🧭 Rota do Conhecimento

Assistente de planejamento com inteligência artificial e Notion — Projeto Final da Trilha Santander / DIO.

## 1. Problema e diferencial

Transformar um objetivo amplo em ações organizadas pode ser difícil quando não há um método para definir prioridades, prever obstáculos e acompanhar resultados. A Rota do Conhecimento combina um Planner relacional no Notion com cinco habilidades reutilizáveis de IA. O método pode ser adaptado a objetivos de estudo, carreira ou negócio.

O diferencial é a validação humana: a IA propõe, a pessoa analisa e aprova, e o registro é feito manualmente. Informações ausentes não são inventadas.

## 2. Ferramentas utilizadas

- **Notion:** bases de dados, propriedades, relações, visualizações em tabela, calendário e quadro Kanban, além de subpáginas para instruções reutilizáveis.
- **ChatGPT:** elaboração e teste das instruções, organização das propostas em Markdown e revisão do planejamento.
- **GitHub:** destino da documentação pública do projeto.

A integração automática com o Notion não faz parte desta versão. Durante o primeiro teste surgiu uma solicitação de integração; o procedimento foi ajustado para manter os testes no chat e os registros manuais.

## 3. Estudo de caso demonstrativo

**Objetivo:** Desenvolver competências em pesquisa histórica digital, curadoria de informações e inteligência artificial, visando à atuação profissional em projetos de pesquisa e gestão do conhecimento.

**Contexto fictício:** profissional com bacharelado em História, experiência em pesquisa bibliográfica e documental e conhecimentos iniciais em IA e gestão digital.

**Resultado esperado:** produzir um portfólio demonstrativo de pesquisa histórica digital, análise de fontes, curadoria de informações e aplicação de ferramentas de IA.

**Prazo e tempo disponível:** a definir.

![Apresentação e objetivo](imagens/planner-01.png)

## 4. Estrutura do Planner

| Base | Propriedades principais | Finalidade |
|---|---|---|
| Objetivos | Nome, Status, Categoria, Prioridade, Prazo, Resultado esperado | Centralizar objetivos |
| Tarefas | Nome, Status, Prioridade, Data de Início, Prazo, Descrição, Objetivos vinculados | Organizar o plano de ação |
| Gestão de obstáculos | Nome, Status, Impacto, Alternativa, Objetivos vinculados | Antecipar dificuldades e alternativas |
| Desenvolvimento de competências | Nome, Status, Categoria, Nível de aprendizagem, Fonte de estudo, Evidências de aprendizagem | Registrar aprendizagem e evidências |

As bases de tarefas e obstáculos se relacionam à base Objetivos. O calendário e o quadro de acompanhamento são visualizações vinculadas à base Tarefas, evitando duplicação de registros.

### Plano de ação

1. Diagnóstico das competências atuais.
2. Pesquisa histórica digital.
3. Curadoria e organização de informações.
4. Inteligência artificial aplicada.
5. Gestão do conhecimento.
6. Desenvolvimento de projeto prático integrado.

![Tabela de tarefas](imagens/planner-02.png)
![Relação com objetivos](imagens/planner-03.png)

### Rotina

Calendário vinculado à data de início das tarefas. As datas permanecem em branco até a definição da disponibilidade.

![Calendário](imagens/planner-04.png)

### Obstáculos

| Obstáculo potencial | Impacto | Alternativa |
|---|---|---|
| Dificuldade com ferramentas digitais | Alto | Utilizar tutoriais e exercícios práticos |
| Fontes históricas pouco confiáveis | Alto | Verificar a procedência e comparar fontes |
| Excesso de informações | Médio | Classificar e organizar por categorias |

![Gestão de obstáculos](imagens/planner-05.png)

### Acompanhamento

Quadro agrupado por status: Não iniciada, Em andamento e Concluído. Na demonstração, as seis tarefas estão não iniciadas.

![Quadro de acompanhamento](imagens/planner-06.png)

### Bases de apoio

![Objetivos](imagens/planner-07.png)
![Desenvolvimento de competências](imagens/planner-08.png)

A base de competências está preparada para uso futuro, sem evidências de aprendizagem cadastradas.

## 5. Instruções aplicadas às habilidades

As instruções abaixo sintetizam o método utilizado nos testes e podem ser reutilizadas com outros objetivos.

```markdown
Preserve o objetivo informado e o contexto aprovado.
Diferencie fatos fornecidos de sugestões e hipóteses.
Não invente datas, prazos, recursos ou evidências.
Registre informações ausentes como "Não definido".
Apresente propostas estruturadas em Markdown.
Solicite validação humana antes de avançar.
Nesta versão, não acione ferramentas externas nem faça registros automáticos.
```

| Habilidade | Descrição e instrução específica | Resultado esperado |
|---|---|---|
| 1. Esclarecer e registrar o objetivo | Identificar intenção, motivação, ponto de partida, resultado esperado e critério de conclusão. | Objetivo estruturado para aprovação |
| 2. Transformar o objetivo em plano de ação | Dividir o objetivo em etapas, tarefas, prioridades, recursos e critérios de conclusão. | Plano de ação organizado |
| 3. Adaptar o plano à rotina | Considerar disponibilidade, compromissos, descanso e imprevistos, sem inventar horários. | Proposta de rotina flexível |
| 4. Antecipar obstáculos e definir alternativas | Distinguir obstáculos reais e potenciais, identificar causas, classificar impacto e sugerir alternativas. | Gestão preventiva de obstáculos |
| 5. Revisar o progresso | Comparar evidências com critérios de conclusão, distinguir planejamento de execução e propor ajustes. | Revisão e próximos passos |

## 6. Demonstração e testes

### Teste 01 — Objetivo

O objetivo foi estruturado e submetido à aprovação.

![Resposta do teste 01](imagens/teste-01.png)

### Teste 02 — Plano de ação

A IA propôs seis etapas, prioridades e critérios de conclusão, preservando o objetivo original.

![Etapas do plano](imagens/teste-09.png)
![Critérios de conclusão](imagens/teste-12.png)

### Teste 03 — Rotina

O registro de validação indica uma proposta flexível, com descanso e imprevistos considerados, sem horários inventados.

![Validação da rotina](imagens/teste-15.png)
![Histórico dos três testes](imagens/teste-16.png)

### Teste 04 — Obstáculos

O registro de validação indica cinco obstáculos analisados, com causas, impactos e alternativas. Três exemplos foram cadastrados no Planner.

![Validação dos obstáculos](imagens/teste-17.png)

### Teste 05 — Progresso

A validação final registra a aprovação dos cinco testes e distingue a conclusão do planejamento da execução do objetivo profissional.

![Validação final](imagens/teste-19.png)
![Avaliação final](imagens/teste-21.png)

## 7. Resultados e limitações

- Cinco habilidades testadas e aprovadas pela usuária, conforme o registro consolidado.
- Seis tarefas demonstrativas cadastradas e três obstáculos potenciais registrados.
- Calendário e quadro vinculados à base de tarefas.
- O objetivo profissional não foi executado; competências adquiridas não foram comprovadas.
- Os prints dos testes 03 a 05 documentam principalmente a validação, não a íntegra das respostas.
- As habilidades são instruções reutilizáveis, não automações executadas pelo Notion.

## 8. Possibilidades de evolução

Integração autorizada com o Notion, revisão semanal, calendário integrado e novas habilidades, após validação das necessidades e permissões.

## 9. Referência

Documento orientador: **Entendendo o Desafio**, Projeto Final da Trilha Santander / DIO.

Ferramenta indicada: [Notion](https://www.notion.com/).
