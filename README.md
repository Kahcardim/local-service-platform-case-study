# Local Service Platform — QA & Product Engineering Case Study

> Case público e anonimizado de um produto real em produção. O código, a marca, os dados operacionais e a configuração de produção permanecem privados.

## Em 30 segundos

Construí e evoluí uma plataforma de aquisição e atendimento para um negócio local, trabalhando entre **QA, produto, frontend, SEO técnico e entrega contínua**. O foco foi transformar requisitos e defeitos reais em contratos verificáveis, impedir regressões de alto risco e manter uma experiência rápida e acessível durante a evolução do produto.

| Área | Evidência de experiência |
| --- | --- |
| QA | estratégia baseada em risco, regressão, E2E, acessibilidade e pós-deploy |
| Automação | Playwright, Node test runner e axe-core |
| CI/CD | GitHub Actions, quality gates, artefato aprovado e validação de produção |
| Frontend | React, JavaScript, Vite, HTML/CSS responsivo |
| Performance | Lighthouse e validações mobile/desktop |
| Produto | requisitos, critérios de aceite, priorização por risco e prevenção de reincidência |
| SEO | indexabilidade, metadata, conteúdo por intenção e acompanhamento por dados |

## Evidências visuais

> As imagens abaixo são **reproduções sanitizadas para portfólio**. Elas demonstram processo e leitura técnica sem publicar screenshots, métricas ou identificadores privados da aplicação real.

### Regression gate

![Sanitized regression report](assets/test-report-sample.svg)

### CI/CD quality pipeline

![Sanitized CI/CD pipeline](assets/pipeline-evidence.svg)

### Performance / accessibility audit

![Sanitized Lighthouse-style audit](assets/lighthouse-sample.svg)

➡️ [Ver a documentação das evidências](docs/EVIDENCE.md)

## O problema

Um produto local já publicado precisava crescer sem transformar cada alteração em risco para conversão, contato, agendamento, SEO ou experiência mobile. A dificuldade não era apenas corrigir bugs: era impedir que requisitos já aprovados fossem perdidos em mudanças futuras.

## Minha responsabilidade

Atuei de ponta a ponta em levantamento e consolidação de requisitos, análise de risco, arquitetura frontend, UX responsiva, testes funcionais e regressivos, automação de navegador, acessibilidade, SEO técnico, CI/CD, investigação de incidentes e documentação de recuperação.

A principal regra de engenharia adotada foi:

**requisito aprovado → baseline → teste/contrato → gate de release → validação em produção**

## Arquitetura sanitizada

```mermaid
flowchart LR
    U[Usuário] --> W[Frontend estático por rota]
    W --> C[Canal principal de conversão]
    W --> I[Integração externa]
    I -->|indisponível| F[Fallback operacional]

    D[Alteração] --> T[Testes rápidos]
    T --> R[Regressão de alto risco]
    R --> B[Build]
    B --> E[Testes de navegador + acessibilidade]
    E --> A[Artefato aprovado]
    A --> P[Publicação]
    P --> V[Validação pós-deploy]
```

O diagrama é propositalmente abstrato: demonstra a decisão arquitetural sem revelar endpoints, fornecedores, regras internas ou configuração da operação real.

## Qualidade orientada por risco

Nem todo teste merece o mesmo peso. O conjunto regressivo prioriza contratos cuja quebra afeta diretamente o usuário ou o negócio.

| Risco | Exemplo sanitizado | Cobertura | Release |
| --- | --- | --- | --- |
| Crítico | dado enviado ao destino errado | contrato + E2E | bloqueia |
| Alto | CTA principal deixa de funcionar | regressão de navegador | bloqueia |
| Alto | formulário perde validação essencial | unidade + E2E | bloqueia |
| Alto | página estratégica perde conteúdo aprovado | contrato de conteúdo | bloqueia |
| Médio | regressão responsiva | viewport/browser | exige correção |
| Médio | acessibilidade | axe + interação por teclado | exige avaliação |
| Baixo | detalhe cosmético sem impacto | inspeção direcionada | não bloqueia sozinho |

## Exemplo: bug → contrato regressivo

> **Cenário representativo e anonimizado.** Não contém dados ou regras do produto privado.

**Defeito:** uma alteração visual substitui acidentalmente um CTA já aprovado e quebra a jornada principal em determinado viewport.

**Análise:** o problema não é tratado como uma nova preferência de layout. Ele viola um requisito previamente aprovado.

**Critério de aceite:** o CTA deve permanecer presente, acionável e associado ao destino correto em viewports suportados.

**Regressão criada:** teste automatizado abre a rota, valida presença/visibilidade, verifica o destino e repete a execução em viewport mobile.

**Gate:** se o contrato falhar, o artefato não segue para publicação.

**Resultado:** a correção deixa de depender da memória de quem fizer a próxima alteração.

## Pipeline de entrega

```mermaid
flowchart LR
    C[Commit] --> U[Unit / Static]
    U --> Q[Contratos críticos]
    Q --> B[Build]
    B --> P[Playwright]
    P --> X[Acessibilidade]
    X --> L[Performance]
    L --> D[Deploy]
    D --> S[Smoke pós-deploy]
    S --> M[Monitoramento]
```

### Filosofia do pipeline

1. falhar cedo em validações baratas;
2. executar contratos de maior risco antes do deploy;
3. publicar o mesmo artefato que foi aprovado;
4. distinguir teste local de validação da aplicação realmente publicada;
5. manter recuperação documentada.

## Evidências de competência

### QA funcional e regressivo

- requisitos convertidos em critérios verificáveis;
- bugs reincidentes transformados em contratos automatizados;
- separação entre severidade, prioridade e risco de release;
- cobertura de desktop e mobile;
- validação de fluxos positivos, negativos e fallback.

### Automação

- **Playwright** para fluxos reais de navegador;
- **axe-core** para verificações automatizadas de acessibilidade;
- testes de unidade/contrato para feedback rápido;
- smoke tests pós-publicação;
- gates de CI para impedir publicação quando contratos críticos falham.

### Engenharia e entrega

- **React + JavaScript + Vite**;
- geração de HTML indexável por rota;
- **GitHub Actions** para CI/CD;
- **Lighthouse** para auditoria de performance;
- estratégia de rollback e recuperação;
- integração externa com fallback em vez de falha total da jornada.

### Produto e SEO

- baseline de requisitos para impedir sobrescrita acidental;
- mudanças orientadas por evidência em vez de refatoração indiscriminada;
- metadata, canonicals, sitemap e conteúdo por intenção;
- acompanhamento de indexabilidade, impressões, CTR e posição sem expor dados privados neste repositório.

## Matriz demonstrativa de testes

A matriz completa pertence ao projeto privado. Este recorte mostra o modelo utilizado:

| ID | Contrato | Nível | Prioridade | Automatização |
| --- | --- | --- | --- | --- |
| REG-001 | CTA principal permanece utilizável | E2E | P0 | Playwright |
| REG-002 | campos obrigatórios bloqueiam envio inválido | E2E | P0 | Playwright |
| REG-003 | destino do contato corresponde ao contrato | Contrato | P0 | Automatizado |
| REG-004 | rota estratégica preserva metadata | Estático | P1 | Automatizado |
| REG-005 | navegação funciona por teclado | A11y | P1 | axe + E2E |
| REG-006 | integração indisponível mantém fallback | E2E | P1 | Automatizado |
| REG-007 | viewport mobile preserva ação principal | Visual/funcional | P1 | Playwright |
| REG-008 | publicação corresponde à revisão aprovada | Pós-deploy | P0 | Automatizado |

## Indicadores — apresentação segura

Dados operacionais exatos não são publicados. Para demonstrar como resultados são avaliados, o projeto acompanha tendências, não apenas snapshots:

```text
Qualidade de release
Baseline        ██████░░░░
Após contratos  █████████░
Meta contínua   ██████████

Descoberta orgânica
Início          ██░░░░░░░░
Indexação       █████░░░░░
Otimização      ███████░░░
```

**Importante:** as barras acima são uma representação visual qualitativa, não métricas reais disfarçadas.

## Um exemplo de decisão que eu defenderia em entrevista

**Pergunta:** “Por que não automatizar tudo?”

**Resposta:** porque quantidade de testes não é sinônimo de cobertura útil. Primeiro identifico contratos de maior impacto — dados, conversão, navegação crítica, indexabilidade e regressões já observadas. Automatizo o que precisa de repetibilidade e velocidade; deixo exploração, percepção visual e cenários novos para análise humana. O objetivo é reduzir risco de release, não maximizar o contador de testes.

## Stack

`QA` · `Risk-based Testing` · `Regression Testing` · `Playwright` · `axe-core` · `Lighthouse` · `React` · `JavaScript` · `Vite` · `HTML/CSS` · `Git` · `GitHub Actions` · `CI/CD` · `SEO técnico` · `Acessibilidade` · `Responsive Testing`

## Documentação técnica pública

- [Estratégia de QA](docs/QA-STRATEGY.md)
- [Matriz de testes](docs/TEST-MATRIX.md)
- [Incident → Regression](docs/INCIDENT-TO-REGRESSION.md)
- [Evidências visuais](docs/EVIDENCE.md)

## O que este case demonstra

- capacidade de transformar requisitos ambíguos em contratos testáveis;
- pensamento crítico de QA além da execução de casos de teste;
- automação usada como ferramenta de risco, não como objetivo isolado;
- entendimento de frontend suficiente para investigar causa e prevenir regressão;
- experiência com pipeline, deploy e validação de produção;
- preocupação simultânea com usuário, negócio, acessibilidade, SEO e manutenção.

## Para entrevista

Posso explicar tecnicamente, sem revelar informações proprietárias:

- como priorizei a regressão;
- por que determinados testes bloqueiam release;
- como um defeito real virou contrato automatizado;
- como diferenciei validação local de pós-deploy;
- como tratei integração externa e fallback;
- como conciliei SEO, acessibilidade, performance e conversão;
- o que eu mudaria numa próxima iteração.

## Privacidade do case

Este repositório **não contém** código-fonte de produção, histórico privado, domínio do cliente, marca, credenciais, identificadores externos, regras operacionais detalhadas, dados de clientes, configuração de integrações, métricas privadas exatas ou estratégia competitiva.

Copyright © 2026 Kauan Cardim. Todos os direitos reservados.

## Competências, ferramentas e uso de IA

Revisão documental: **05/12/2026**. Base técnica inspecionada: `ec5d5b94a06a2f1fe0aa00a0db843747adc84fb4`.

| Dimensão | Participação / evidência |
| --- | --- |
| Ferramentas e conhecimentos aplicados | Documentação de engenharia, estratégia de QA por risco, critérios de aceite, matriz de testes e apresentação sanitizada de evidências. |
| Kauan Cardim (Haze) | Curadoria do case, seleção de competências, contextualização do problema e responsabilidade pela veracidade das afirmações. |
| IA como assistente de desenvolvimento | Assistência à estruturação e redação técnica do material. Exemplos e imagens sanitizados são demonstrações; não equivalem a execuções reais da aplicação. |

### Rastreabilidade técnica

- [`docs/EVIDENCE.md`](docs/EVIDENCE.md)
- [`docs/QA-STRATEGY.md`](docs/QA-STRATEGY.md)
- [`docs/TEST-MATRIX.md`](docs/TEST-MATRIX.md)

### Evidência e limites da avaliação

Repositório documental: exemplos e matriz não são uma suíte executada aqui. Não foi localizada execução GitHub Actions.

Esta revisão conferiu documentação, estrutura e configurações; não reexecutou o produto nem atribui percentual humano/IA, horas de trabalho ou domínio autônomo de todas as bibliotecas. Autoria por arquivo, prompts, modelos e versões usados em cada sessão histórica não estão integralmente registrados. Uso de uma ferramenta com assistência não equivale a certificação nela.

**IMPLEMENTADO** requer código identificável; **TESTADO** requer execução identificada; **APROVADO** e **HOMOLOGADO** exigem aceite humano explícito para o escopo correspondente. CI verde não substitui esses aceites.
