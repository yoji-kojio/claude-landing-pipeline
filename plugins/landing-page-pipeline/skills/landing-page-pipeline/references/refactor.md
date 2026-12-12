# Modo refatorar

Siga estes passos além das fases do SKILL.md. Uma refatoração falha de dois jeitos: mudando pouco (fica igual com outra cor) ou quebrando o que já funcionava (SEO, formulários, rastreamento). Estes passos evitam os dois.

## Fase 0, acrescente: linha de base

Antes de mudar qualquer arquivo:

1. **Capturas da versão atual** em 375px, 768px e 1440px, de cima a baixo da página, em `.landing-pipeline/before/`.
2. **Inventário do que precisa ser preservado**, registrado em `PIPELINE.md`:
   - URLs, rotas e âncoras (`#precos`, `#contato`) que podem ter links externos;
   - meta tags, título, Open Graph, dados estruturados, `canonical`, sitemap, redirecionamentos;
   - formulários e para onde enviam (endpoint, serviço, campos obrigatórios);
   - scripts de analytics, pixels, tags e eventos de conversão rastreados (nomes exatos);
   - integrações (chat, agendamento, pagamento, CMS);
   - ativos de marca (logo, cores e fontes oficiais, ilustrações próprias);
   - todo o conteúdo real: textos, depoimentos, números, logos de clientes. Esse é o material de prova, que na refatoração já existe e deve ser reaproveitado.
3. **Medições iniciais**, se houver ferramenta disponível: Lighthouse (desempenho, acessibilidade, SEO) e o tamanho do build.
4. Se o projeto usa git, confira que a árvore de trabalho está limpa. Se não estiver, avise o usuário antes de mexer, para as mudanças dele não se misturarem com as suas. Não crie branch nem commit sem o usuário pedir.

## Fase 1, acrescente: diagnóstico

Rode sobre a página **atual**, em subagentes paralelos e só leitura (mesmos prompts de [review-prompts.md](review-prompts.md)):

- `better-interface`
- `audit-ai-design-slop`
- conversão, pelo checklist da Parte A de `landing-page-design`

Junte tudo em `.landing-pipeline/diagnosis.md`: os 5 a 10 problemas de maior impacto, agrupados por causa.

O briefing da Fase 1 parte do conteúdo existente. Pergunte ao usuário só o que mudou no produto ou no objetivo da página.

## Fase 2, acrescente: reaproveitar antes de reescrever

Mantenha o texto que já funciona. Reescreva só o que o diagnóstico apontou (título vago, CTA fraco, objeção sem resposta, microcopy confuso). Em `copy.md`, marque cada bloco como `mantido`, `ajustado` ou `novo`.

## Fase 3, acrescente: escolher o escopo

Na mesma parada de aprovação, apresente o diagnóstico e recomende **um** dos três escopos:

| Escopo | O que muda | Quando recomendar |
|---|---|---|
| **Polimento** | Identidade visual e estrutura ficam. Corrige problemas, ajusta tipografia, espaçamento, contraste, animação e responsividade. | O visual atual é coerente e os problemas são de execução. |
| **Novo visual** | Estrutura e conteúdo ficam. Nova direção de arte (2 direções, como no modo criar). | Estrutura e texto convertem, mas o visual é genérico, datado ou incoerente com a marca. |
| **Reconstrução** | Estrutura, texto e visual novos, preservando o inventário da Fase 0. | O diagnóstico mostra problemas de estratégia: oferta confusa, seções erradas, sem prova. |

- **Polimento:** pule a criação de 2 direções. Mostre o diagnóstico e a lista do que será corrigido.
- **Novo visual e Reconstrução:** mostre as 2 direções. Se houver marca oficial, as duas devem respeitar logo, cores e fontes, variando composição, superfícies e efeitos.

## Fases 4 a 7, acrescente

- Preserve tudo do inventário: mesmas URLs e âncoras (ou redirecionamentos), mesmos endpoints de formulário, mesmos nomes de eventos de analytics, mesmas meta tags (melhoradas, nunca removidas sem motivo).
- Reaproveite componentes e tokens do projeto quando servirem. Não troque de stack nem de biblioteca sem necessidade.

## Fase 8, acrescente: antes e depois

1. Capturas da nova versão nas mesmas larguras de `before/`, em `.landing-pipeline/after/`.
2. Confira o inventário item por item e marque cada um como preservado. Teste o envio de cada formulário até o ponto em que não gere dado real (por exemplo, a validação e a requisição montada) e verifique se os eventos de analytics ainda disparam.
3. Se mediu na Fase 0, meça de novo e mostre a comparação.
4. No relatório, inclua a tabela antes/depois de cada problema do diagnóstico.
