<div align="center">
  <img src="assets/lia-logo.png" alt="LIA — Plataforma para bibliotecas" width="380">
  <h1>LIA · Plataforma de Gestão Bibliotecária</h1>
  <p>Consulta, reservas e gestão de acervos em uma experiência web integrada.</p>
  <p>
    <img src="https://img.shields.io/badge/Status-Protótipo_interativo-0F6E75" alt="Status: protótipo interativo">
    <img src="https://img.shields.io/badge/Engenharia_de_Software-II-12343B" alt="Engenharia de Software II">
    <img src="https://img.shields.io/badge/Projeto-2026-EDF7F6?labelColor=12343B" alt="Projeto de 2026">
  </p>
  <p><a href="https://lia.fillipecampos-96-ma.workers.dev/"><strong>▶ Explorar demonstração online</strong></a></p>
  <p><a href="#sobre">Sobre</a> · <a href="#funcionalidades">Funcionalidades</a> · <a href="#engenharia">Engenharia</a> · <a href="#acessibilidade">Acessibilidade</a> · <a href="#equipe">Equipe</a></p>
</div>

<img src="assets/catalogo.webp" alt="Interface de consulta ao catálogo bibliográfico da LIA" width="100%">

## Sobre

A LIA é um projeto acadêmico de Engenharia de Software que propõe uma plataforma web responsiva para bibliotecas públicas, escolares, universitárias e privadas. O projeto surgiu da necessidade de centralizar informações dispersas sobre obras, exemplares, disponibilidade, localização e atendimento.

Nesta etapa, o objetivo foi transformar requisitos e regras de negócio em um protótipo navegável de alta fidelidade, permitindo avaliar a experiência de diferentes usuários antes da implementação de um sistema transacional.

| 17 requisitos funcionais | 8 casos de uso | 4 perfis de acesso | 15 telas mapeadas |
| :---: | :---: | :---: | :---: |
| 8 requisitos não funcionais | 11 regras de negócio | 10 verificações planejadas | Charter v3.6 |

## Funcionalidades

| Perfil | Experiência demonstrada |
| --- | --- |
| **Leitor** | Consulta ao catálogo, filtros, detalhes de obras, reserva de exemplar, agendamento e ticket. |
| **Bibliotecário (ADM)** | Validação de tickets, atendimento presencial, retirada e devolução. |
| **Gestor de acervo (Master)** | Gestão de obras, exemplares, localização e disponibilidade. |
| **Administrador (Root)** | Gestão de instituições, contas administrativas e perfis de acesso. |

### Jornada de circulação

```mermaid
flowchart LR
    A[Consultar catálogo] --> B[Selecionar exemplar]
    B --> C[Agendar e reservar]
    C --> D[Emitir ticket]
    D --> E[Validar e retirar]
    E --> F[Devolver]
```

A jornada conecta as ações do leitor ao atendimento do bibliotecário. O projeto também contempla situações como indisponibilidade, cancelamento e tickets inválidos.

### Interfaces selecionadas

| Reserva e ticket | Atendimento presencial |
| :---: | :---: |
| <img src="assets/reserva.webp" alt="Prancha ilustrativa de reserva e ticket" width="100%"> | <img src="assets/atendimento.webp" alt="Prancha ilustrativa de atendimento ADM" width="100%"> |
| **Gestão de acervo · Master** | **Administração · Root** |
| <img src="assets/acervo.webp" alt="Interface de gestão de acervo" width="100%"> | <img src="assets/admin.webp" alt="Interface de administração da plataforma" width="100%"> |

*Capturas e pranchas do protótipo acadêmico, com dados fictícios.*

## Engenharia

O desenvolvimento do projeto foi organizado em etapas de pesquisa comparativa, especificação, modelagem, identidade visual, prototipação e planejamento de avaliação.

### Rastreabilidade dos requisitos

| Caso de uso | Requisitos vinculados |
| --- | --- |
| UC01 · Consultar informações da biblioteca | RF01, RF15 |
| UC02 · Gerenciar conta | RF02–RF04 |
| UC03 · Consultar catálogo | RF05–RF07 |
| UC04 · Gerenciar reserva e ticket | RF08–RF10 |
| UC05 · Atender circulação presencial | RF11 |
| UC06 · Gerenciar acervo | RF12–RF14 |
| UC07 · Gerenciar instituições | RF16 |
| UC08 · Gerenciar usuários e perfis | RF17 |

### Decisões de projeto

- **Separação de obra e exemplar:** uma obra pode possuir exemplares com localizações e condições de disponibilidade distintas.
- **Controle por perfil:** as ações previstas dependem do papel e do vínculo institucional do usuário.
- **Consistência da circulação:** as regras especificam reserva exclusiva por exemplar, validação do ticket e sequência de retirada e devolução.
- **Preservação do histórico:** registros com movimentações devem ser arquivados logicamente, evitando perda de rastreabilidade.
- **Tratamento de exceções:** os casos de uso descrevem fluxos principais, alternativas e situações de erro.

Essas decisões representam regras especificadas e jornadas demonstrativas, não garantias de segurança ou integridade de um backend em produção.

### Competências aplicadas

Engenharia de requisitos · Modelagem UML (casos de uso) · Regras de negócio · Prototipação de alta fidelidade · UX/UI · Design responsivo · Documentação técnica · Planejamento de testes · Trabalho em equipe

## Acessibilidade

A identidade visual utiliza verde-petróleo (`#0F6E75`), azul-escuro (`#12343B`), superfícies claras (`#EDF7F6`) e acento quente (`#F3CB91`), com tipografia Inter como referência.

O projeto adota a WCAG 2.2 AA como referência para contraste, semântica HTML, navegação por teclado, foco visível e comunicação de estados sem depender exclusivamente de cor.

A medição preliminar dos tokens de cor documentou contraste de **5,99:1** para branco sobre verde-petróleo e **13,29:1** para azul-escuro sobre branco. O plano de avaliação inclui inspeções de contraste, ampliação de texto, simulação cromática, HTML/ARIA, responsividade e usabilidade por tarefas.

> A conformidade integral com a WCAG 2.2 AA ainda não foi comprovada. Os testes completos precisam ser executados e registrados.

## Status e próximos passos

**Entrega atual:** protótipo web de alta fidelidade, demonstração online e documentação de Engenharia de Software II (2026).

As próximas etapas possíveis incluem implementação de persistência de dados, autenticação e autorização reais, validação transacional das regras de circulação e testes automatizados e assistivos. A Central de Ajuda atual é um FAQ editorial, sem chatbot ou IA generativa.

Este repositório é exclusivamente de documentação e portfólio. O código-fonte oficial permanece privado. A demonstração não deve ser utilizada para inserir dados pessoais reais.

## Equipe

| Autor | Contribuição registrada no Charter |
| --- | --- |
| **Filipe Campos de Oliveira** | Organização, desenvolvimento do protótipo, cronograma e validação acadêmica. |
| **Vinicius Batista Vieira** | Documentação, especificação, cenários, testes e validação. |

Projeto acadêmico desenvolvido em dupla na disciplina de Engenharia de Software II, sob orientação da Profa. Denise Lemes Fernandes Neves.

---

<div align="center">
  <strong>LIA · Plataforma para bibliotecas</strong><br>
  <a href="https://lia.fillipecampos-96-ma.workers.dev/">Acessar demonstração</a> · <a href="https://www.w3.org/TR/WCAG22/">Referência WCAG 2.2</a>
</div>
