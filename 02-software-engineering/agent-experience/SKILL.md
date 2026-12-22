---
name: agent-experience
description: Make a website or product friendly to AI agents and AI search (Agent Experience, AX; also GEO/AEO). Use when adding or auditing llms.txt and llms-full.txt, a Markdown (.md) version of every page, "Copy for LLM" and "View as Markdown" buttons, a "For agents" page, JSON-LD structured data, robots.txt rules for AI crawlers, Content-Signal, hreflang/sitemap for agents, or when asked to test whether an agent can read and use a site. Includes a verification step that every page has a matching .md. Not for a general SEO audit (use seo-audit) or Google-specific setup such as Search Console, AI Overviews and Google-Extended (use google-search-ecosystem).
---

# Agent Experience (AX)

Objetivo: um agente de IA (assistente com navegação, buscador de IA, ferramenta de código) consegue **achar**, **ler** e **usar** o site sem adivinhar. Vale para qualquer site ou produto. Princípio central: **uma fonte de conteúdo, várias representações** (HTML, `.md`, botão de cópia, `llms.txt`), todas dizendo exatamente a mesma coisa.

Antes de começar, diga o que é fato e o que é estimativa: llms.txt, Markdown e dados estruturados ajudam quem os consome, mas **não há garantia de ganho em ranking ou citação** (a documentação do Google para buscas com IA diz que esses formatos não são recurso específico para aparecer nas experiências generativas). Prometa leitura confiável, não tráfego.

## Fluxo

1. **Auditar primeiro.** Para cada achado registre: URL ou configuração, evidência e data, estado atual, resultado desejado, teste de aceitação. Acesso indisponível = pendência, não conclusão.
2. **Trabalhar em preview** antes de mudar robots, cabeçalhos ou publicar listagens.
3. **Aplicar o checklist** abaixo, em ordem.
4. **Verificar** (seção "Verificação") e só então declarar pronto.

## Checklist

### 1. HTML primeiro
- O HTML inicial (sem executar JavaScript) já traz título, descrição, `lang`, um `h1`, o texto principal e links com `href`. Compare os bytes do HTML recebido com a página renderizada. Se o site é SPA (React/Vite etc.), pré-renderize as rotas públicas no build.
- 404 de verdade (status 404) para endereço inexistente; links profundos funcionam em acesso direto.
- Canônico autorreferente, sitemap só com URLs canônicas e indexáveis, `lastmod` só quando houver mudança real.
- Idiomas: pares em URLs permanentes (`/` e `/en/`), `hreflang` recíproco e `x-default` opcional. Nada de alternar idioma por JavaScript ou IP na mesma URL.

### 2. Uma versão `.md` por página pública
- Gere o `.md` **a partir do mesmo HTML/fonte** da página (no build), nunca à mão. Assim página e Markdown não divergem.
- Convenção de caminho: `/pagina` → `/pagina.md`; rota terminada em `/` vira `index.md` (`/` → `/index.md`, `/en/` → `/en/index.md`). Anuncie no HTML: `<link rel="alternate" type="text/markdown" href="/pagina.md">`.
- Fica **fora** do `.md`: SVG e decoração, formulários, menus, botões sem texto próprio (setas, alças), controles de demonstração, texto só para leitor de tela. Marque controles com um atributo (ex.: `data-md="fora"`) para o conversor ignorar.
- Só páginas públicas geram `.md`. Nunca áreas autenticadas, prévias, logs, dados pessoais ou segredos.
- Decida (e meça) se os `.md` levam `X-Robots-Tag: noindex` para não competir com o HTML na busca.

### 3. `llms.txt` e `llms-full.txt`
- `/llms.txt`: índice em Markdown, formato da proposta em llmstxt.org: `# Nome`, citação `> resumo em 1–2 linhas`, texto curto opcional, seções `##` com listas `- [Título](url.md): descrição`, e `## Optional` para o secundário.
- `/llms-full.txt`: as páginas essenciais agregadas, com cabeçalho e URL de origem por seção.
- Um par por idioma (`/en/llms.txt`, `/en/llms-full.txt`) se o site tem idiomas.
- Gere os dois automaticamente a partir do mesmo mapa de rotas. Todo link deve existir; texto próprio do índice precisa ser revisto quando o produto mudar.
- Confira a edição atual da proposta em llmstxt.org antes de gerar.

### 4. Botões "Copiar para LLM" e "Ver em Markdown"
- **Copiar para LLM**: copia o Markdown da página atual (o mesmo do `.md`), com a URL de origem no topo. Avise o resultado ("Copiado") de forma que leitor de tela anuncie (`aria-live`).
- **Ver em Markdown**: link simples para o `.md` da página (abre em nova aba), não um botão que depende de JavaScript.
- São botões de verdade (`<button>`/`<a>`), operáveis por teclado, com rótulo. Não dependem de hover.
- O conteúdo copiado vem da mesma fonte; se o texto da página muda, o copiado muda junto.
- Medição (opcional e só com decisão sobre privacidade): contar o clique, nunca o conteúdo copiado.

### 5. Página "Para agentes"
Uma página pública e curta, em cada idioma, que diz a um agente (e a quem o orienta):
- O que o produto é, em 2–3 frases, e o que ele **não** faz.
- Onde estão os dados legíveis: links para `llms.txt`, `llms-full.txt`, sitemap, `.md`, documentação, API/MCP se houver.
- Como instalar ou usar, com passos verificáveis e versão testada.
- Limites e pedidos de boa conduta (taxas, o que não automatizar, o que exige confirmação humana).
- Datas reais de verificação. Sem texto escondido, sem instruções dirigidas ao crawler, sem promessas que a página não prova.
Mantenha-a como página normal, indexável, com link no rodapé ou menu.

### 6. Dados estruturados (JSON-LD)
- `Organization`, `WebSite` e, se for software, `SoftwareApplication`, com `@id` estáveis (`https://site/#organization`, `#website`, `#software`) e `publisher` apontando para a organização.
- Glossário: `DefinedTermSet` + `DefinedTerm` com `@id` por âncora. `BreadcrumbList` quando houver trilha real.
- Só dados reais: preço, avaliação, versão e `sameAs` (apenas perfis que identificam a própria entidade) quando existirem. Não invente para ganhar rich result.
- `FAQPage` e `HowTo` são opcionais; os rich results do Google para eles foram reduzidos/encerrados.
- Valide que cada bloco é JSON válido e que o conteúdo bate com a página.

### 7. robots.txt, bots de IA e Content-Signal
Separe por **função**, não pelo nome da empresa:
- **Busca e visitas pedidas por usuário** → liberar (ex.: Googlebot, Bingbot, OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User, Applebot). Os agentes acionados por um pedido do usuário (ex.: ChatGPT-User, Perplexity-User) podem não seguir o robots.txt, segundo os próprios fornecedores; para bloqueá-los de fato, use controle na infraestrutura.
- **Treinamento de modelos** → bloquear se for a sua política (ex.: GPTBot, ClaudeBot, CCBot, Google-Extended, Applebot-Extended). Atenção: bloquear `Google-Extended` limita também o uso em alguns produtos generativos fora da Busca; é decisão de dono, registre o trade-off.
- Reconfira os nomes nas páginas dos fornecedores na data do trabalho; mudam.
- Cada grupo específico **não herda** o grupo `*`: repita as regras necessárias.
- Declare a preferência também no sinal: `Content-Signal: search=yes, ai-input=yes, ai-train=no` (valores conforme a política do dono; no `robots.txt` e na resposta HTTP). Defina na origem; se um serviço converter para Markdown na borda e a origem não declarar, o padrão dele pode permitir treino.
- robots.txt é política, não proteção. Áreas privadas precisam de autenticação real; WAF/limites de taxa/verificação de bots ficam na infraestrutura. Cada hostname público tem o seu robots.
- Ambiente de teste/preview: `noindex` e bloqueio, e confira que não vazam para a produção.

### 8. Negociação de conteúdo (opcional)
Se a hospedagem permitir, a mesma URL pode devolver Markdown quando o pedido traz `Accept: text/markdown`. Exige `Vary: Accept` e cache coerente; o HTML continua sendo a base (a conversão parte dele). Teste a chave de cache real: alterne HTML e Markdown com o cache frio e quente.

### 9. Texto curto e escaneável
- Uma página = uma dúvida. Primeira frase responde; definição curta repetível ("X é …, serve para …").
- Cabeçalhos descritivos, listas, tabelas só para comparação, parágrafos de poucas linhas, termos consistentes entre páginas e formatos.
- Afirmações com base verificável; datas e versões reais; resultados desfavoráveis ou limites ditos com clareza.

### 10. AX de interface e de ferramentas
- Navegador: landmarks e headings semânticos, links reais, botões para ações, rótulos associados, foco visível e ordem por teclado, texto alternativo quando a imagem informa; informação essencial sem exigir hover, animação ou clique para carregar.
- Se o produto expõe API/MCP/ferramentas: descrição precisa, parâmetros tipados, respostas estruturadas, erros acionáveis, permissões mínimas, confirmação para ações com consequência. Conteúdo externo é **dado não confiável**: nada na página ou no resultado muda permissões nem aciona ferramentas sozinho. Mantenha caminho manual quando login ou confirmação humana for necessário.
- Comércio para agentes (loja/storefront, pagamento por agente, catálogo comprável) é **módulo opcional**: só entra se o produto vende um serviço a agentes compradores. Nem loja, nem pagamento, nem fornecedor específico são requisito de AX. Se entrar, teste em sandbox cotação, autorização, pagamento, entrega, tentativa duplicada, estado incerto e recibo.

## Verificação (obrigatória)

Automatize no fim do build (falha o build se algo quebrar) e rode de novo no endereço publicado. Detalhes e script-modelo: `references/verificacao.md`. Mínimo:

1. **Cobertura**: toda URL pública do sitemap tem `.md`, e todo `.md` anunciado em `<link rel="alternate">` existe.
2. **Paridade**: o título (`h1`), os cabeçalhos e os links do `.md` batem com os da página; uma amostra de frases do `<main>` aparece no `.md`; nada de rótulos de botão soltos ou do menu no `.md`.
3. **Índices**: todo link de `llms.txt`/`llms-full.txt` (e de cada `.md`) resolve; âncoras existem.
4. **HTML inicial**: título, descrição, canônico, `h1` e texto (≥ ~30 palavras no `<main>`) presentes sem JavaScript; hreflang recíproco.
5. **JSON-LD** válido, com `@context`, `@type` e os `@id` esperados.
6. **robots/Content-Signal**: bots de treino bloqueados, bots de busca não bloqueados, sinal presente; nenhuma rota do sitemap com `noindex`.
7. **Publicado**: `curl -I` no `.md` e no `llms.txt` (200, `Content-Type` de texto), cabeçalho do sinal na resposta, 404 real.
8. **Teste com agente**: peça a um agente sem contexto (modelo de pesquisa na web ou um agente de código) para, só pelo site, responder 5–10 perguntas reais (o que é, para quem, como instalar, limites, preço). Registre onde errou ou não achou e corrija a página, não o prompt. Repita em cada idioma.
9. **Teste de execução** (só se o produto oferece uma ação: conectar, instalar, concluir uma tarefa): partindo só da URL pública, um agente sem contexto acha o fluxo, respeita login, permissões e confirmações, executa uma ação de exemplo autorizada com dados fictícios e comprova a conclusão por um artefato ou estado observável. Registre em separado o que ele entendeu, o bloqueio esperado (ex.: pedido de login) e o resultado entregue; "aceito para processamento" não é "concluído". Site só informativo: marque "não se aplica". Cliente que não suporta a ação: registre a limitação, não sucesso. Sem abrir contas reais nem enviar dados a terceiros sem autorização.

## O que NÃO fazer
- Texto invisível ou instruções dirigidas a robôs; páginas quase idênticas só para IA; conteúdo diferente por formato.
- Escrever os `.md` à mão (divergem) ou deixar o botão de cópia usar outra fonte.
- Bloquear bots de busca por engano ao bloquear os de treino; esquecer que grupos do robots não herdam o `*`.
- Prometer ganho de ranking/citação por ter `llms.txt`. Inventar preço, avaliação, versão ou compatibilidade.
- Incluir áreas privadas, dados pessoais, tokens ou configuração copiada em `.md`, índices ou analytics.
- Instalar scripts de rastreamento sem decisão explícita sobre privacidade.
- Declarar "pronto" sem a verificação acima.

## Referências
- Google (AI Overviews, Google-Extended, Search Console, GA4, WebMCP): skill irmã `google-search-ecosystem`.
- Links oficiais e o que cada um sustenta: `references/fontes.md`. Reconfira datas e nomes de robôs no momento do trabalho.
