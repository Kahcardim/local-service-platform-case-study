# Incident → Regression Contract

## Contexto

Exemplo representativo e anonimizado para demonstrar raciocínio de QA. Os detalhes foram deliberadamente generalizados.

## Incidente

Após uma alteração de interface, uma ação essencial deixou de atender ao contrato aprovado em uma combinação específica de rota e viewport.

## Falha de processo identificada

A correção anterior existia apenas na implementação e na memória da equipe. Não havia uma barreira automatizada suficientemente específica para impedir a reincidência.

## Tratamento

### Requisito
A ação essencial deve permanecer presente, utilizável e ligada ao destino previsto em todas as rotas e viewports definidos na baseline.

### Critérios de aceite
- elemento presente;
- elemento perceptível ao usuário;
- interação disponível;
- destino coerente;
- comportamento preservado em mobile;
- ausência de bloqueio por sobreposição.

### Estratégia de teste

**Contrato rápido:** valida configuração/destino sem navegador.

**E2E:** abre a rota e executa a interação em viewport desktop.

**E2E mobile:** repete o contrato no viewport crítico.

**Pós-deploy:** confirma que a revisão realmente publicada preserva o comportamento.

## Resultado de engenharia

O incidente deixou de ser apenas um bug corrigido e passou a existir como um contrato permanente da baseline.

## Aprendizado

Uma regressão reincidente normalmente indica que o sistema de qualidade está protegendo a implementação atual, mas não o requisito. O teste deve representar o contrato de negócio/usuário que não pode desaparecer.
