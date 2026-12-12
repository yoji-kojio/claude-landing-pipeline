# Modo imersivo

Para sites guiados por movimento, no nível das galerias de design premiadas: scroll cinematográfico, narrativa por capítulos, cenas 3D, transições autorais. Este arquivo **substitui** partes das Fases 1, 3, 5, 6 e 7 do SKILL.md; o que não for citado aqui continua valendo.

O modo imersivo combina com os dois modos de trabalho: criar ou refatorar.

## Quando ativar

- O usuário pede explicitamente: "estilo Awwwards", "imersivo", "cinematográfico", "storytelling", "experiência", "3D", "scroll animado", "site de premiação" ou equivalente.
- **Sem pedido explícito, nunca ative sozinho.** Se o produto for portfólio, estúdio, agência, lançamento, evento ou marca de luxo, você pode oferecer uma das duas direções da Fase 3 como imersiva, deixando claro o custo (mais tempo de construção, mais peso, mais risco no celular).

## O que muda na filosofia

No modo padrão, contenção significa **poucos efeitos**. No modo imersivo, significa **um único sistema de movimento coerente**, em que cada efeito serve a um momento da história. O inimigo deixa de ser "efeito demais" e passa a ser **efeito sem função na narrativa**, sistemas que se misturam e desempenho que quebra a experiência.

Nunca descreva o resultado como premiado ou "nível Awwwards". Esse é um padrão de qualidade, não uma promessa.

## Precedência no modo imersivo

| Assunto | Quem decide |
|---|---|
| Direção de arte, hero, sistema de ativos, barra de qualidade | `build-awwwards-quality-sites` |
| Qual renderizador usar (DOM, Three.js ou vídeo) | `scroll-world-storytelling` |
| Sistema de movimento DOM (GSAP + scroll suave, textos, parallax, seções fixas, cursor) | `cinematic-gsap-lenis-motion-system` |
| Estrutura narrativa da página (preloader, capítulos, pilhas fixas, rodapé) | `cinematic-scroll-storytelling` |
| Mundo 3D percorrido pelo scroll | `build-threejs-scroll-worlds` |
| Uma cena 3D isolada, sem percurso | `threejs` |
| Decisões de WebGL numa página de conversão | `webgl-landing-steering` |
| Curvas, duração e interrupção das microinterações | `animate`, `choreograph` (continuam valendo) |
| Acessibilidade e pedido explícito do usuário | continuam acima de tudo |

## Fase 1, acrescente: história, ativos e orçamento

Pergunte no mesmo lote do briefing, só o que faltar:

- **Ativos disponíveis:** fotografia própria, vídeo, modelos 3D, ilustrações, identidade de marca. Este é o fator que mais define o teto de qualidade.
- **Dispositivos-alvo:** a experiência precisa ser completa no celular ou pode ser simplificada lá?
- **Interação além do scroll:** cursor, arrastar, clicar em objetos?

Acrescente ao `brief.md`:

- **Mapa da história:** os capítulos em ordem; para cada um, o que o visitante deve entender e sentir, e o que acontece visualmente. A página continua tendo uma ação principal: o mapa precisa levar até ela.
- **Renderizador**, pela tabela da `scroll-world-storytelling`:
  - **DOM e tipografia** (padrão): narrativa com texto, imagens e vídeo, usando `cinematic-scroll-storytelling` + `cinematic-gsap-lenis-motion-system`. Leve, acessível, funciona em qualquer aparelho.
  - **Mundo Three.js:** quando a metáfora central é espacial (objeto, planeta, mapa, sistema), usando `build-threejs-scroll-worlds`.
  - **Vídeo controlado pelo scroll:** só se o usuário fornecer o vídeo, usando `scroll-scrubbed-visual-sequence`. Não gere nem simule um vídeo para fingir que é filmagem.

### Ativos honestos

- Siga a seção 2 da `build-awwwards-quality-sites`: fotos reais para pessoas, logos reais só em contexto verdadeiro, nada de ilustração desenhada à mão em SVG fingindo ser arte.
- **Sem ativos do usuário e sem ferramenta de geração de imagem**, prefira o que o código faz bem: tipografia expressiva, composição, cenas 3D procedurais, shaders, texturas geradas por código. Registre no relatório final quais ativos elevariam o resultado.
- Nunca use imagens de terceiros sem licença clara.

## Fase 3, substitua: direção de arte imersiva

1. Escreva para cada direção o documento curto da seção 1 da `build-awwwards-quality-sites`: tese visual, ativo focal do hero, hierarquia tipográfica, cores, sequência de seções, **narrativa de movimento**, motor de scroll suave e decisão sobre Three.js.
2. Monte o **registro de movimento** (vai para o `PIPELINE.md`): uma tabela com cada efeito, o capítulo em que aparece, a função dele na história e o fallback com movimento reduzido. Efeito que não está no registro não entra no site.
3. Defina os **tokens de movimento**: durações, curvas e escalonamento, a partir das bases da `cinematic-gsap-lenis-motion-system`.
4. Construa o hero das duas direções como no modo padrão. Para a direção recomendada, construa também a **animação de entrada do hero e o primeiro capítulo de scroll**, e grave um vídeo curto (Playwright `recordVideo` ou a gravação do navegador disponível), para o usuário avaliar o movimento, não só a imagem parada.
5. Na aprovação, mostre: capturas das duas direções, o vídeo da recomendada, o mapa da história e o registro de movimento.

## Fase 4, acrescente: a página estática vem primeiro

1. Construa a página **completa e semântica sem nenhuma animação**: todo o conteúdo visível, navegável e utilizável sem JavaScript. Esse é o estado final das animações e o fallback de movimento reduzido.
2. Só então adicione o sistema de movimento por cima, na Fase 5.
3. Pôster estático para cada cena WebGL ou vídeo, mostrado de imediato e quando o WebGL falhar.

## Fase 5, substitua: sistema de movimento

- **Responsáveis:** `cinematic-gsap-lenis-motion-system` (DOM) e, se o renderizador for 3D, `build-threejs-scroll-worlds`.
- **Apoio:** `animate` e `choreograph` para microinterações e para revisar curvas e ordem; `gsap`, `masked-reveal`, `staggered-word-reveal`, `horizontal-scroll-scenes` e afins para efeitos do registro.

Regras:

1. Implemente na ordem de inicialização da `cinematic-gsap-lenis-motion-system`.
2. **Um único motor de scroll suave** (Lenis por padrão), integrado ao ScrollTrigger. Nunca dois.
3. **Uma única camada espacial** (um canvas WebGL com uma responsabilidade clara), se houver.
4. Nenhuma propriedade controlada por dois sistemas ao mesmo tempo.
5. Navegação, mensagem principal e CTA legíveis e clicáveis **antes** de a animação de entrada terminar.
6. Celular e ponteiro grosso: sem cursor personalizado, menos seções fixas, menor densidade de pixels no WebGL, composição pensada para tela vertical.
7. `prefers-reduced-motion`: sem scroll suave, sem timelines ligadas ao scroll, estados finais exibidos de imediato, pôsteres no lugar do WebGL.

**Não rode** `find-animation-opportunities` nem `remove-animations`. No lugar delas, faça a **auditoria do registro**: cada animação existente no código precisa estar no registro de movimento, com função e fallback. Animação órfã sai; efeito do registro que não foi implementado é implementado ou retirado do registro com o motivo.

## Orçamento de desempenho (vale para as Fases 4 a 8)

Comece com estes limites, da `build-threejs-scroll-worlds`, e meça no navegador:

| Item | Celular | Desktop |
|---|---:|---:|
| Densidade de pixels (DPR) máxima no WebGL | 1,25 a 1,5 | 1,5 a 2 |
| Triângulos visíveis | 150 mil a 300 mil | 500 mil a 1,2 milhão |
| Draw calls | 50 a 90 | 90 a 160 |
| Transferência inicial crítica | 3 a 6 MB | 5 a 10 MB |
| Tempo por quadro estável | ≤ 16,7 ms (aceitável até 25 ms) | ≤ 16,7 ms |

Além disso: maior conteúdo visível (LCP) em até 2,5 s com o pôster; nenhum layout shift causado pelas animações; renderização pausada fora da tela e com a aba oculta; todos os recursos liberados ao sair.

## Fase 6, acrescente: revisores ajustados e um sexto revisor

Use os acréscimos do modo imersivo em [review-prompts.md](review-prompts.md):

- **slop:** avalia se cada efeito serve à narrativa; efeito sem função é achado, quantidade de efeitos não é.
- **conversion:** mensagem e CTA compreensíveis em até 3 segundos e utilizáveis antes do fim da animação de entrada; a história leva à ação principal.
- **animation:** coerência com o registro e os tokens de movimento.
- **performance (novo):** orçamento, fallbacks e limpeza de recursos.

## Fase 7, acrescente: o percurso completo

Além dos testes do modo padrão:

1. **Percurso:** scroll do início ao fim e de volta, scroll rápido, recarregar no meio da página, redimensionar, trocar de aba e voltar. Nada pode pular, travar ou ficar num estado incompleto.
2. **Desempenho medido:** `animation-performance` é obrigatória, com medição em celular emulado e CPU desacelerada 4x. Registre o tempo por quadro de cada capítulo.
3. **Falhas:** sem JavaScript, com WebGL desativado e com movimento reduzido. Em todos os casos a página precisa continuar completa.
4. **Motor único:** confirme que só um motor de scroll suave foi instalado e inicializado.

## Fase 8, acrescente ao relatório

- renderizador escolhido e por quê;
- o registro de movimento final;
- medições de desempenho por capítulo, no celular emulado e no desktop;
- origem de cada ativo (fornecido, licenciado, procedural);
- quais ativos ou decisões elevariam o resultado (por exemplo, fotografia própria ou um modelo 3D do produto).
