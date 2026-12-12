# Landing Page Pipeline para Claude Code

Um plugin do Claude Code que cria uma landing page nova, ou refatora uma existente, de ponta a ponta. Você descreve o produto em uma ou duas frases e aprova uma direção visual; o pipeline faz o resto e só entrega o site depois de construído, revisado por revisores independentes, testado no navegador e corrigido.

## Instalação

Dentro do Claude Code (terminal ou aba Code do app):

```
/plugin marketplace add yoji-kojio/claude-landing-pipeline
/plugin install landing-page-pipeline@landing-pipeline
```

Ou pelo terminal:

```bash
claude plugin marketplace add yoji-kojio/claude-landing-pipeline
claude plugin install landing-page-pipeline@landing-pipeline
```

As skills das outras coleções (veja **Créditos**) são instaladas automaticamente como dependências. Reinicie a sessão depois de instalar.

## Uso

```
/landing-page-pipeline:landing-page-pipeline app de controle financeiro para freelancers
/landing-page-pipeline:landing-page-pipeline ./meu-site
```

Também funciona pedindo em linguagem natural: "cria uma landing page para..." ou "refatora a landing page deste projeto".

- **Criar:** quando você descreve um produto.
- **Refatorar:** quando você aponta para uma página existente, ou roda dentro do projeto dela.
- **Imersivo:** combina com os dois anteriores e só é ativado quando você pede, por exemplo: "/landing-page-pipeline:landing-page-pipeline site imersivo estilo Awwwards para um estúdio de arquitetura".

## Como funciona

| Fase | O que acontece | Skill responsável |
|---|---|---|
| 0. Preparação | Detecta o modo, a stack e o navegador de testes | — |
| 1. Briefing | Pergunta só o que falta, num único lote; define a estrutura | `landing-page-design` |
| 2. Texto | Escreve o texto real de todas as seções | `landing-page-design`, `better-writing` |
| 3. Direção de arte | Mostra o hero em 2 direções visuais e **pede sua aprovação** | estilo escolhido do catálogo |
| 4. Construção | Constrói a página inteira, responsiva e com SEO técnico | `web-design-engineer` |
| 5. Animação | Anima só o que tem propósito e corta o excesso | `animate`, `choreograph` |
| 6. Revisão | 5 revisores independentes em paralelo: interface, visual genérico de IA, animação, acessibilidade, conversão | `better-interface` e outros |
| 7. Estresse | Larguras de tela, dados extremos, layout shift, celular, desempenho | `viewport-audit`, `break-ui` e outros |
| 8. Correção | Corrige, revisa de novo (até 3 rodadas) e entrega o relatório | — |

Na refatoração, ele também tira capturas da versão atual, lista o que precisa ser preservado (URLs, SEO, formulários, analytics, integrações), propõe um escopo (polimento, novo visual ou reconstrução) e mostra o antes e depois no fim.

### Modo imersivo

Para sites cinematográficos guiados por movimento: narrativa por capítulos no scroll, transições autorais e, quando a ideia pede, um mundo 3D percorrido pela câmera. O que muda em relação ao modo padrão:

- **Direção de arte** conduzida pela `build-awwwards-quality-sites`, com um mapa da história e um registro de movimento: cada efeito precisa servir a um capítulo, e o que não estiver no registro não entra.
- **Renderizador** escolhido pela `scroll-world-storytelling`: DOM e tipografia (padrão), mundo Three.js ou vídeo controlado pelo scroll (só com vídeo fornecido por você).
- **Na aprovação**, além das capturas, você recebe um vídeo curto da animação de entrada da direção recomendada.
- **Sistema de movimento** com GSAP e um único motor de scroll suave (`cinematic-gsap-lenis-motion-system`), sobre uma página que já funciona completa sem animação.
- **Orçamento de desempenho** medido (tempo por quadro no celular com CPU desacelerada, carregamento, peso) e um **sexto revisor** só para desempenho e fallbacks (sem JavaScript, sem WebGL, movimento reduzido).

O teto de qualidade depende muito dos ativos: fotografia, vídeo e modelos 3D próprios fazem mais diferença aqui do que em qualquer outro modo. Sem eles, o pipeline aposta em tipografia, composição e cenas procedurais, e lista no relatório o que elevaria o resultado.

O andamento fica salvo em `.landing-pipeline/` dentro do projeto, para a sessão poder ser retomada.

O pipeline nunca inventa depoimentos, números ou logos de clientes; o que faltar fica marcado como `[PROVA: ...]` no relatório. Também não faz commit, push nem deploy sem você pedir.

## Créditos

Este plugin orquestra skills de outros autores. Elas **não são copiadas** para este repositório: o marketplace aponta para os repositórios originais, travados em um commit testado. Todas usam licença MIT.

| Plugin neste marketplace | Origem | Autor |
|---|---|---|
| `emil` | [emilkowalski/skills](https://github.com/emilkowalski/skills) | Emil Kowalski |
| `interfaces` | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | Jakub Krehel |
| `elaya-landing-page-design` | [elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills) (`landing-page-design`) | Elaya |
| `garden-web-design-engineer` | [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) (`web-design-engineer`) | ConardLi |
| `mengto-web-design`, `mengto-ui` | [MengTo/Skills](https://github.com/MengTo/Skills) (83 skills de estilo, efeito, auditoria e modo imersivo) | Meng To |

## Manutenção

Para atualizar uma dependência, troque o `sha` da entrada correspondente em [.claude-plugin/marketplace.json](.claude-plugin/marketplace.json), teste e publique. Antes de publicar, valide:

```bash
claude plugin validate .
```

Quem já instalou recebe a atualização com `/plugin marketplace update landing-pipeline`.

## Licença

MIT. Veja [LICENSE](LICENSE).
