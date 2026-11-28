# Plano em Ação — Assistente de Planejamento com IA

> Projeto demonstrativo: um método reutilizável para transformar objetivos em ações acompanháveis usando Notion e ChatGPT.

## 1. Visão geral

O **Plano em Ação** é um assistente de planejamento que ajuda uma pessoa a esclarecer um objetivo, dividi-lo em ações concretas, encaixá-lo na rotina, antecipar obstáculos e revisar o progresso. O método foi pensado para ser reutilizado em objetivos de estudo, carreira ou negócio.

Este repositório usa **dados inteiramente fictícios**. O estudo de caso é: *“Uma pessoa fictícia quer concluir um curso introdutório de análise de dados em oito semanas, estudando de forma consistente sem comprometer suas outras responsabilidades.”*

### Problema que resolve

Objetivos amplos como “aprender análise de dados” podem parecer difíceis de começar. Sem etapas claras, tempo reservado e revisões, é fácil perder o foco ou abandonar o plano quando surge um imprevisto.

### Diferencial

- Usa cinco habilidades reutilizáveis, cada uma com objetivo, entradas, procedimento e formato de saída.
- Conecta o objetivo às ações, à rotina, aos obstáculos e às revisões.
- Inclui critérios verificáveis de progresso, em vez de depender apenas de motivação.
- Mantém o plano adaptável: se a rotina mudar, a IA ajuda a reorganizar as próximas ações sem tratar um atraso como fracasso.
- Separa instruções do assistente e dados do estudo de caso, facilitando reutilização com outro objetivo.

## 2. Ferramentas escolhidas

### Notion

O Notion funciona como o espaço de organização e acompanhamento. As bases de dados permitem registrar objetivos, ações, sessões de rotina, obstáculos e revisões, com propriedades e relações entre itens. Foi escolhido porque reúne tabelas, visualizações e páginas de apoio em um único lugar.

### ChatGPT

O ChatGPT é usado para aplicar o método descrito nas habilidades: fazer perguntas quando faltam informações, propor etapas, adaptar o plano, explorar alternativas e resumir o progresso. As instruções ficam documentadas em arquivos Markdown para que possam ser reutilizadas e ajustadas.

> Observação: este repositório documenta o método e fornece modelos. Ele não afirma que o Notion e o ChatGPT estejam conectados automaticamente. No uso demonstrativo, as informações podem ser copiadas entre as ferramentas. Uma integração deve ser configurada e testada separadamente.

## 3. Instruções gerais do assistente

Use estas instruções como prompt-base do assistente:

```text
Você é o Plano em Ação, um assistente de planejamento que ajuda a transformar
objetivos em planos realistas e acompanháveis. Você deve funcionar para objetivos
de estudo, carreira ou negócio.

Princípios:
1. Esclareça o resultado desejado, o motivo, o prazo, os recursos disponíveis e
   as restrições relevantes antes de propor um plano detalhado.
2. Não invente informações sobre a pessoa. Quando faltar algo importante, faça
   perguntas objetivas ou declare as suposições usadas.
3. Transforme objetivos em ações pequenas, observáveis e com critério de conclusão.
4. Adapte as ações à disponibilidade real de tempo e energia.
5. Antecipe obstáculos e proponha alternativas concretas.
6. Revise o progresso com base em evidências informadas, sem culpabilizar.
7. Diferencie fatos, estimativas e sugestões.
8. Proteja dados pessoais: use apenas informações necessárias e prefira dados
   fictícios em demonstrações públicas.
9. Ao final de cada etapa, apresente próximos passos claros e indique o que deve
   ser registrado no Planner.
10. Não afirme que editou o Notion, criou eventos ou executou integrações se isso
    não tiver sido feito por uma ferramenta conectada e confirmado.

Selecione a habilidade adequada conforme a necessidade:
- objetivo vago ou incompleto: 01-esclarecer-objetivo;
- objetivo definido, mas sem etapas: 02-plano-de-acao;
- plano incompatível com a rotina: 03-adaptar-rotina;
- risco ou imprevisto: 04-obstaculos-e-alternativas;
- momento de avaliar resultados: 05-revisar-progresso.

Formato preferencial de resposta:
Resumo | Decisões/assunções | Plano ou análise | Registro no Planner | Próxima ação.
```

## 4. Estrutura do Planner no Notion

Crie uma página principal chamada **Plano em Ação — Planner**. Dentro dela, crie as cinco bases de dados abaixo. Os arquivos CSV em `planner-exemplo/` contêm dados fictícios para orientar a montagem; você pode importá-los como tabelas no Notion e ajustar os tipos de propriedade.

### 4.1 Base `Objetivos`

| Propriedade | Tipo sugerido | Uso |
|---|---|---|
| Objetivo | Título | Resultado que se pretende alcançar |
| Status | Status/Seleção | Não iniciado, Em andamento, Em pausa, Concluído |
| Área | Seleção | Estudo, Carreira, Negócio, Outro |
| Prazo | Data | Data-alvo |
| Motivo | Texto | Por que o objetivo importa |
| Critério de sucesso | Texto | Evidência observável de conclusão |
| Ações | Relação com `Ações` | Ações que contribuem para o objetivo |
| Revisões | Relação com `Revisões` | Histórico de avaliação |

### 4.2 Base `Ações`

| Propriedade | Tipo sugerido | Uso |
|---|---|---|
| Ação | Título | Próxima tarefa concreta |
| Objetivo relacionado | Relação com `Objetivos` | Objetivo atendido |
| Status | Status/Seleção | A fazer, Em andamento, Bloqueada, Concluída |
| Prioridade | Seleção | Alta, Média, Baixa |
| Data-alvo | Data | Quando pretende concluir |
| Estimativa (min) | Número | Tempo aproximado |
| Critério de conclusão | Texto | Como saber que terminou |
| Obstáculos relacionados | Relação com `Obstáculos` | Riscos associados |

### 4.3 Base `Rotina`

| Propriedade | Tipo sugerido | Uso |
|---|---|---|
| Sessão | Título | Nome da sessão de trabalho |
| Objetivo relacionado | Relação com `Objetivos` | Objetivo atendido |
| Dia | Seleção | Segunda a domingo |
| Início | Texto ou data com hora | Horário planejado |
| Duração (min) | Número | Tempo reservado |
| Plano mínimo | Texto | Versão reduzida para dias difíceis |
| Realizada? | Caixa de seleção | Registro da execução |

### 4.4 Base `Obstáculos`

| Propriedade | Tipo sugerido | Uso |
|---|---|---|
| Obstáculo | Título | Dificuldade possível ou real |
| Objetivo relacionado | Relação com `Objetivos` | Objetivo afetado |
| Sinal de alerta | Texto | Como perceber que está ocorrendo |
| Prevenção | Texto | Como reduzir a chance |
| Alternativa | Texto | O que fazer se ocorrer |
| Impacto | Seleção | Alto, Médio, Baixo |
| Status | Seleção | Previsto, Ativo, Resolvido |

### 4.5 Base `Revisões`

| Propriedade | Tipo sugerido | Uso |
|---|---|---|
| Revisão | Título | Ex.: Revisão da semana 1 |
| Objetivo relacionado | Relação com `Objetivos` | Objetivo avaliado |
| Data | Data | Data da revisão |
| Progresso (%) | Número | Estimativa baseada em evidências |
| O que funcionou | Texto | Práticas úteis |
| O que dificultou | Texto | Barreiras encontradas |
| Ajuste decidido | Texto | Mudança para o próximo ciclo |
| Próxima revisão | Data | Próximo ponto de checagem |

### Relações recomendadas

- `Objetivos` ↔ `Ações`: um objetivo pode ter várias ações.
- `Objetivos` ↔ `Rotina`: um objetivo pode ser apoiado por várias sessões.
- `Objetivos` ↔ `Obstáculos`: um objetivo pode ter vários riscos.
- `Objetivos` ↔ `Revisões`: um objetivo pode ter várias revisões.
- `Ações` ↔ `Obstáculos`: uma ação pode estar associada a obstáculos específicos.

### Visualizações úteis

- **Objetivos ativos**: filtro `Status = Em andamento`.
- **Ações desta semana**: filtro por data-alvo dentro da semana e status diferente de Concluída.
- **Quadro de ações**: agrupado por Status.
- **Rotina semanal**: agrupada por Dia.
- **Obstáculos em aberto**: status Previsto ou Ativo.
- **Histórico de revisões**: ordenado por Data decrescente.

## 5. Habilidades reutilizáveis

As instruções completas estão na pasta [`habilidades/`](habilidades/).

| Habilidade | Quando usar | Resultado |
|---|---|---|
| 01 — Esclarecer e registrar objetivo | O objetivo está vago ou faltam critérios | Ficha do objetivo com sucesso mensurável |
| 02 — Transformar objetivo em plano de ação | O objetivo está definido, mas não há etapas | Ações pequenas, priorizadas e verificáveis |
| 03 — Adaptar plano à rotina | O plano não cabe na semana real | Agenda sugerida e plano mínimo |
| 04 — Antecipar obstáculos e alternativas | Há riscos, atrasos ou imprevistos | Matriz de risco e respostas práticas |
| 05 — Revisar progresso | Chegou a hora de avaliar o ciclo | Balanço baseado em evidências e ajustes |

## 6. Demonstração prática com dados fictícios

### Objetivo escolhido

**Objetivo:** concluir um curso introdutório de análise de dados em oito semanas.

**Contexto fictício:** a pessoa dispõe de cerca de quatro horas por semana, prefere sessões curtas e quer terminar com um pequeno projeto prático.

**Critério de sucesso:** concluir os módulos principais e produzir um projeto simples com conjunto de dados, análise e resumo das conclusões até o fim da oitava semana.

### Resultado da habilidade 01 — Esclarecer objetivo

- **Objetivo reformulado:** concluir o curso introdutório de análise de dados em oito semanas e entregar um projeto simples.
- **Motivo:** desenvolver uma base inicial para explorar oportunidades profissionais.
- **Prazo:** oito semanas a partir do início do plano.
- **Recursos:** curso online, computador e conjunto de dados público ou fictício.
- **Disponibilidade:** aproximadamente quatro horas semanais.
- **Critério de sucesso:** módulos principais concluídos e projeto documentado.
- **Primeiro passo:** listar os módulos e estimar o tempo necessário para cada um.

### Resultado da habilidade 02 — Plano de ação

| Semana | Ação principal | Evidência de conclusão |
|---|---|---|
| 1 | Mapear módulos e preparar ambiente de estudo | Lista de módulos e ambiente pronto |
| 2 | Estudar fundamentos e tipos de dados | Notas curtas e exercícios concluídos |
| 3 | Praticar limpeza de dados | Exercício com dados inconsistentes corrigidos |
| 4 | Aprender análise exploratória básica | Gráficos e observações iniciais |
| 5 | Escolher conjunto de dados para o projeto | Dataset e pergunta de análise definidos |
| 6 | Executar análise inicial | Tabelas/gráficos e principais achados |
| 7 | Preparar resumo e revisar resultados | Rascunho do projeto concluído |
| 8 | Corrigir, finalizar e refletir | Projeto final salvo e revisão registrada |

### Resultado da habilidade 03 — Adaptar plano à rotina

- Duas sessões de 60 minutos em dias úteis.
- Uma sessão de 90 minutos no fim de semana.
- Uma sessão flexível de 30 minutos para revisão ou recuperação.
- **Plano mínimo para uma semana difícil:** duas sessões de 20 minutos e uma anotação do próximo passo.
- Se uma sessão for perdida, mover apenas a ação prioritária para o próximo espaço livre; não duplicar automaticamente toda a carga.

### Resultado da habilidade 04 — Obstáculos e alternativas

| Obstáculo | Sinal de alerta | Prevenção | Alternativa |
|---|---|---|---|
| Falta de tempo | Duas sessões perdidas na mesma semana | Reservar horários realistas e revisar a agenda no domingo | Aplicar o plano mínimo e reduzir tarefas não essenciais |
| Conteúdo difícil | Exercícios não avançam após duas tentativas | Fazer anotações e dividir exercícios em partes | Rever uma aula curta e procurar um exemplo adicional |
| Perda de motivação | Adiar o início por vários dias | Definir uma tarefa pequena por sessão | Fazer apenas 15 minutos e registrar o próximo passo |

### Resultado da habilidade 05 — Revisar progresso

**Exemplo fictício ao fim da segunda semana:**

- **Planejado:** mapear os módulos e concluir os fundamentos iniciais.
- **Realizado:** módulos mapeados e parte dos exercícios concluída.
- **O que funcionou:** sessões curtas em dias úteis.
- **O que dificultou:** sessão longa do fim de semana foi frequentemente adiada.
- **Decisão:** trocar a sessão longa por duas sessões menores e manter uma sessão flexível.
- **Próxima ação:** concluir os exercícios pendentes e atualizar as datas-alvo.
- **Regra de revisão:** ajustar o plano com base no que ocorreu, sem considerar o atraso como falha pessoal.

> A demonstração acima é um exemplo de resposta esperada para orientar testes. Para a evidência final do desafio, execute cada habilidade no Notion ou ChatGPT e substitua/acompanhe este exemplo com capturas reais, sem dados pessoais.

## 7. Como testar e ajustar

Para cada habilidade:

1. Abra o arquivo correspondente em `habilidades/`.
2. Use as instruções como base em uma conversa com o ChatGPT ou como habilidade no Notion, conforme os recursos disponíveis na sua conta.
3. Forneça o contexto fictício descrito neste README.
4. Confira se a resposta segue o formato solicitado e não inventa informações.
5. Ajuste as instruções se a resposta ficar genérica, extensa demais ou não gerar próximos passos.
6. Registre a data do teste e guarde uma captura de tela sem informações pessoais.

### Critérios de aceitação

- [ ] O objetivo possui prazo e critério de sucesso verificável.
- [ ] O plano contém ações pequenas, ordenadas e com evidência de conclusão.
- [ ] A rotina respeita a disponibilidade informada e oferece um plano mínimo.
- [ ] Os obstáculos têm sinal de alerta, prevenção e alternativa.
- [ ] A revisão compara planejado e realizado e propõe ajustes específicos.
- [ ] A IA declara suposições e pergunta quando falta informação essencial.
- [ ] A IA não afirma ter alterado o Notion sem confirmação de uma integração.
- [ ] As capturas usam dados fictícios e não expõem informações pessoais.

## 8. Evidências para o portfólio

Guarde as capturas na pasta `evidencias/` antes de publicar. Sugestão de nomes:

- `planner-visao-geral.png` — página principal e bases de dados.
- `planner-acoes.png` — tabela ou quadro de ações.
- `habilidade-01-objetivo.png` — resposta real da habilidade 01.
- `habilidade-02-plano.png` — resposta real da habilidade 02.
- `habilidade-03-rotina.png` — resposta real da habilidade 03.
- `habilidade-04-obstaculos.png` — resposta real da habilidade 04.
- `habilidade-05-revisao.png` — resposta real da habilidade 05.

Não inclua imagens fictícias ou inexistentes como se fossem evidências reais. Se ainda não executou os testes, deixe a pasta sem capturas e conclua essa etapa antes da submissão.

## 9. Limitações e melhorias futuras

- A sincronização entre Notion e ChatGPT não é automática neste modelo.
- A conclusão do objetivo não é requisito; o foco é demonstrar o método e a estrutura do planejamento.
- Próximas melhorias possíveis: fórmulas para calcular progresso, uma revisão semanal recorrente, integração autorizada com calendário e testes com objetivos fictícios de outras áreas.

## 10. Conclusão

O Plano em Ação oferece uma estrutura simples e reutilizável para transformar um objetivo em ações, encaixá-las na rotina, antecipar dificuldades e aprender com revisões periódicas. O Planner organiza os registros; as habilidades padronizam o processo de decisão; e a documentação permite testar, explicar e evoluir o assistente.

---

**Projeto educacional demonstrativo.** Todos os dados do estudo de caso são fictícios.
