---
name: google-search-ecosystem
description: Audit and set up a site for the Google ecosystem in the AI-search era - Google Search, AI Overviews, AI Mode, Gemini, Discover. Use for deciding the Google-Extended robots token, checking indexability and snippet eligibility, JavaScript/SSG rendering, hreflang and sitemap, structured data (Organization, SoftwareApplication, DefinedTermSet), Search Console baseline (URL Inspection, generative AI performance reports), GA4 acquisition and event tracking for AI referrals, discovery test prompts, and the experimental Chrome WebMCP pilot. Not for general keyword research or content strategy (use seo-audit), local business profiles (google-business-local-seo), client reporting (marketing-measurement) or building llms.txt/.md versions (agent-experience).
---

# Google Search ecosystem (AI-era)

Objetivo: o Googlebot acessa as páginas públicas, as versões por idioma são elegíveis a indexação e snippet, AI Overviews e AI Mode podem usar os links, a política de treino é a desejada, e Search Console + GA4 medem o resultado. Genérica: serve a qualquer site.

Regras de postura: **auditar antes de mudar**; marcar "a verificar" o que não tem evidência; registrar data e fonte de cada achado; elegibilidade, citação, clique e instalação são resultados diferentes (denominadores próprios). Os recursos e relatórios do Google mudam: reconfira a documentação oficial no dia (veja `references/fontes.md`).

## 1. Superfícies e controles

| Superfície | Como se controla | Política de partida |
| --- | --- | --- |
| Google Search | Googlebot, indexação, canônico | Permitir páginas públicas |
| AI Overviews / AI Mode | Mesma infraestrutura do Search; a página precisa estar **indexada e apta a snippet**; há opção de participação no Search Console | Manter elegível |
| Discover generativo | Mesma configuração de participação; relatório próprio | Como no Search |
| App Gemini e serviços generativos fora do Search | Token `Google-Extended` (grounding e treino de modelos de base) | Decisão do dono (abaixo) |
| Gemini API com grounding no Google Search | Recurso de desenvolvimento, doc própria | Só se houver caso de uso |

**Google-Extended** é só um token no `robots.txt` (sem robô HTTP próprio). Bloqueá-lo restringe treino e o grounding de alguns produtos fora da Busca, inclusive o app Gemini; **não** afeta indexação nem ranking em Search, AI Overviews ou AI Mode. Uma menção no Gemini ainda pode vir de outras fontes. Registre o trade-off e quem decidiu. O Google anunciou (30/10/2026) a intenção de suportar um sinal compartilhado de treino em 2027; só reveja depois de confirmar implementação e alcance.

```text
User-agent: Google-Extended
Disallow: /

User-agent: *
Allow: /

Sitemap: https://SEU-SITE/sitemap.xml
```
Mescle com as regras reais; grupos específicos não herdam o `*`.

## 2. Verificações de acesso e indexação
- `noindex` desliga a elegibilidade (e só é lido se a URL não estiver bloqueada), `nosnippet` remove snippets, `data-nosnippet` protege trechos, `max-snippet` limita a prévia. Cheque meta robots e `X-Robots-Tag`.
- Confirme que WAF/CDN/bot-fight não desafia o Googlebot real. User-agent digitado à mão só diagnostica; a prova vem de Inspeção de URL e de eventos de bots verificados.
- Se usar negociação Markdown na borda, declare `Content-Signal` na origem (ex.: `search=yes, ai-input=yes, ai-train=no`, conforme a política do dono); sem ele, o padrão do serviço pode permitir treino. Complementa, não substitui, o Google-Extended.
- Cada hostname público tem o seu robots; ambientes privados e API ficam atrás de autenticação.

## 3. JavaScript, SSG, idiomas e sitemap
1. **Inventariar URLs**: status e redirecionamentos, canônico, `lang`, hreflang, meta robots, cabeçalhos, blocos principais, links, JSON-LD, presença no sitemap; amostrar URLs com parâmetro e rota inexistente.
2. **HTML inicial × navegador × Google**: SPA pode servir um shell vazio. Se título, links ou informação essencial dependem de renderização ou clique, pré-renderize as páginas públicas no build e hidrate depois. Corrija 404 com status 200.
3. **Pares de idioma**: URL própria por idioma, canônico autorreferente, `hreflang` absoluto e recíproco (inclui a própria URL), `x-default` só se houver padrão escolhido, link acessível para trocar de idioma, sem redirecionar por idioma detectado e sem apontar o canônico de uma língua para a outra.
4. **Sitemap**: só URLs canônicas e públicas; `lastmod` só após mudança substancial.

```html
<link rel="canonical" href="https://SEU-SITE/">
<link rel="alternate" hreflang="pt-BR" href="https://SEU-SITE/">
<link rel="alternate" hreflang="en" href="https://SEU-SITE/en/">
<link rel="alternate" hreflang="x-default" href="https://SEU-SITE/">
```
Aceite: HTML inicial traz texto e links; renderização do Google confirma; URLs finais dão 200 e as inexistentes 404; as duas versões estão acessíveis; sitemap processado; canônico escolhido = pretendido.

## 4. Dados estruturados
| Marcação | Uso e limite |
| --- | --- |
| `Organization` + `sameAs` | Entidade real, `@id` estável; `sameAs` só com perfis da própria entidade |
| `WebSite` | Identidade do site e publisher verdadeiro |
| `SoftwareApplication` | Produto com propriedades confirmadas; rich result de software pede preço e avaliação reais: não invente |
| `DefinedTermSet` + `DefinedTerm` | Glossário com `@id` por âncora |
| `BreadcrumbList`, `VideoObject` | Só com hierarquia/vídeo reais |
| `FAQPage`, `HowTo` | Opcionais; rich results do Google foram encerrados |

A busca generativa do Google dispensa schema especial, `llms.txt` e Markdown. Valide a sintaxe no Schema Markup Validator e os tipos suportados no Rich Results Test; validade, elegibilidade e exibição são etapas diferentes.

## 5. Search Console: baseline
1. Propriedade de domínio verificada por DNS; sitemap lido sem erros; confira a opção de IA generativa e a herança entre propriedades.
2. **Inspeção de URL** por modelo de página e idioma: índice × teste ao vivo; canônico declarado e escolhido; renderização; recursos bloqueados. Solicitar indexação só depois de corrigir e com acesso autorizado. Solicitação ou sitemap recebido não garantem indexação.
3. Exportar o relatório de desempenho de IA generativa (Search e Discover): impressões, cliques, CTR. Já está contido nos relatórios totais: **não somar**.
4. Insights: grupos de consultas de IA generativa (implantação gradual; só em faixas e para grupos grandes).
5. Baseline de 28 dias, janelas comparáveis por idioma/página; anote lançamentos e dias parciais. Relatório vazio: cheque propriedade, datas, volume e estágio do rollout antes de concluir falha.

## 6. GA4
- `page_view` por rota em SPA, sem duplicar medição aprimorada e manual; teste consentimento e DebugView/Tag Assistant; cross-domain só se necessário.
- Origem/mídia da sessão: veja o que realmente chega de domínios de assistentes antes de criar canal "AI Referrals"; use UTMs só em links seus. Visita orgânica do Google não identifica clique em AI Overviews/AI Mode. Referrals subcontam (apps, sem clique, direto).
- Search Console e GA4 medem coisas diferentes: compare tendências, não linhas.
- Eventos úteis (nomes sugeridos): `copy_for_llm`, `view_installation_guide`, `select_platform`, `copy_config`, `click_install`; "conexão" e "primeira execução" vêm do backend. Defina quais são eventos principais; teste falha e ação repetida. **Nunca** enviar conteúdo copiado, prompts, tokens ou dados pessoais; só instrumentar após decisão explícita de privacidade.

## 7. Teste de descoberta (GEO)
Lista fixa de 20–30 perguntas por idioma (marca, problema, comparação neutra, segurança, instalação). Para cada rodada registre data, país/idioma, conta/modo, superfície (Search com AI Overviews quando exibido, AI Mode, app Gemini), pergunta, menção, URL citada, precisão factual. Repita em condições comparáveis; "recurso indisponível" ≠ "não citou". Declare amostra e volatilidade.

## 8. Chrome WebMCP (experimental, depois dos fundamentos)
Expõe ferramentas da página a agentes do navegador; em preview/origin trial. Use `document.modelContext` com detecção e registro assíncrono (`navigator.modelContext` foi removido no Chrome 152). Piloto seguro: uma ferramenta pública somente leitura (ex.: devolver o link do guia de instalação). Aceite: descoberta e execução no navegador/canal testados e resposta igual à página; sem suporte, o site continua totalmente usável. Sem expectativa de ganho em ranking ou citação.

## Entrega
Tabela: URL ou configuração · estado observado · evidência datada · estado desejado · prioridade · responsável sugerido · próximo teste. Anexe riscos e como reverter (crawler, cache, canônicos, medição). Antes de implementar, reconfira cinco pontos voláteis: separação treino × grounding, opção efetiva do Search Console, relatórios e dimensões disponíveis, requisitos de rich results e estágio do WebMCP.

## O que NÃO fazer
Prometer ranking, citação ou inclusão em AI Overviews; confundir Google-Extended com Search generativo; somar relatórios que se contêm; inventar preço, avaliação ou datas; mudar robots, cabeçalhos ou medição em produção sem preview e reversão; instalar rastreamento sem decisão de privacidade; contar bot como visita.
