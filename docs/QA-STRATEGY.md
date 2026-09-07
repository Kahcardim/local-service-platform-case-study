# QA Strategy — Public Sample

Este documento é uma amostra sanitizada da abordagem de qualidade usada em um produto real. Casos, IDs e exemplos foram generalizados para não expor a implementação privada.

## Objetivo

Reduzir risco de regressão em jornadas críticas sem transformar a suíte em uma coleção lenta e redundante de testes.

## Modelo

### 1. Baseline
Um requisito aprovado passa a integrar a baseline. Alterações futuras complementam essa baseline; não a substituem silenciosamente.

### 2. Risco
Cada contrato é avaliado pelo impacto de falha e pela probabilidade de regressão. Dados, conversão, contato, consentimento e publicação correta recebem prioridade superior a detalhes cosméticos.

### 3. Pirâmide pragmática
- testes rápidos para regras isoladas;
- contratos estáticos para conteúdo e configuração;
- E2E para jornadas que precisam do navegador;
- acessibilidade automatizada + navegação real;
- smoke pós-deploy para distinguir build aprovado de produção saudável;
- exploração manual para cenários novos e percepção visual.

### 4. Regra contra reincidência
Quando um bug viola uma regra já aprovada, a correção não encerra o trabalho. A equipe avalia qual teste ou contrato impediria a mesma classe de falha no futuro.

## Definition of Done sanitizada

Uma mudança de alto risco só é candidata a release quando:

- critérios de aceite estão verificáveis;
- testes afetados passam;
- contratos P0/P1 permanecem íntegros;
- build reproduzível é gerado;
- fluxo crítico funciona em desktop e mobile quando aplicável;
- acessibilidade não apresenta regressão bloqueadora;
- metadata/indexabilidade permanecem coerentes quando a mudança toca SEO;
- a revisão publicada é validada após deploy.

## Anti-padrões evitados

- duplicar testes sem aumentar cobertura de risco;
- usar E2E para tudo;
- considerar build local como evidência de produção;
- alterar requisito aprovado por interpretação implícita;
- aceitar teste verde que valida o comportamento errado;
- usar Lighthouse como substituto de teste funcional;
- tratar quantidade de casos como métrica principal de qualidade.

## Ferramentas demonstradas

Playwright · axe-core · Lighthouse · Node test runner · GitHub Actions · Git
