# Evidências visuais sanitizadas

Este material demonstra **como** resultados foram inspecionados e apresentados no projeto real sem publicar dados privados. As imagens abaixo são reproduções sanitizadas e exemplos representativos — não screenshots literais da produção.

## 1. Relatório de regressão

![Relatório sanitizado de regressão](../assets/test-report-sample.svg)

O que esta evidência demonstra:

- suíte organizada por risco;
- separação entre P0, P1 e P2;
- uso de automação de navegador para contratos críticos;
- decisão de release baseada em falhas relevantes, não em contagem bruta de testes.

## 2. Pipeline CI/CD

![Pipeline sanitizado](../assets/pipeline-evidence.svg)

O fluxo público foi reduzido a estágios genéricos. O pipeline real contém detalhes adicionais mantidos no repositório privado.

Pontos que eu defenderia em entrevista:

- validações rápidas executam antes das mais caras;
- regressões críticas bloqueiam o release;
- o artefato aprovado é o mesmo que segue para publicação;
- produção é revalidada após deploy;
- auditoria de performance não substitui teste funcional.

## 3. Auditoria de qualidade/performance

![Auditoria sanitizada](../assets/lighthouse-sample.svg)

A imagem representa o formato de acompanhamento utilizado. Os números são **ilustrativos e explicitamente não correspondem a métricas privadas reais**.

A experiência demonstrada aqui é o uso do Lighthouse como uma das fontes de evidência para:

- performance;
- acessibilidade;
- boas práticas;
- SEO técnico.

## 4. Da falha ao contrato

```mermaid
flowchart LR
    B[Bug observado] --> R[Regra afetada]
    R --> A[Critério de aceite]
    A --> T[Teste regressivo]
    T --> G[Gate de release]
    G --> P[Validação pós-deploy]
```

O objetivo é reduzir dependência de memória humana e impedir reincidência de requisitos já aprovados.

## O que foi deliberadamente omitido

- nomes de clientes e marcas;
- domínio e endpoints;
- IDs de integrações;
- regras comerciais específicas;
- credenciais;
- relatórios reais completos;
- métricas operacionais exatas;
- código-fonte de produção.
