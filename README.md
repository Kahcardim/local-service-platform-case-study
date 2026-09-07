# Local Service Platform — Case Study

Case técnico público de um produto digital real para aquisição local, atendimento e operação de serviços.

> A implementação de produção é proprietária e permanece em repositório privado. Este portfólio contém somente decisões, competências e resultados apresentados em alto nível.

## Visão rápida

| Dimensão | Trabalho demonstrado |
| --- | --- |
| Produto | Jornada de descoberta local até contato e solicitação de atendimento |
| Engenharia | Frontend componentizado, geração estática e integrações externas com fallback |
| Qualidade | Testes de unidade, contratos, navegador, acessibilidade e validação pós-publicação |
| Entrega | CI/CD com gates por risco, artefato aprovado e rollback documentado |
| Crescimento | SEO técnico e local orientado por dados de busca |
| Operação | Evolução de produto em produção sem interromper os canais de atendimento |

## Problema

Um negócio local precisava transformar buscas por serviços em contatos qualificados, mantendo carregamento rápido, boa experiência no celular, conteúdo indexável e operação simples.

O desafio técnico incluía integrações externas, regras de atendimento, privacidade, acessibilidade, SEO local e prevenção de regressões em um produto já publicado.

## Minha atuação

Atuei de ponta a ponta em:

- levantamento e consolidação de requisitos;
- arquitetura frontend e geração estática;
- UX responsiva e jornadas de conversão;
- testes funcionais, regressivos e de acessibilidade;
- SEO técnico e conteúdo por intenção de busca;
- automação de build, validação e publicação;
- análise de incidentes e criação de contratos contra reincidência;
- documentação de arquitetura, riscos e recovery.

## Decisões relevantes

### Arquitetura proporcional ao produto

A solução entrega HTML estático por rota e adiciona interatividade progressivamente. Isso favorece indexação, resiliência e baixo custo operacional sem exigir um servidor permanente.

### Qualidade orientada por risco

Falhas em dados do cliente, contato, agendamento e consentimento são tratadas como bloqueadoras. Rotas, conteúdo, responsividade e acessibilidade também fazem parte da decisão de release.

### Integrações com fallback

Serviços externos não podem eliminar o principal canal de atendimento. A interface preserva alternativas quando uma integração está indisponível.

### Correção que vira contrato

Defeitos encontrados em produção foram convertidos em testes e critérios de aceite. O objetivo não era apenas corrigir uma tela, mas impedir a reincidência.

## Evidências apresentáveis

O projeto possui evidências versionadas de:

- múltiplas rotas públicas validadas com e sem JavaScript;
- testes automatizados em navegador e acessibilidade;
- auditorias de desempenho mobile e desktop;
- verificação da revisão efetivamente publicada;
- validação somente de leitura de integração externa;
- contratos de conteúdo e SEO;
- processo de rollback sem reescrever o histórico principal.

Os números exatos, dados operacionais, código, relatórios privados e configuração das integrações permanecem no repositório de produção.

## Competências

`React` · `JavaScript` · `Vite` · `HTML/CSS` · `Playwright` · `axe-core` · `Lighthouse` · `GitHub Actions` · `GitHub Pages` · `SEO técnico` · `Acessibilidade` · `CI/CD` · `QA baseado em risco`

## O que eu defenderia em uma entrevista

- Por que geração estática foi mais adequada que SSR para este produto.
- Como separar teste local de validação de um serviço realmente implantado.
- Como publicar exatamente o artefato aprovado pela pipeline.
- Como transformar bugs de produção em contratos automatizados.
- Como equilibrar SEO, conversão, acessibilidade e manutenção.
- Como reduzir exposição de dados e manter fallbacks operacionais.

## Limites deste repositório

Este repositório não contém:

- código-fonte de produção;
- histórico do projeto privado;
- credenciais ou identificadores externos;
- regras internas detalhadas;
- automações operacionais;
- dados de clientes;
- relatórios privados ou estratégia competitiva;
- ativos proprietários da marca.

Copyright © 2026 Kauan Cardim. Todos os direitos reservados. A ausência de uma licença de código aberto significa que nenhuma permissão de cópia, modificação ou distribuição é concedida.
