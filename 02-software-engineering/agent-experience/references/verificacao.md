# Verificação: cada página tem o seu `.md` e ele bate

Rode sobre a pasta do build (ex.: `dist/`) e, depois, sobre o endereço publicado. Ajuste `ORIGEM`, a convenção do caminho e o seletor do conteúdo principal ao seu projeto. É um modelo, não um pacote pronto: cobre cobertura, paridade de `h1` e de frases, e os links absolutos de `llms.txt`/`llms-full.txt` na raiz. Não confere canônico, `hreflang`, JSON-LD, `noindex`, links dentro dos `.md`, links relativos nem índices por idioma; esses itens da Verificação ficam para as conferências abaixo ou para um script seu.

## Script-modelo (Node, sem dependências)

```js
// verificar-ax.mjs — uso: node verificar-ax.mjs [pasta, padrão dist]
import { existsSync, readFileSync } from "node:fs";
import { join, resolve } from "node:path";

const dist = resolve(process.argv[2] ?? "dist");
const ORIGEM = "https://exemplo.com"; // troque
const erros = [];
const ler = (rel) => (existsSync(join(dist, rel)) ? readFileSync(join(dist, rel), "utf8") : (erros.push(`falta ${rel}`), ""));
const arquivoHtml = (rota) => (rota.endsWith("/") ? `${rota.slice(1)}index.html` : `${rota.slice(1)}/index.html`);
const arquivoMd = (rota) => (rota.endsWith("/") ? `${rota.slice(1)}index.md` : `${rota.slice(1)}.md`); // "/" → index.md, "/en/" → en/index.md
const texto = (html) => html.replace(/<(script|style|svg)[\s\S]*?<\/\1>/g, " ").replace(/<[^>]+>/g, " ").replace(/\s+/g, " ").trim();
// normaliza HTML e Markdown do mesmo jeito: link vira só o texto, sem marcação nem espaço antes de pontuação
const norm = (s) => s.replace(/!?\[([^\]]*)\]\([^)]*\)/g, "$1").replace(/<[^>]+>/g, " ").replace(/[*_`#>]/g, "").replace(/\s+([.,;:!?])/g, "$1").replace(/\s+/g, " ").trim();

const rotas = [...ler("sitemap.xml").matchAll(/<loc>([^<]*)<\/loc>/g)].map((m) => m[1].replace(ORIGEM, "") || "/");
for (const rota of rotas) {
  const html = ler(arquivoHtml(rota));
  const md = ler(arquivoMd(rota));                                   // 1. cobertura
  if (!html || !md) continue;
  const anunciado = /<link rel="alternate" type="text\/markdown" href="([^"]+)"/.exec(html)?.[1];
  if (!anunciado) erros.push(`${rota}: HTML não anuncia o .md`);
  const h1 = /<h1[^>]*>([\s\S]*?)<\/h1>/.exec(html)?.[1];
  const plano = norm(md);
  if (h1 && !plano.includes(norm(texto(h1)))) erros.push(`${rota}: h1 da página não está no .md`);  // 2. paridade
  const mainHtml = /<main\b[^>]*>([\s\S]*)<\/main>/.exec(html)?.[1];
  if (mainHtml === undefined) erros.push(`${rota}: página sem <main>`);
  const main = texto(mainHtml ?? "");
  const frases = main.split(/(?<=[.!?])\s/).filter((f) => f.length > 60);
  const amostra = frases.filter((_, i) => i % Math.max(1, Math.floor(frases.length / 5)) === 0).slice(0, 5);
  for (const f of amostra) if (!plano.includes(norm(f).slice(0, 40))) erros.push(`${rota}: frase da página ausente no .md: "${f.slice(0, 50)}…"`);
}
for (const nome of ["llms.txt", "llms-full.txt"]) {                  // 3. índices
  for (const [, url] of ler(nome).matchAll(/\]\((https?:\/\/[^)\s#]+)/g)) {
    if (!url.startsWith(ORIGEM)) continue;
    const caminho = url.slice(ORIGEM.length) || "/";
    if (!existsSync(join(dist, caminho.endsWith(".md") || caminho.endsWith(".txt") ? caminho.slice(1) : arquivoHtml(caminho)))) erros.push(`${nome}: link quebrado ${url}`);
  }
}
if (erros.length) { console.error(`AX: ${erros.length} problema(s)\n- ${erros.join("\n- ")}`); process.exit(1); }
console.log(`AX ok: ${rotas.length} rotas com .md e índices consistentes`);
```

## Conferências no endereço publicado

```bash
curl -sI https://SEU-SITE/pagina.md | head -5          # 200 e Content-Type de texto
curl -s  https://SEU-SITE/llms.txt | head -20          # índice legível
curl -sI https://SEU-SITE/pagina | grep -i content-signal
curl -s  https://SEU-SITE/robots.txt                   # bots de treino bloqueados, de busca livres
curl -s -o /dev/null -w '%{http_code}\n' https://SEU-SITE/nao-existe   # 404 real
curl -sH 'Accept: text/markdown' -D - -o /dev/null https://SEU-SITE/pagina  # só se negociação ligada; conferir Vary: Accept
```

## Paridade manual (amostra)
Abra a página e o `.md` lado a lado em 3 páginas de tipos diferentes (home, documentação, uma com tabela). Confira: mesmo `h1`, mesmos cabeçalhos, mesmos links, tabelas preservadas, sem rótulos de botões ou menu, sem texto escondido. Se divergir, corrija o conversor ou marque o elemento como "fora", nunca edite o `.md` gerado.

## Teste com um agente
Prompt-modelo para um agente sem contexto: "Usando só o site SEU-SITE (e seus arquivos llms.txt e .md), responda: 1) o que é; 2) para quem; 3) como começar; 4) limites; 5) como contatar. Cite a URL de cada resposta e diga o que não encontrou." Registre as lacunas e corrija as páginas. Repita em cada idioma.

## Teste de execução (quando o produto oferece uma ação)
Prompt-modelo: "Partindo só de SEU-SITE, descubra como fazer AÇÃO (ex.: conectar a integração e concluir uma tarefa de exemplo). Use apenas dados fictícios, pare e diga quando precisar de login, permissão ou confirmação humana, e mostre a prova de que terminou (artefato, estado ou resposta observável)."
Registre três linhas separadas: **entendeu** (achou o guia certo?), **bloqueio esperado** (login/permissão apareceu onde devia?) e **resultado** (concluído com prova, só aceito, ou falhou). Repita em um segundo cliente com suporte diferente e anote a limitação, sem prometer equivalência. Site só informativo: "não se aplica".
