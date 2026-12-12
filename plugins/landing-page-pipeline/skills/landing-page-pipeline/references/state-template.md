# Modelo do `.landing-pipeline/PIPELINE.md`

Copie para o projeto na Fase 0 e atualize ao fim de cada fase. Ao retomar uma sessão, leia este arquivo antes de qualquer outra coisa e continue da fase marcada como atual.

```markdown
# Landing page pipeline: <nome do produto>

- Modo: criar | refatorar (escopo: polimento | novo visual | reconstrução)
- Experiência: padrão | imersiva (renderizador: DOM | Three.js | vídeo)
- Fase atual: 0
- Projeto: <caminho>
- Stack: <stack>
- Servidor de desenvolvimento: <comando> → <URL>
- Navegador de validação: Claude in Chrome | agent-browser | Playwright (instalado por este pipeline? sim/não)

## Suposições
- <tudo que foi assumido sem confirmação do usuário>

## Brief
- Ação principal:
- Público:
- Oferta:
- Objeções: 1. 2. 3.
- Mapa de seções: <lista em ordem>

## Direção aprovada
- Estilo base:
- Efeitos:
- Paleta e tipografia:
- Tese visual:
- Data da aprovação e ajustes pedidos:

## Registro de movimento (só modo imersivo)
- Motor de scroll suave:
- Tokens de movimento (durações, curvas, escalonamento):

| Efeito | Capítulo | Função na história | Fallback com movimento reduzido | Implementado |
|---|---|---|---|---|
| | | | | |

## Desempenho medido (só modo imersivo)
| Capítulo | Quadro no celular (CPU 4x) | Quadro no desktop |
|---|---|---|
| | | |

## Inventário preservado (só refatorar)
- [ ] URLs e âncoras
- [ ] Meta tags e SEO
- [ ] Formulários e endpoints
- [ ] Analytics e eventos
- [ ] Integrações
- [ ] Ativos de marca

## Revisões
| Rodada | interface | slop | animation | accessibility | conversion | performance (imersivo) |
|---|---|---|---|---|---|---|
| 1 | | | | | | |

## Testes de estresse
| Teste | Achados | Corrigidos |
|---|---|---|
| viewport-audit | | |
| break-ui | | |
| fix-layout-shift | | |
| mobile-native | | |
| interrupt-ui / animation-performance | | |

## Pendências para o usuário
- [PROVA: ...]
```
