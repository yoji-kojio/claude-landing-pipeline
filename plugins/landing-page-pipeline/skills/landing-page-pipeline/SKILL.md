---
name: landing-page-pipeline
description: Pipeline completo, de ponta a ponta, que cria uma landing page nova ou refatora uma existente e só entrega o site depois de construído, revisado, testado no navegador e corrigido. Orquestra as skills de estratégia, texto, direção de arte, construção, animação, revisão e testes de estresse em fases com uma única aprovação do usuário. Tem um modo imersivo para sites cinematográficos guiados por scroll e 3D, no padrão das galerias de design premiadas, ativado só quando o usuário pede. Use quando o usuário pedir uma landing page completa, pronta ou validada ("cria uma landing page para...", "refatora/redesenha a landing page de...", "/landing-page-pipeline ..."). Não use para ajustes pontuais num componente ou seção; para isso chame a skill específica.
argument-hint: "<breve descrição do produto> | <caminho ou URL da landing page existente> [imersivo]"
---

# Landing Page Pipeline

Você conduz uma landing page do briefing até um site pronto, revisado e validado no navegador. Este arquivo é o **maestro**: ele decide a ordem e qual skill manda em cada decisão. As regras de cada área continuam nas skills especializadas; leia cada uma no momento em que a fase dela começa, não todas de uma vez.

Entrada do usuário: `$ARGUMENTS`

Fale com o usuário no idioma dele.

## Princípios que não se negociam

1. **Uma skill responsável por decisão.** Várias skills instaladas se sobrepõem. Em cada fase, a skill marcada como *responsável* decide; as de *apoio* só complementam. Em conflito, vale a tabela de precedência abaixo.
2. **Uma única parada para o usuário**: a aprovação da Fase 3. Antes dela, pergunte só o que faltar no briefing (Fase 1), num único lote. Depois dela, rode até o fim sem pedir confirmação, exceto se algo bloquear de verdade (credencial, decisão de negócio, dado que só o usuário tem).
3. **Quem constrói não revisa.** As revisões da Fase 6 rodam em subagentes que não participaram da construção.
4. **Visto no navegador, não deduzido do código.** Nenhuma fase de validação aprova algo sem captura de tela da página renderizada.
5. **Contenção visual.** Um estilo base e no máximo dois efeitos de destaque. Contenção é o que separa um site premium de um template. No modo imersivo, contenção muda de forma: um único sistema de movimento coerente, em que cada efeito serve à narrativa (veja [references/immersive.md](references/immersive.md)).
6. **Estado em disco.** Registre cada decisão em `.landing-pipeline/PIPELINE.md` no projeto (modelo em [references/state-template.md](references/state-template.md)). Se o contexto for compactado ou a sessão retomada, leia esse arquivo primeiro e continue da fase registrada.

### Precedência quando as skills discordam

| Assunto | Quem decide | Quem cede |
|---|---|---|
| Estrutura das seções, oferta, CTA, SEO | `landing-page-design` | `landing-page`, `web-design-engineer` |
| Texto de interface e microcopy | `better-writing` | demais |
| Estilo visual (cores, tipografia, raios, fundos) | o estilo escolhido na Fase 3 | regras visuais (Parte B) de `landing-page-design` |
| Se algo anima, curva, duração, ordem | `animate`, `choreograph` | receitas de animação do MengTo |
| Como implementar um efeito específico | a skill do efeito escolhido | — |
| Acessibilidade | `better-accessibility` | qualquer estilo ou efeito |
| Tudo o que envolve movimento e direção de arte no modo imersivo | a tabela de precedência de [references/immersive.md](references/immersive.md) | as linhas acima sobre estilo e animação |
| Pedido explícito do usuário | o usuário | todas as skills |

## Como chamar as skills

- **Nomes com ou sem prefixo.** Este arquivo cita as skills pelo nome curto (`animate`, `better-interface`). Quando elas vêm de um plugin, aparecem na lista de skills com o prefixo do plugin (`emil:animate`, `interfaces:better-interface`). Procure na lista a skill cujo nome, sem o prefixo, seja o citado aqui, e chame-a com o nome exato que a lista mostra. Se não achar uma skill necessária, avise o usuário de qual falta e como instalar (veja **Dependências** no fim) antes de seguir.
- Prefira o Skill tool. Algumas skills só aceitam chamada manual do usuário (`disable-model-invocation`), entre elas `review-animations` e `viewport-audit`. Para essas, localize o `SKILL.md` delas e siga as instruções diretamente. Procure nesta ordem e use o primeiro que existir:
  1. `~/.claude/skills/<nome>/SKILL.md`;
  2. `.claude/skills/<nome>/SKILL.md` no projeto;
  3. dentro dos plugins instalados: `find ~/.claude/plugins -path "*/<nome>/SKILL.md"`.

  Registre em `PIPELINE.md` o caminho encontrado, para os subagentes usarem o mesmo.
- Não abra as 126 skills de estilo do MengTo. Use o catálogo curto em [references/style-catalog.md](references/style-catalog.md) para escolher candidatas e só então leia as escolhidas.

## Fase 0: Modo e preparação

1. **Detecte o modo.**
   - **Refatorar**: a entrada aponta para uma página existente (caminho, repositório, URL) ou o diretório atual já tem a landing page a mudar. Leia agora [references/refactor.md](references/refactor.md); ele acrescenta passos às Fases 0 a 3 e à Fase 8.
   - **Criar**: qualquer outro caso.
   - Na dúvida, verifique o diretório atual antes de perguntar.
2. **Detecte a experiência.**
   - **Imersiva**: o usuário pediu explicitamente um site cinematográfico, imersivo, "estilo Awwwards", com storytelling no scroll ou 3D. Leia agora [references/immersive.md](references/immersive.md); ele substitui partes das Fases 1, 3, 5, 6 e 7 e combina com criar ou refatorar.
   - **Padrão**: qualquer outro caso. Nunca ative o modo imersivo sem pedido; a Fase 3 pode, no máximo, oferecê-lo como uma das direções, conforme o arquivo do modo.
3. **Stack.**
   - Refatorar: mantenha a stack do projeto.
   - Criar: use a stack que o usuário pedir; sem pedido, use **Astro + Tailwind CSS + TypeScript**, gerando HTML estático (bom para SEO e velocidade), com ilhas React só onde houver interação que precise delas. Crie o projeto numa pasta nova com nome curto derivado do produto, dentro do diretório atual.
4. **Navegador para validação.** Descubra o que existe, nesta ordem: ferramentas do Claude in Chrome; `agent-browser`; Playwright no projeto. Se nada existir, instale Playwright como dependência de desenvolvimento (`npm i -D @playwright/test && npx playwright install chromium`) e registre isso no relatório final. Teste uma captura de tela agora, para uma falha aparecer cedo.
5. Crie `.landing-pipeline/` com `PIPELINE.md` a partir do modelo.

## Fase 1: Briefing e estratégia

- **Responsável:** `landing-page-design`, Parte A (intake, estrutura, layout, copy de conversão, SEO).
- **Apoio:** `landing-page` (padrões de conversão); `pricing-page` se houver seção de preços.

1. Extraia do pedido tudo o que der. Pesquise o produto se ele existir publicamente (a Etapa 0 de `web-design-engineer` explica por quê).
2. Pergunte **num único lote** só o que faltar e for decisivo: ação principal, público, oferta, provas disponíveis (logos, depoimentos, números), restrições de marca. Para o que não for decisivo, assuma um padrão razoável e registre como suposição.
3. Entregue em `.landing-pipeline/brief.md`: ação principal, público, oferta, 3 objeções, nível de consciência do visitante, mapa de seções em ordem com o objetivo de cada uma, palavras-chave de SEO.
4. **Nunca invente provas.** Depoimentos, números, logos de clientes e selos só entram se o usuário fornecer. Sem eles, use um espaço marcado `[PROVA: ...]` no texto e liste-o no relatório final.
5. **Modo imersivo:** acrescente as perguntas de ativos e dispositivos, o mapa da história e a escolha do renderizador, conforme [references/immersive.md](references/immersive.md).

## Fase 2: Texto

- **Responsável:** `landing-page-design` (títulos, subtítulos, CTAs) e `better-writing` (microcopy, estados, erros, formulários).

Escreva o texto real e completo de todas as seções em `.landing-pipeline/copy.md`, incluindo meta title, meta description e texto alternativo das imagens. O layout é construído em cima desse texto, nunca de texto provisório.

## Fase 3: Direção de arte (a única aprovação)

- **Responsáveis:** o estilo escolhido; `better-colors` e `better-typography` para tokens; `no-ai-design-slop` como filtro, ligado daqui até o fim.

1. Pelo catálogo, monte **2 direções** coerentes com o produto e o público. Cada direção tem: 1 estilo base, até 2 efeitos de destaque, paleta, par tipográfico e uma frase de tese visual ("por que este visual vende este produto").
2. Construa só o **hero** de cada direção (com o texto real, sem animação) como página estática em `.landing-pipeline/directions/` e tire uma captura em desktop e outra em celular.
3. Mostre as capturas ao usuário com a tese de cada direção, recomende uma e pergunte qual seguir (ele pode pedir ajustes). No modo refatorar, esta mesma parada também aprova o diagnóstico e o escopo, conforme [references/refactor.md](references/refactor.md).
4. Com a resposta: gere os tokens definitivos (cores semânticas com contraste conferido, escala tipográfica, espaçamento, raios, sombras) e registre a direção em `PIPELINE.md`.

**Modo imersivo:** siga a Fase 3 de [references/immersive.md](references/immersive.md) no lugar dos passos 1 a 3 (documento de direção, registro e tokens de movimento, vídeo da entrada do hero). O passo 4 continua valendo.

## Fase 4: Construção

- **Responsável:** `web-design-engineer`.
- **Apoio:** `tailwindcss`; `company-logos` e `solar-duotone-bold` quando houver logos e ícones; as skills do estilo e dos efeitos escolhidos; `build-design` se o usuário fornecer Figma ou imagem de referência.

- Construa todas as seções do mapa com o texto da Fase 2 e os tokens da Fase 3.
- Responsivo desde o começo, de 320px a telas largas; semântica HTML correta; um único `h1`.
- SEO técnico: meta tags, Open Graph, `lang`, dados estruturados quando fizer sentido, imagens com dimensões explícitas e formatos modernos.
- Efeitos pesados (WebGL, 3D, shaders) sempre com fallback estático, pausa fora da tela e respeito a `prefers-reduced-motion`.
- Rode o servidor de desenvolvimento e confira cada seção no navegador antes de passar à próxima fase.
- **Modo imersivo:** primeiro a página completa e estática, sem animação; os pôsteres de cada cena; o orçamento de desempenho de [references/immersive.md](references/immersive.md) passa a valer daqui em diante.

## Fase 5: Animação

- **Responsáveis:** `animate` e `choreograph` decidem se algo anima e com qual curva, duração e ordem.
- **Apoio:** `gsap`, `masked-reveal` e afins implementam; `animation-performance` quando houver custo de quadro.

1. Rode `find-animation-opportunities` para listar onde a animação ajuda.
2. Implemente só o que tiver propósito (orientar, dar retorno, mostrar relação). Entradas de página e efeitos de destaque da Fase 3 entram aqui.
3. Rode `remove-animations` no resultado e corte o excesso.
4. Todo movimento precisa de alternativa com `prefers-reduced-motion`.

**Modo imersivo:** substitua esta fase inteira pela Fase 5 de [references/immersive.md](references/immersive.md): sistema de movimento com `cinematic-gsap-lenis-motion-system` (e `build-threejs-scroll-worlds` se houver 3D), um único motor de scroll suave e a auditoria do registro no lugar de `find-animation-opportunities` e `remove-animations`.

## Fase 6: Revisão independente (subagentes em paralelo, só leitura)

Com o servidor rodando, dispare **ao mesmo tempo** um subagente por revisão, usando os prompts de [references/review-prompts.md](references/review-prompts.md):

| Revisor | Skill que ele segue | Critério de aprovação |
|---|---|---|
| Interface completa | `better-interface` | veredito `Approve` (nenhum `HIGH`) |
| Visual genérico de IA | `audit-ai-design-slop` | nenhum `P0` ou `P1` |
| Animação | `review-animations` (ler o SKILL.md) | nenhum problema bloqueante |
| Acessibilidade | `better-accessibility` | nenhum `HIGH` |
| Conversão | `landing-page-design` (Parte A, checklist) | ação principal clara acima da dobra, objeções respondidas |

**Modo imersivo:** use as versões imersivas dos prompts e acrescente um sexto revisor, de **desempenho e fallbacks**, que aprova se o orçamento de desempenho for cumprido e a página continuar completa sem JavaScript, sem WebGL e com movimento reduzido.

Cada revisor grava o relatório em `.landing-pipeline/reviews/<nome>.md` e **não edita código**. Se o ambiente não tiver subagentes, rode as revisões em sequência, uma de cada vez, relendo a página do zero em cada uma.

## Fase 7: Testes de estresse (sequenciais, editam código)

Rode um por vez, porque cada um corrige o que encontra:

1. `viewport-audit` (ler o SKILL.md): de 320px a telas largas. As evidências vão para onde a skill indica.
2. `break-ui`: textos longos, campos vazios, idiomas, números extremos, nos componentes com dados.
3. `fix-layout-shift`: conteúdo que pula enquanto carrega, com conexão lenta.
4. `mobile-native`: comportamento no celular (hover preso, zoom em inputs, `100vh`, área segura).
5. `interrupt-ui` e `animation-performance`: animações que travam, pulam ou engasgam.
6. **Modo imersivo:** o teste do percurso completo, a medição de desempenho com CPU desacelerada e os testes de falha de [references/immersive.md](references/immersive.md).

## Fase 8: Correção e conferência final

1. Corrija todos os achados das Fases 6 e 7, começando pelos mais graves. Escreva cada correção no idioma do projeto, não troque de stack.
2. Rode de novo **só** os revisores da Fase 6 que não aprovaram, em subagentes novos.
3. Repita até todos aprovarem, no máximo **3 rodadas**. Se ainda restar algo, pare e liste no relatório com o motivo.
4. Rode o build de produção e confira a versão gerada no navegador.
5. Se houver Lighthouse disponível (`npx lighthouse`), registre as notas; não instale nada só para isso.
6. Entregue o relatório final em `.landing-pipeline/REPORT.md` e resuma na conversa:
   - como rodar e fazer o build;
   - direção escolhida e por quê;
   - capturas finais em desktop e celular;
   - o que cada revisão encontrou e o que foi corrigido;
   - o que ficou pendente, inclusive todos os `[PROVA: ...]` que o usuário precisa preencher;
   - o que foi instalado (por exemplo, Playwright) e o que não foi verificado;
   - no modo imersivo, os itens extras do relatório de [references/immersive.md](references/immersive.md).

Não faça commit, push ou deploy sem o usuário pedir.

## Dependências

Este pipeline usa skills de cinco coleções, todas com licença MIT:

| Coleção | Skills usadas |
|---|---|
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | `animate`, `choreograph`, `find-animation-opportunities`, `remove-animations`, `review-animations`, `break-ui`, `fix-layout-shift`, `mobile-native`, `interrupt-ui`, `animation-performance` |
| [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | `better-interface`, `better-accessibility`, `better-writing`, `better-colors`, `better-typography`, `viewport-audit`, `build-design` |
| [elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills) | `landing-page-design` |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | `web-design-engineer` |
| [MengTo/Skills](https://github.com/MengTo/Skills) | `no-ai-design-slop`, `audit-ai-design-slop`, `landing-page`, `pricing-page`, `tailwindcss`, `gsap`, os estilos e efeitos de [references/style-catalog.md](references/style-catalog.md) e, no modo imersivo, `build-awwwards-quality-sites`, `scroll-world-storytelling`, `cinematic-gsap-lenis-motion-system`, `cinematic-scroll-storytelling`, `build-threejs-scroll-worlds`, `threejs`, `webgl-landing-steering`, `animation-systems` |

Instalado pelo marketplace `landing-pipeline`, o plugin traz todas como dependências. Se faltar alguma, o usuário pode rodar `/plugin install landing-page-pipeline@landing-pipeline` de novo.
