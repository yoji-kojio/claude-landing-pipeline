# Catálogo curto de estilos e efeitos (MengTo)

Use para escolher candidatas na Fase 3 sem abrir as 126 skills. Depois de escolher, leia o `SKILL.md` de cada candidata e só então construa.

**Regra:** 1 estilo base + até 2 efeitos de destaque. Uma estrutura de layout é opcional e não conta como efeito.

## Estilos base, por tipo de produto

**SaaS e produto digital, claro e confiável**
`product-proof-saas` (o produto real é a prova central), `orange-clean-paper-saas`, `clean-minimal-beige-light-mode`, `blue-cloudy-clean-modern`, `light-mode-paper-technical`

**Ferramentas para devs, IA, infraestrutura, tema escuro**
`tech-green-dark-mode-modern`, `dark-glass-clean-layout`, `blue-laser-clean-glass-layout`, `framed-tech-dark-border-gradient`, `mesh-gradient-dark-blue-clean`, `dark-blue-contrasting-clean`, `dither-laser-dark-mode`, `bright-green-tech-system-webgl`, `funky-purple-container-tech`, `technical-wireframe-info-layout`, `split-layout-technical`, `glass-dark-mode-clock`

**IA empresarial, automação, segurança**
`operational-enterprise-ai`

**Agência, estúdio, portfólio, editorial**
`editorial-tech`, `editorial-portfolio-chapters`, `agency-grid-layout-minimal`, `nested-container-clean-agency`, `documentary-brutalist-agency`, `image-first-grid-layout`

**Serviços locais com agendamento (salão, clínica, spa, hospitalidade)**
`editorial-service-booking`

**Clássico, luxo, finanças, cultura**
`neoclassical-ledger-ui`, `design-neoclassical-pages`, `book-serif-index`

**Tátil e premium (hardware, apps de produtividade)**
`skeuomorphic-ui`, `high-contrast-skeuomorphic-clean`

**Natureza, sustentabilidade, ilustrado**
`sylva-field-guide-layout`, `compose-a-woodland-landing-page`

## Estruturas de layout (opcional)

`framed-grid-layout`, `nested-container-frames`, `container-lines`, `corner-diagonals`, `align-diagonal-guides`

## Efeitos de destaque (no máximo 2)

**Texto:** `masked-reveal`, `staggered-word-reveal`, `scroll-scrubbed-word-reveal`

**Superfícies e bordas:** `progressive-blur`, `css-border-gradient`, `gradient-border-flashlight`, `beautiful-shadows`, `liquid-metal-border`, `glass-dark-ui`, `css-alpha-masking`, `beam-glow-states`

**Scroll e narrativa:** `gsap-scrolltrigger-storytelling`, `scroll-progress-timeline`, `scroll-scrubbed-visual-sequence`, `horizontal-scroll-scenes`, `marquee-loop`

**Fundos:** `atmosphere-background`, `background-grid-webgl`, `dither-background`, `webgl-laser`, `corner-lasers`, `vantajs`, `light-threejs-backgrounds`

**Objeto 3D no hero:** `webgl-3d-object`, `globe-gl`, `cobejs`, `globe-particles`

**Demonstração do produto:** `html-demo` (app animado em HTML, ótimo para SaaS), `painted-product-showcase`

## Detalhes que não contam como efeito

`company-logos`, `solar-duotone-bold`, `number-details`, `beautiful-shadows` (quando usado só como elevação discreta)

## Modo imersivo

No modo imersivo, a regra de "1 estilo + 2 efeitos" não vale. Use um estilo base (ou nenhum, se a direção vier inteira da `build-awwwards-quality-sites`) e um único sistema de movimento:

**Sistemas e direção**
`build-awwwards-quality-sites` (direção de arte e barra de qualidade), `scroll-world-storytelling` (escolha entre DOM, Three.js e vídeo), `cinematic-gsap-lenis-motion-system` (sistema de movimento DOM), `cinematic-scroll-storytelling` (estrutura narrativa), `build-threejs-scroll-worlds` (mundo 3D percorrido pelo scroll), `threejs` (cena 3D isolada), `webgl-landing-steering` (WebGL em página de conversão), `animation-systems` (princípios e padrões de movimento de produto)

**Efeitos que combinam com o sistema** (entram no registro de movimento, sem limite fixo, cada um com sua função na história)
`gsap-scrolltrigger-storytelling`, `horizontal-scroll-scenes`, `scroll-scrubbed-visual-sequence`, `scroll-scrubbed-word-reveal`, `masked-reveal`, `staggered-word-reveal`, `scroll-progress-timeline`, `light-threejs-backgrounds`, `webgl-3d-object`, `globe-particles`, `atmosphere-background`

**Estilos base que costumam funcionar bem**
`documentary-brutalist-agency`, `editorial-portfolio-chapters`, `editorial-tech`, `image-first-grid-layout`, `mesh-gradient-dark-blue-clean`, `technical-wireframe-info-layout`

## Cuidados

- Efeitos WebGL, 3D e de fundo animado custam desempenho e bateria. Use só quando reforçarem a tese visual, sempre com fallback estático e pausa fora da tela.
- Fuja de combinações em que o efeito disputa atenção com o CTA.
- Duas direções na Fase 3 devem ser **diferentes de verdade** (por exemplo, uma clara e uma escura, ou uma editorial e uma centrada no produto), não variações de cor da mesma ideia.
