# AI Software Engineering Team

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Versão](https://img.shields.io/badge/versão-0.1.0-blue)

## Sobre o projeto

O AI Software Engineering Team é um projeto de Engenharia de Inteligência Artificial aplicado à Engenharia de Software, cujo objetivo é desenvolver um sistema multiagente composto por agentes especializados em diferentes etapas do ciclo de desenvolvimento de software.

A proposta consiste em simular uma equipe de engenharia utilizando agentes de inteligência artificial capazes de executar tarefas específicas, colaborar entre si e auxiliar profissionais na análise, implementação, manutenção, modernização, segurança e qualidade de sistemas.

O projeto possui caráter experimental, educacional e evolutivo, integrando conceitos de Engenharia de Software, Inteligência Artificial e Segurança Cibernética.

## Motivação

A evolução da inteligência artificial tem transformado a maneira como sistemas de software são desenvolvidos, analisados e mantidos.

Entretanto, a utilização de inteligência artificial no desenvolvimento de software exige mais do que a geração automatizada de código. É necessário estabelecer mecanismos de validação, segurança, qualidade, rastreabilidade e controle sobre os resultados produzidos.

Este projeto busca explorar a aplicação de agentes especializados como ferramentas de apoio à Engenharia de Software, promovendo a colaboração entre inteligência artificial e profissionais de tecnologia.

## Objetivos

- Desenvolver agentes de inteligência artificial especializados em Engenharia de Software.
- Automatizar tarefas repetitivas do ciclo de desenvolvimento.
- Auxiliar na identificação de bugs e vulnerabilidades.
- Apoiar a implementação e a modernização de sistemas.
- Automatizar a geração e a manutenção de testes.
- Promover boas práticas de desenvolvimento e qualidade de código.
- Explorar mecanismos de comunicação e colaboração entre agentes.
- Avaliar a precisão, a eficiência e o consumo de tokens dos agentes.
- Garantir a supervisão humana sobre decisões e alterações relevantes.

## Agentes

O sistema será composto por sete agentes especializados.

| Agente | Responsabilidade |
| --- | --- |
| Security Agent | Análise de segurança, identificação de vulnerabilidades e recomendações de mitigação. |
| Bug Hunter Agent | Investigação de bugs, identificação de causas e sugestões de correção. |
| QA Agent | Validação de requisitos, regras de negócio e qualidade funcional. |
| Developer Agent | Implementação de funcionalidades, correções, refatoração e modernização de código. |
| Test Engineer Agent | Geração, manutenção e análise de testes automatizados. |
| Code Reviewer Agent | Revisão de código, análise de boas práticas e identificação de melhorias. |
| Orchestrator Agent | Coordenação dos agentes, distribuição de tarefas e consolidação dos resultados. |

Cada agente possuirá responsabilidades, instruções, ferramentas, critérios de avaliação e documentação próprios.

## Arquitetura conceitual

O projeto será desenvolvido de maneira modular, permitindo que os agentes sejam implementados, testados e avaliados individualmente antes da integração com o sistema de orquestração.

```mermaid
flowchart TD
    U[Usuário / Engenheiro de Software]
    I[Interface de interação]
    O[Orchestrator Agent]

    U --> I
    I <--> O

    O <--> S[Security Agent]
    O <--> B[Bug Hunter Agent]
    O <--> Q[QA Agent]
    O <--> D[Developer Agent]
    O <--> T[Test Engineer Agent]
    O <--> C[Code Reviewer Agent]
```

A arquitetura será refinada ao longo do desenvolvimento, considerando os requisitos e as necessidades de cada agente.

## Estrutura prevista do repositório

```text
ai-software-engineering-team/
├── agents/
│   ├── agent-core/
│   ├── security-agent/
│   ├── bug-hunter-agent/
│   ├── qa-agent/
│   ├── developer-agent/
│   ├── test-engineer-agent/
│   ├── code-reviewer-agent/
│   └── orchestrator-agent/
├── docs/
│   └── agents/
├── backend/
├── frontend/
├── sandbox/
├── .gitignore
├── LICENSE
└── README.md
```

- `agents/`: implementação e recursos dos agentes especializados.
- `agents/agent-core/`: componentes compartilhados entre os agentes.
- `docs/`: documentação técnica, arquitetura e decisões do projeto.
- `docs/agents/`: documentação individual dos agentes.
- `backend/`: APIs, serviços e integração com os agentes.
- `frontend/`: interface de interação com os agentes.
- `sandbox/`: ambiente de experimentação, testes e validação.

## Tecnologias e conceitos

O projeto explorará os seguintes conceitos e recursos:

- Modelos de linguagem de grande escala (LLMs).
- Engenharia de prompts.
- Sistemas multiagentes.
- Orquestração de agentes.
- Integração com ferramentas e APIs.
- Engenharia de contexto.
- Avaliação de agentes de inteligência artificial.
- Segurança aplicada à inteligência artificial.
- Testes automatizados.
- Controle de versão com Git e GitHub.

A definição da stack tecnológica será realizada de forma incremental, considerando os requisitos técnicos de cada etapa.

## Roadmap

- [ ] Etapa 00 — Fundação do projeto.
- [ ] Etapa 01 — Security Agent.
- [ ] Etapa 02 — Bug Hunter Agent.
- [ ] Etapa 03 — QA Agent.
- [ ] Etapa 04 — Developer Agent.
- [ ] Etapa 05 — Test Engineer Agent.
- [ ] Etapa 06 — Code Reviewer Agent.
- [ ] Etapa 07 — Orchestrator Agent.
- [ ] Etapa 08 — Integração dos agentes.
- [ ] Etapa 09 — Interface de interação.
- [ ] Etapa 10 — Avaliação e otimização do sistema.

## Padronizações

O desenvolvimento seguirá as seguintes convenções:

| Item | Padronização |
| --- | --- |
| Documentação | Português |
| README | Português |
| Mensagens de commit | Português |
| Código-fonte | Inglês |
| Classes, funções e métodos | Inglês |
| Variáveis e atributos | Inglês |
| Controle de versão | Git e GitHub |
| Padrão de commits | Conventional Commits |

O projeto adotará princípios de Clean Code, SOLID, modularidade, separação de responsabilidades e desenvolvimento incremental.

## Segurança e responsabilidade

Os agentes serão desenvolvidos como ferramentas de apoio à Engenharia de Software, não como substitutos da supervisão humana.

As análises, recomendações e alterações produzidas pelos agentes deverão ser avaliadas antes de sua aplicação em ambientes reais.

O desenvolvimento e os experimentos serão realizados em ambientes controlados, evitando a exposição de informações confidenciais, credenciais e dados sensíveis.

## Status do projeto

Projeto em desenvolvimento, atualmente na etapa de fundação.

## Autora

Kathleen Ferreira

Engenheira de Software e pós-graduanda em Engenharia de Inteligência Artificial.
