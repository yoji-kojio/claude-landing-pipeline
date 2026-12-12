# Prompts dos revisores (Fase 6 e diagnóstico do modo refatorar)

Dispare cada revisor como subagente novo (tipo `general-purpose`), todos na mesma mensagem para rodarem em paralelo. Preencha os campos entre `<...>`. Cada subagente começa sem contexto, então o prompt precisa ser completo.

## Base comum (início de todo prompt)

```
Você é um revisor independente de uma landing page. Não participou da construção dela.

- Projeto: <caminho absoluto do projeto>
- Página rodando em: <URL do servidor de desenvolvimento>
- Produto e público: <2 linhas do brief.md>
- Ação principal da página: <ação>
- Direção de arte aprovada: <estilo base + efeitos + tese, do PIPELINE.md>

Regras:
1. NÃO edite nenhum arquivo do projeto. Seu trabalho é só relatar.
2. Inspecione a página renderizada no navegador, em 375px e 1440px no mínimo, com capturas de tela. Ler o código serve para localizar a causa, não para provar o achado.
3. Não reporte gosto pessoal. A direção de arte foi aprovada pelo usuário; reporte só o que falha dentro dela.
4. Cada achado precisa de: severidade, local (arquivo:linha ou seção da página), o que se vê, a correção proposta e o motivo.
5. Grave o relatório em <caminho>/.landing-pipeline/reviews/<nome>.md e termine sua resposta com o veredito numa linha.
6. As skills citadas abaixo podem aparecer na sua lista com o prefixo de um plugin (por exemplo `interfaces:better-interface`). Use a que tiver o mesmo nome sem o prefixo.
```

## Revisores

**interface** — acrescente:
```
Siga a skill `better-interface` (Skill tool) e o formato de review-format.md dela. Escopo: a página inteira, incluindo estados vazios, de carregamento, de erro e telas estreitas onde existirem. Veredito: Approve ou Block.
```

**slop** — acrescente:
```
Siga a skill `audit-ai-design-slop` (Skill tool). Avalie se o visual parece genérico de IA ou incoerente com a direção aprovada. Veredito: aprovado se não houver P0 nem P1.
```

**animation** — acrescente:
```
Leia <caminho do SKILL.md de review-animations, registrado no PIPELINE.md> e siga as instruções (ela não pode ser chamada pelo Skill tool). Avalie cada animação da página, incluindo prefers-reduced-motion. Veredito: aprovado se não houver problema bloqueante.
```

**accessibility** — acrescente:
```
Siga a skill `better-accessibility` (Skill tool), padrão WCAG 2.2 AA. Inclua navegação só por teclado, foco visível, nomes acessíveis, contraste, zoom de 200% e leitor de tela nos formulários. Veredito: aprovado se não houver HIGH.
```

**conversion** — acrescente:
```
Siga a Parte A da skill `landing-page-design` (Skill tool) como checklist. Verifique: título com resultado e público acima da dobra; um CTA principal claro, repetido nos pontos certos; prova perto do CTA; as 3 objeções do brief respondidas; uma única intenção por página; SEO na página (título, meta description, h1, hierarquia de títulos). Veredito: aprovado se a ação principal estiver clara acima da dobra e nenhuma objeção ficar sem resposta.
```

## Depois que os revisores voltarem

- Leia todos os relatórios e una achados repetidos (dois revisores apontando a mesma causa contam como um item).
- Se dois revisores discordarem, resolva pela tabela de precedência do SKILL.md.
- Registre em `PIPELINE.md` o veredito de cada um e a rodada.
