# Google, medição e WebMCP (ler quando o trabalho envolver Google ou métricas)

Base: pesquisa de 07/12/2026. Reconfira cada item, pois recursos e relatórios mudam.

## Google Search, AI Overviews e AI Mode
- Usam a infraestrutura do Search: a página precisa estar **indexada e apta a snippet**. Não exigem schema, `llms.txt` ou Markdown especiais (guia de busca generativa do Google).
- `Google-Extended` é só um token no `robots.txt` (sem robô próprio). Bloqueá-lo restringe treino e o "grounding" de alguns produtos fora da Busca (inclui o app Gemini); **não** afeta indexação nem ranking na Busca. É decisão de dono: registre o trade-off.
- No Search Console, confira a opção de IA generativa da propriedade (inclui Search e Discover). `noindex` tira a elegibilidade, `nosnippet` remove snippets, `data-nosnippet` protege trechos; para o Google ler `noindex`, a URL não pode estar bloqueada.
- Confirme que o WAF/CDN não desafia o Googlebot real; teste com user-agent falso só diagnostica, a prova vem de Inspeção de URL e de eventos de bots verificados.

## Search Console (baseline)
1. Propriedade de domínio verificada por DNS; sitemap lido sem erros.
2. Inspeção de URL por modelo de página e idioma (índice × teste ao vivo): canônico escolhido, renderização, recursos bloqueados.
3. Exportar o relatório de desempenho de IA generativa (impressões, cliques, CTR); ele já está contido no relatório total, então não some os dois.
4. Janela de 28 dias como baseline; anote lançamentos e dias parciais. Relatório vazio = checar propriedade, datas e volume antes de concluir falha.

## GA4
- `page_view` por rota em SPA, sem duplicar medição aprimorada e manual; respeitar consentimento.
- Origem/mídia da sessão: veja o que realmente chega de domínios de assistentes antes de criar canal "AI Referrals". Referrals subcontam (apps, sem clique, direto).
- Search Console e GA4 medem coisas diferentes: compare tendências, não linhas.
- Eventos úteis: cópia para LLM, guia de instalação visto, plataforma escolhida. **Nunca** enviar conteúdo copiado, prompts, tokens ou dados pessoais. Só instrumentar com decisão explícita de privacidade.
- Adoção de produto (conexão, primeira execução) é medida no backend, não no GA4.

## Teste de descoberta (GEO)
Lista fixa de 20–30 perguntas por idioma (marca, problema, comparação, segurança, instalação). Registrar data, idioma, superfície, conta/modo, menção, URL citada e correção factual. Repetir sob condições comparáveis; "recurso indisponível" é diferente de "não citou". Presença, citação, clique e instalação têm denominadores próprios.

## WebMCP (Chrome, experimental)
Expõe ferramentas de uma página a agentes do navegador. Em preview/origin trial; use `document.modelContext` com detecção e registro assíncrono (`navigator.modelContext` foi removido no Chrome 152). Piloto: uma função pública somente leitura (ex.: devolver o link do guia de instalação). Sem suporte, o site deve funcionar normalmente.
