# Test Matrix — Sanitized Sample

Amostra de modelagem. Não corresponde a endpoints, dados ou regras comerciais publicados do produto privado.

| ID | Cenário | Risco | Tipo | Resultado esperado |
| --- | --- | --- | --- | --- |
| REG-001 | ação principal disponível | P0 | E2E | visível, acionável e destino válido |
| REG-002 | envio sem obrigatório | P0 | Negativo/E2E | envio bloqueado e erro compreensível |
| REG-003 | destino de contato | P0 | Contrato | configuração corresponde à baseline |
| REG-004 | revisão publicada | P0 | Pós-deploy | produção corresponde ao artefato aprovado |
| REG-005 | fallback de integração | P1 | E2E | jornada alternativa continua disponível |
| REG-006 | navegação por teclado | P1 | A11y/E2E | fluxo essencial operável sem mouse |
| REG-007 | página estratégica | P1 | SEO/estático | title, canonical e conteúdo obrigatório válidos |
| REG-008 | viewport mobile | P1 | Responsivo/E2E | ação crítica sem sobreposição ou corte |
| REG-009 | rota inexistente | P2 | Negativo | comportamento de erro previsível |
| REG-010 | preferência de movimento reduzido | P2 | A11y | animações respeitam preferência quando aplicável |

## Heurística de priorização

**P0:** falha pode interromper conversão, enviar dado incorreto, publicar revisão errada ou violar contrato crítico.

**P1:** degrada jornada importante, acessibilidade, SEO ou comportamento mobile.

**P2:** impacto limitado, mas ainda relevante para robustez e experiência.

## Por que esta matriz é pequena?

Porque este repositório demonstra método, não volume. A suíte real permanece privada. Uma matriz de portfólio deve permitir que um entrevistador questione decisões de cobertura, risco e automação sem expor o negócio que originou o aprendizado.
