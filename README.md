# VetAgenda: sistema de gerenciamento de consultas veterinárias

Projeto Integrador de Análise e Projeto de Sistemas, 2026.  
IFPR, Centro de Referência Ponta Grossa. Técnico em Informática Integrado ao Ensino Médio.

**Autoria:** Mayara Mierzva

**Cliente fictícia:** Clarice, secretária da clínica veterinária, responsável pela organização dos agendamentos.

**Uso de inteligência artificial:** O ChatGPT foi utilizado como apoio na revisão da escrita, organização da documentação e esclarecimento de conceitos de análise e modelagem. As decisões e a revisão final do projeto foram realizadas pela autora.

## Apresentação do projeto

O VetAgenda foi criado para uma clínica veterinária que organiza seus horários por WhatsApp e agenda de papel. Esse método pode causar conflitos de horário e dificultar a consulta dos atendimentos do dia. O sistema centraliza os dados de tutores, animais, veterinários e consultas, facilitando a organização da agenda. A secretária poderá realizar e consultar os agendamentos, enquanto os veterinários poderão acompanhar seus horários.

## Demonstração

A tela principal do protótipo é o formulário de agendamento, utilizado pela Secretária para informar os dados necessários à consulta.

**Figura — Tela principal do VetAgenda: Agendar consulta.**

![Tela principal do VetAgenda](prototipos/tela-1.png)

**Fonte:** Elaborado pela autora (2026).

O protótipo navegável está disponível no [Figma — VetAgenda](https://www.figma.com/design/MFNmjmfzOT9kFjaNAnRxu6/PROTOTIPO-VETAGENDA?node-id=0-1&t=J24l9UDouscsRTm2-1).

## Documento do projeto

A numeração é a do modelo de trabalho do IFPR. As seções que não fazem parte desta entrega permanecem com o cadeado, conforme a orientação da atividade.

| Seção | Arquivo | Situação |
|---|---|---|
| 3.1 Abordagem de Desenvolvimento | [docs/3.1-abordagem-de-desenvolvimento.md](docs/3.1-abordagem-de-desenvolvimento.md) | ✅ |
| 3.2 Ferramentas e Tecnologias | [docs/3.2-ferramentas-e-tecnologias.md](docs/3.2-ferramentas-e-tecnologias.md) | 🔒 |
| 3.3 Arquitetura do Sistema | [docs/3.3-arquitetura-do-sistema.md](docs/3.3-arquitetura-do-sistema.md) | 🔒 |
| 4.1 Descrição do Projeto | [docs/4.1-descricao-do-projeto.md](docs/4.1-descricao-do-projeto.md) | ✅ |
| 4.2.1 Levantamento de Requisitos | [docs/4.2.1-levantamento-de-requisitos.md](docs/4.2.1-levantamento-de-requisitos.md) | ✅ |
| 4.2.2 Modelagem de Casos de Uso | [docs/4.2.2-casos-de-uso.md](docs/4.2.2-casos-de-uso.md) | ✅ |
| 4.2.3 Modelagem de Classes | [docs/4.2.3-classes.md](docs/4.2.3-classes.md) | ✅ |
| 4.2.4 Modelagem de Sequência | [docs/4.2.4-sequencia.md](docs/4.2.4-sequencia.md) | ✅ |
| 4.2.5 Modelagem de Atividade | [docs/4.2.5-atividade.md](docs/4.2.5-atividade.md) | ✅ |
| 4.2.6 Modelagem de Banco de Dados | [docs/4.2.6-banco-de-dados.md](docs/4.2.6-banco-de-dados.md) | ✅ |
| 4.2.7 Design de Interface | [docs/4.2.7-design-de-interface.md](docs/4.2.7-design-de-interface.md) | ✅ |

## Tecnologias

> 🔒 Seções 3.2 e 3.3 serão desenvolvidas em Projeto e Desenvolvimento de Sistemas, conforme a orientação da entrega.

## Protótipo de interface

O protótipo representa o fluxo principal do UC04 — Agendar consulta, com três telas: formulário de agendamento, agenda de consultas e confirmação do agendamento.

| Tela | Descrição |
|---|---|
| [Tela 1 — Agendar consulta](prototipos/tela-1.png) | Formulário para informar os dados do tutor, animal, veterinário, data e horário. |
| [Tela 2 — Agenda de consultas](prototipos/tela-2.png) | Visualização dos atendimentos e acesso para iniciar um novo agendamento. |
| [Tela 3 — Confirmação](prototipos/tela-3.png) | Mensagem de confirmação após o agendamento. |

**Protótipo navegável no Figma:** [VetAgenda — Protótipo](https://www.figma.com/design/MFNmjmfzOT9kFjaNAnRxu6/PROTOTIPO-VETAGENDA?node-id=0-1&t=J24l9UDouscsRTm2-1)

A descrição das telas, sua relação com os requisitos, a rastreabilidade e os princípios de usabilidade estão em [4.2.7 — Design de Interface](docs/4.2.7-design-de-interface.md).

## Organização do repositório

- `docs/`: seções da documentação do projeto, organizadas pela numeração do modelo do IFPR.
- `diagramas/`: diagramas editáveis em `.drawio` e suas imagens em `.png`.
- `prototipos/`: imagens das três telas do protótipo.
- `exemplo-bibliotech/`: material de referência para organização das seções. O conteúdo do VetAgenda foi elaborado para o problema e o escopo deste projeto.

---

**Profe. Berssa** | Dr. João Henrique Berssanette
