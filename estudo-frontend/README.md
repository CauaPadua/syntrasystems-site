# Guia de estudo do front-end — Aquapulse

Front-end é tudo o que roda **no navegador**: HTML (estrutura), CSS (aparência) e JavaScript
(comportamento). Aqui o PHP também entra, mas só no papel de **montar o HTML**. Regras, banco e
permissões são back-end e ficam fora deste guia.

O projeto não usa framework (React, Vue, Bootstrap). É HTML, CSS e JavaScript puro, mais duas
bibliotecas: **Chart.js** (gráficos) e **Leaflet** (mapas). São cerca de 4 mil linhas de CSS e
6 mil de JavaScript. Você **não** precisa ler tudo: precisa entender os padrões, porque eles se repetem.

---

## 0. Como estudar (faça assim em toda sessão)

| Passo | O que fazer | Tempo |
| --- | --- | --- |
| 1. Usar | Abra a tela e use como usuário. Anote o que muda quando você clica. | 5 min |
| 2. Inspecionar | `F12`: olhe o HTML, o CSS aplicado e as requisições. | 10 min |
| 3. Ler | Leia os arquivos do módulo, **na ordem indicada**. | 30 min |
| 4. Alterar | Faça o exercício. Antes de salvar, diga o que você acha que vai acontecer. | 25 min |
| 5. Explicar | Feche o código e explique em voz alta. Responda as perguntas sem olhar. | 10 min |

Regra principal: **se você não consegue explicar sem olhar, ainda não aprendeu**. Volte ao passo 3.

### Plano de sessões (cerca de 1h20 cada)

| Sessão | Módulo | Resultado |
| :---: | --- | --- |
| 1 | Preparação + Mapa | Sabe onde está cada coisa |
| 2 | 1. HTML e PHP de montagem | Sabe como uma página nasce |
| 3 | 2. CSS: variáveis e componentes | Sabe mudar a identidade visual |
| 4 | 3. Layout e responsividade | Sabe explicar grid, flex e `@media` |
| 5 | 4. JavaScript: módulos, DOM, eventos | Lê qualquer arquivo JS do projeto |
| 6 | 5. `fetch` e Promises | Explica o login do início ao fim |
| 7 | 6. A base do painel | Explica como os dados aparecem na tela |
| 8 | 7. Uma tela completa (CRUD) | Segue um clique até o banco e de volta |
| 9 | 8 e 9. Monitoramento, gráficos e mapas | Explica o padrão das 7 telas |
| 10 | 10 e 11. Página inicial, acessibilidade e segurança | Responde as perguntas difíceis |
| 11 | Revisão e simulado | Pronto para apresentar |

**Pouco tempo?** Faça só os módulos **5, 6 e 7**. Eles são o coração do sistema.

---

## Preparação

1. Ligue o MySQL no XAMPP e abra o `iniciar.bat`.
2. Crie uma cópia de trabalho para poder estragar sem medo:

   ```powershell
   git switch -c estudo
   ```

3. Depois de cada exercício, desfaça **só o arquivo que você mexeu**:

   ```powershell
   git restore assets/css/dashboard.css
   ```

4. **Não faça `git push` enquanto estuda**: enviar para o `main` publica o site.

### Ferramentas do navegador (`F12`)

| Aba | Serve para | Experimente |
| --- | --- | --- |
| **Elements** | ver o HTML e o CSS de qualquer coisa | clique na seta e depois em um card |
| **Console** | erros e testar JavaScript | digite `window.AqFormat.num(1234.5)` |
| **Network** | ver as requisições | filtre por **Fetch/XHR** e veja o JSON |
| **Sources** | pausar o código (ponto de parada) | clique no número de uma linha e recarregue |
| **Ícone de celular** | testar telas pequenas | `Ctrl+Shift+M` |

Se uma mudança não aparecer, recarregue com `Ctrl+F5`.

---

## Mapa do front-end

```
PÚBLICO                                PAINEL (precisa de login)
index.php        página inicial        dashboard/*.php               uma por tela
login.php        entrar                dashboard/monitoramento/*.php  7 telas parecidas
solicitar.php    pedir acesso          dashboard/includes/page.php    menu, topo, scripts
includes/        pedaços da inicial    dashboard/includes/components.php  cards, gráficos, selects

assets/css/                            assets/js/
  style.css        base pública          main.js, monitorar.js, sistema-carrossel.js  página inicial
  monitorar.css    seção                 login.js, solicitar.js                       formulários
  sistema.css      seção                 api-client.js      fala com o servidor   (AqApi)
  vantagens.css    seção                 format.js          números e datas       (AqFormat)
  login.css        login                 filters.js         empresa/represa       (AqContext)
  solicitar.css    pedido                charts.js          gráficos              (AqCharts)
  dashboard.css    painel                maps.js            mapas                 (AqMap)
  dashboard-responsive.css               dashboard-shell.js menu, modal, estados  (AqShell)
                                         monitor-page.js    base do monitoramento (AqMonitorPage)
                                         pages/*.js         uma por tela
```

### A ideia mais importante do projeto

```
1. O PHP monta o ESQUELETO da página: menu, cards vazios com "—".
2. O JavaScript da tela PEDE os dados para a API (api/v1/...).
3. A API responde em JSON.
4. O JavaScript PREENCHE os espaços marcados no HTML.
5. A cada 15 segundos, repete os passos 2 a 4.
```

A ligação entre HTML e JavaScript é feita por atributos `data-*`:

| Atributo | Significado |
| --- | --- |
| `data-field="level.value"` | "escreva este valor aqui" |
| `data-content="equipment"` | conteúdo real do bloco |
| `data-state` + `data-scope` | avisos de carregando, vazio e erro |
| `data-rows` | corpo de tabela que o JS desenha |
| `data-error-for="name"` | mensagem de erro de um campo |
| `data-modal-open` / `data-modal-close` | abrir e fechar janelas |

Decore essa tabela. Ela explica metade do painel.

---

## Módulo 1 — HTML e PHP de montagem

**Objetivo:** entender como uma página nasce.

**Leia nesta ordem**
1. [index.php](../index.php): é curto e mostra a montagem por pedaços (`require`).
2. [includes/config.php](../includes/config.php): textos e menu em um lugar só; funções `aq_out` e `aq_asset`.
3. [includes/header.php](../includes/header.php): `<header>`, `<nav>`, `<ul>` gerado por `foreach`.
4. [includes/icons.php](../includes/icons.php): ícones SVG escritos no próprio HTML.

**Conceitos:** HTML semântico (`header`, `nav`, `main`, `section`, `article`, `footer`), `<head>`,
`meta viewport`, formulário com `<label for>`, SVG, reaproveitamento com `require`, escape de saída.

**Exercício:** em `config.php`, acrescente um item no menu `AQ_NAV` apontando para `#vantagens`.
*Resultado esperado:* o link aparece no cabeçalho **e** no rodapé, sem editar nenhum dos dois.

**Perguntas**
<details><summary>Qual a diferença entre o PHP e o HTML que chega ao navegador?</summary>
O PHP roda no servidor e some. O navegador recebe só o HTML gerado (veja com Ctrl+U).
</details>
<details><summary>Por que usar <code>&lt;nav&gt;</code> e <code>&lt;main&gt;</code> em vez de <code>&lt;div&gt;</code>?</summary>
Dão significado ao conteúdo: ajudam leitores de tela, buscadores e quem lê o código.
</details>
<details><summary>Para que serve <code>aq_out()</code>?</summary>
Escapa o texto antes de imprimir, para ele nunca ser interpretado como HTML (proteção contra XSS).
</details>
<details><summary>Por que os arquivos CSS terminam em <code>?v=...</code>?</summary>
Muda a URL quando o arquivo muda, para o navegador não usar a versão antiga em cache.
</details>

---

## Módulo 2 — CSS: variáveis, caixas e componentes

**Objetivo:** entender como a aparência é organizada.

**Leia nesta ordem**
1. [assets/css/solicitar.css](../assets/css/solicitar.css): o menor, bom para começar.
2. [dashboard.css, tokens](../assets/css/dashboard.css#L36): as variáveis `--aq-*`.
3. [dashboard.css, base](../assets/css/dashboard.css#L72): `box-sizing`, reset e `:where()`.
4. No mesmo arquivo, o índice do topo; leia só **cards**, **badges** e **modal**.

**Conceitos:** variáveis CSS (`var(--aq-primary)`), modelo de caixa, `box-sizing: border-box`,
especificidade, classes de componente com prefixo e variação (`aq-badge`, `aq-badge--critical`),
estados por atributo (`[hidden]`, `[aria-invalid="true"]`), `:hover`, `:focus-visible`, `transition`.

**Exercício:** troque o valor de `--aq-primary` por `#7c3aed`.
*Resultado esperado:* botões e menu ativo ficam roxos. Os gráficos **não** mudam: descubra o motivo
(dica: procure as cores em `charts.js`).

**Perguntas**
<details><summary>Qual a vantagem das variáveis CSS?</summary>
A cor é definida uma vez; mudar a variável muda todos os lugares que a usam.
</details>
<details><summary>O que faz <code>box-sizing: border-box</code>?</summary>
Largura e altura passam a incluir padding e borda, então a caixa não "estoura".
</details>
<details><summary>Entre <code>.card p</code> e <code>p</code>, quem vence? Por quê?</summary>
<code>.card p</code>, porque tem uma classe e portanto maior especificidade.
</details>
<details><summary>Por que existe a regra <code>[hidden] { display: none }</code> em alguns componentes?</summary>
Uma classe com <code>display: flex</code> anula o efeito do atributo <code>hidden</code>; a regra devolve esse efeito.
</details>

---

## Módulo 3 — Layout e responsividade

**Objetivo:** explicar como a tela se reorganiza no celular.

**Leia nesta ordem**
1. [dashboard.css, grades](../assets/css/dashboard.css#L470): `.aq-grid--4`, `.aq-grid--3-2`.
2. [dashboard.css, sidebar](../assets/css/dashboard.css#L124): `.aq-shell` com `flex`.
3. [dashboard-responsive.css](../assets/css/dashboard-responsive.css): inteiro (é curto).

**Conceitos:** `flex` (uma direção) e `grid` (linhas e colunas), `repeat()`, `fr`, `minmax(0, 1fr)`,
`gap`, `clamp()`, `@media (max-width: ...)`, menu que vira gaveta.

**Exercício:** abra a Visão geral com `Ctrl+Shift+M` e vá estreitando. Anote em quais larguras o
layout muda e encontre cada `@media` correspondente.

**Perguntas**
<details><summary>Quando usar flex e quando usar grid?</summary>
Flex para alinhar itens em uma linha ou coluna; grid para dividir a área em colunas e linhas.
</details>
<details><summary>O que significa <code>.aq-grid--3-2</code>?</summary>
Duas colunas na proporção 3 para 2.
</details>
<details><summary>O que é responsividade neste projeto?</summary>
O mesmo HTML se adapta à largura com media queries; não existe um site separado para celular.
</details>

---

## Módulo 4 — JavaScript: módulos, DOM e eventos

**Objetivo:** conseguir ler qualquer arquivo `.js` do projeto.

**Leia nesta ordem**
1. [assets/js/format.js](../assets/js/format.js): 60 linhas, o melhor exemplo de módulo.
2. [assets/js/filters.js](../assets/js/filters.js): `sessionStorage` e parâmetros da URL.
3. [main.js, menu do celular](../assets/js/main.js#L26): eventos e atributos.

**Conceitos**
- **IIFE** `(function () { ... })();`: roda na hora e não deixa variáveis soltas.
- **Módulo:** `window.AqFormat = (function () { ... return { num: num }; })();`
- **DOM:** `getElementById`, `querySelector`, `querySelectorAll`, `classList`, `setAttribute`.
- **Eventos:** `addEventListener`, `preventDefault`.
- **Delegação:** um ouvinte no pai, com `event.target.closest(...)`. Serve para linhas criadas depois.
- `textContent` (texto) × `innerHTML` (interpreta HTML).
- Armazenamento: `sessionStorage` (some ao fechar a aba) e `localStorage` (fica).

**Exercício:** no Console de uma tela do painel, rode:
```js
window.AqFormat.pct(null)
window.AqFormat.unit(56.2, 'm³/s')
window.AqContext.get()
```
Explique cada resultado olhando o código.

**Perguntas**
<details><summary>Por que o código usa IIFE?</summary>
Para as variáveis de um arquivo não colidirem com as de outro.
</details>
<details><summary>O que é delegação de eventos e por que a tabela de equipamentos precisa dela?</summary>
Um ouvinte no elemento pai que descobre onde foi o clique. As linhas são recriadas a cada recarga, então ouvintes colocados nelas se perderiam.
</details>
<details><summary>Para que serve o atributo <code>defer</code> no <code>&lt;script&gt;</code>?</summary>
O script roda depois que o HTML foi lido, na ordem em que aparece.
</details>

---

## Módulo 5 — `fetch` e Promises

**Objetivo:** explicar como o navegador conversa com o servidor.

**Leia nesta ordem**
1. [assets/js/solicitar.js](../assets/js/solicitar.js): o ciclo completo mais curto do projeto.
2. [assets/js/login.js](../assets/js/login.js): validação, carregando, erro e redirecionamento.
3. [assets/js/api-client.js](../assets/js/api-client.js): o "porteiro" de todas as chamadas do painel.

**O ciclo que se repete em todo formulário**
```
submit → preventDefault → valida no navegador → botão "carregando"
       → fetch (POST com JSON) → sucesso: avisa/redireciona
                               → erro: mostra mensagem no campo
       → sempre: reativa o botão
```

**Conceitos:** `fetch`, método GET e POST, cabeçalho `Content-Type`, `JSON.stringify`,
`.then().catch()`, códigos HTTP (200, 201, 401, 403, 404, 422, 429), `AbortController`.

**Exercício:** no login, abra **Network** e erre a senha de propósito. Anote método, status, corpo
enviado e resposta. Depois mostre qual linha de `login.js` escreve a mensagem na tela.
*Cuidado:* há um limite de tentativas; depois de várias, aparece o erro 429.

**Perguntas**
<details><summary>O que é uma Promise?</summary>
Um objeto que representa um resultado que ainda vai chegar; <code>then</code> trata o sucesso e <code>catch</code> a falha.
</details>
<details><summary><code>fetch</code> cai no <code>catch</code> quando o servidor responde 401?</summary>
Não. Só em falha de rede. Por isso o código confere <code>response.ok</code>.
</details>
<details><summary>Se o navegador valida, por que o servidor valida de novo?</summary>
A validação do navegador é conforto; qualquer pessoa consegue contorná-la.
</details>
<details><summary>Para que serve o <code>AbortController</code> no <code>api-client.js</code>?</summary>
Cancela a consulta anterior da mesma área, para uma resposta atrasada não sobrescrever a nova.
</details>
<details><summary>O que acontece quando a sessão expira com o painel aberto?</summary>
A API responde 401 e o <code>api-client.js</code> manda o usuário para o login.
</details>

---

## Módulo 6 — A base do painel

**Objetivo:** entender o que todas as telas compartilham. **É o módulo mais importante.**

**Leia nesta ordem**
1. [dashboard/includes/page.php](../dashboard/includes/page.php): `aq_nav`, `aq_page_start`, `aq_page_end` (repare na **ordem dos scripts**).
2. [dashboard/includes/components.php](../dashboard/includes/components.php): `aq_kpi`, `aq_card_head`, `aq_chart`, `aq_states`.
3. [assets/js/dashboard-shell.js](../assets/js/dashboard-shell.js): `setState`, `fill`, `notify`, `openModal`, `showErrors`, `badge`, `esc` e a atualização a cada 15 s.

**Exercício**
1. Em **Network**, clique com o direito na requisição `overview.php` → **Block request URL** e
   recarregue. Veja o estado de erro com "Tentar novamente". Depois desbloqueie.
2. Mude `AUTO_INTERVAL` para 5 segundos e observe as requisições na aba Network.

**Perguntas**
<details><summary>Por que o PHP não coloca os números direto na página?</summary>
Assim os dados podem ser atualizados sem recarregar, e há um único caminho para obtê-los: a API.
</details>
<details><summary>O que faz <code>S.fill({'level.value': '82,4'})</code>?</summary>
Escreve o texto em todo elemento com <code>data-field="level.value"</code>.
</details>
<details><summary>Quais são os estados de um bloco de dados?</summary>
Carregando, vazio, erro e pronto.
</details>
<details><summary>Por que <code>format.js</code> e <code>api-client.js</code> vêm antes dos scripts das telas?</summary>
As telas usam esses módulos; eles precisam existir quando a tela roda.
</details>
<details><summary>A atualização automática continua com a aba escondida?</summary>
Não. Ela pausa pelo evento <code>visibilitychange</code>.
</details>

---

## Módulo 7 — Uma tela completa: Equipamentos (CRUD)

**Objetivo:** seguir um clique até o banco e de volta. **Leve este exemplo para a apresentação.**

**Leia nesta ordem**
1. [dashboard/equipamentos.php](../dashboard/equipamentos.php): filtros, tabela vazia, duas janelas.
2. [assets/js/pages/equipment.js](../assets/js/pages/equipment.js): `load`, `renderRows`, `openForm`, envio e exclusão.
3. [api/v1/equipment.php](../api/v1/equipment.php): só para ver o que a tela recebe e envia.

**Desenhe este caminho em uma folha, sem copiar**
```
botão "Novo equipamento" → openForm() → preenche → submit
 → Api.saveEquipment('create', campos) → POST equipment.php
 → resposta 201 → fecha a janela → aviso → load(true) → renderRows()
```

**Exercício**
1. Cadastre um equipamento com o nome `<b>teste</b>`. Ele deve aparecer **escrito assim**, sem
   negrito. Explique por quê (procure `S.esc`). Depois exclua o equipamento.
2. Envie o formulário vazio e encontre como cada mensagem vai parar embaixo do seu campo.
3. Edite um equipamento: descubra qual linha trava os outros campos e deixa só a situação.

**Perguntas**
<details><summary>O que é CRUD e onde está cada letra nesta tela?</summary>
Criar (Novo), Ler (tabela), Atualizar (lápis: muda a situação) e Excluir (lixeira).
</details>
<details><summary>Por que usar <code>S.esc()</code> ao montar a tabela?</summary>
A tabela é montada com <code>innerHTML</code>; sem escape, um nome com HTML ou script seria executado.
</details>
<details><summary>Esconder o botão para o operador já garante a segurança?</summary>
Não. É só interface. O servidor confere o cargo a cada gravação.
</details>

---

## Módulo 8 — As telas de monitoramento

**Objetivo:** entender um padrão que se repete em 7 telas.

**Leia nesta ordem**
1. [assets/js/monitor-page.js](../assets/js/monitor-page.js): a parte comum.
2. [assets/js/pages/flow.js](../assets/js/pages/flow.js): a tela específica.
3. [dashboard/monitoramento/vazao.php](../dashboard/monitoramento/vazao.php): o HTML dela.
4. Compare com `rain.js` e `ph.js`.

**A ideia:** `AqMonitorPage` cuida de represa, período, estados e recarga. Cada tela entrega só
`fetch` (onde buscar) e `render` (como desenhar). Isso é **passar funções como parâmetro** (callback)
e evita repetir código.

**Exercício:** coloque `console.log(d);` na primeira linha de `render` em `flow.js` e compare o
objeto com o que aparece na tela. Ligue 3 campos do JSON aos 3 lugares correspondentes.

**Perguntas**
<details><summary>Qual a vantagem do <code>monitor-page.js</code>?</summary>
O comportamento comum fica em um lugar: corrigir ali corrige as 7 telas.
</details>
<details><summary>Como a represa escolhida continua a mesma ao trocar de tela?</summary>
O <code>filters.js</code> guarda no <code>sessionStorage</code>; um parâmetro na URL tem prioridade.
</details>

---

## Módulo 9 — Gráficos e mapas

**Objetivo:** explicar como as bibliotecas são usadas.

**Leia nesta ordem**
1. [assets/js/charts.js](../assets/js/charts.js): `create`, `line`, `bar`, `scales`, `gauge`, `describe`. Não decore as opções.
2. [assets/js/maps.js](../assets/js/maps.js): `render`, `markerIcon`, `popupHtml`.
3. `pages/overview.js`, função `renderAll`, para ver os dois em uso.

**Conceitos:** `<canvas>`, séries e rótulos, destruir antes de recriar, validação dos dados,
`ResizeObserver`; no mapa: coordenadas, camadas, marcadores, popup.

**Exercício:** em `flow.js`, no gráfico `grafico-vazao`, mude o rótulo e a cor de uma das séries
(`G.line(rótulo, valores, cor, opções)`). Depois mude `width: 2.4` para `6`. Observe cada efeito e
repare que a legenda abaixo do gráfico **não** muda sozinha: descubra onde ela é definida.

**Perguntas**
<details><summary>Por que há um arquivo <code>charts.js</code> em cima do Chart.js?</summary>
Para todos os gráficos terem o mesmo visual e o mesmo tratamento de erro.
</details>
<details><summary>O que aparece quando não há leituras?</summary>
O estado "sem dados" no card, em vez de um gráfico em branco.
</details>
<details><summary>As bibliotecas vêm de onde?</summary>
De <code>assets/vendor/</code>, dentro do projeto. As imagens do mapa vêm do OpenStreetMap, pela internet.
</details>

---

## Módulo 10 — Página inicial: animações e carrosséis

**Objetivo:** explicar os efeitos visuais.

**Leia nesta ordem**
1. [main.js, cabeçalho e título animado](../assets/js/main.js#L110)
2. [assets/js/sistema-carrossel.js](../assets/js/sistema-carrossel.js): `iniciar`, `agendar`, `pausar`, `irPara`.
3. [assets/css/sistema.css](../assets/css/sistema.css), parte da revelação.
4. `monitorar.js` segue a mesma ideia do carrossel; só compare.

**Conceitos:** `requestAnimationFrame`, `IntersectionObserver` (pausa o que está fora da tela),
`setTimeout`, carregamento de imagem sob demanda, formato `.webp`, `loading="lazy"`,
`prefers-reduced-motion`, melhoria progressiva (sem JavaScript o conteúdo continua visível).

**Exercício:** nas ferramentas do navegador (menu ⋮ → More tools → Rendering), ative
**prefers-reduced-motion: reduce** e veja o que muda na página inicial.

**Perguntas**
<details><summary>Quando o carrossel pausa?</summary>
Procure as chamadas de <code>pausar(...)</code> e liste os motivos. Esta resposta é sua.
</details>
<details><summary>Por que usar <code>IntersectionObserver</code>?</summary>
Avisa quando um elemento aparece na tela sem precisar checar a cada rolagem.
</details>

---

## Módulo 11 — Acessibilidade e segurança no front-end

Esses temas impressionam em apresentação, porque o projeto já cuida deles.

**Acessibilidade — encontre um exemplo de cada**
- link "pular para o conteúdo" (`aq-skip`, `skip-link`)
- texto só para leitor de tela (`aq-visually-hidden`)
- `aria-expanded`, `aria-controls`, `aria-label`, `role="alert"`
- abas e menus que funcionam pelo teclado (veja `settings.js`)
- status sempre com **texto e ícone**, nunca só cor
- resumo em texto dos gráficos (`describe`)

**Segurança no navegador**

| Proteção | Onde ver |
| --- | --- |
| Escape contra XSS | `S.esc()`, `textContent`, `aq_e()` |
| Cookie de sessão invisível ao JS | `HttpOnly` (aba Application → Cookies) |
| Contra envio por outro site (CSRF) | `SameSite` + exigência de JSON |
| Senha nunca guardada no navegador | `login.js` guarda só o e-mail |

**Ponto de atenção (bom de citar):** em `dashboard-shell.js`, a função `badge()` **não escapa** o
texto que recebe. Quem chama precisa passar texto confiável ou usar `S.esc()` antes.

**Perguntas**
<details><summary>O que é XSS?</summary>
Fazer a página executar código de outra pessoa, inserido como se fosse dado.
</details>
<details><summary>Por que não guardar a sessão no <code>localStorage</code>?</summary>
Qualquer script da página conseguiria ler. O cookie <code>HttpOnly</code> não é acessível ao JavaScript.
</details>

---

## Simulado final

Responda em voz alta, com o código fechado, em até 2 minutos cada.

1. O que é front-end e o que é back-end neste projeto?
2. O que acontece entre digitar o endereço do painel e ver os números?
3. Por que não usaram um framework? Cite uma vantagem e uma desvantagem.
4. Como a tela se atualiza sozinha?
5. Mostre o caminho de um cadastro de equipamento.
6. Como o site funciona no celular?
7. Como o operador e o administrador veem coisas diferentes, e o que garante a segurança?
8. O que o sistema mostra quando a API falha?
9. Como o código evita repetição? Dê dois exemplos (um em PHP, um em JavaScript).
10. O que você melhoraria no front-end?

Ideias para a pergunta 10: usar módulos nativos (`import`/`export`) no lugar de `window.Aq*`;
mover para o CSS os estilos escritos dentro do HTML (`style="..."`); testes automáticos de interface.

### Desafio de formatura

Sem seguir exemplo pronto: **adicione na tela de Equipamentos um filtro por situação**
(Ativo, Em manutenção, Desativado). Você vai precisar de um `aq_select` no PHP, um `change` no
JavaScript e um filtro na lista antes de desenhar. Se conseguir, você domina o front-end deste projeto.

## Marque o que você já domina

- [ ] Explico a montagem de uma página (PHP → HTML)
- [ ] Altero cores e componentes pelo CSS
- [ ] Explico grid, flex e media query
- [ ] Explico módulo, evento e delegação
- [ ] Explico `fetch`, Promise e códigos HTTP
- [ ] Explico `data-field`, `data-content` e os estados
- [ ] Sigo o CRUD de ponta a ponta
- [ ] Explico o padrão das telas de monitoramento
- [ ] Explico gráficos e mapa
- [ ] Cito cuidados de acessibilidade e segurança
- [ ] Fiz o desafio de formatura
