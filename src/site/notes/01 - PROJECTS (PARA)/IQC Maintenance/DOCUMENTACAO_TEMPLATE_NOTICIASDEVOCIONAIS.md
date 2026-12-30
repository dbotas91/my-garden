---
{"dg-publish":true,"tags":["Canon","Joomla"],"mature-status":"canon","created":"2026-12-24T14:26:39.457+00:00","dg-note-icon":"canon","noteIcon":"canon","updated":"2026-12-28T23:35:29.968+00:00","dgPassFrontmatter":true,"permalink":"/01-projects-para/iqc-maintenance/documentacao-template-noticiasdevocionais/","dg-note-properties":{"tags":["Canon","Joomla"],"mature-status":"canon","created":"2026-03-28","noteIcon":"canon","updated":"2026-03-28 14:24","dgPassFrontmatter":"true"}}
---


# Template Joomla `noticiasdevocionais` — Arquitetura, Instalação e Manutenção

Documento técnico de referência do template do site **Notícias e Devocionais** (Igreja em Quinta do Conde).

- Site: `http://localhost:8081/iqc/`
- Joomla: 5.4.x
- Template: `noticiasdevocionais` (versão 1.0.0)
- Estilo em uso: id `24` — "Notícias Devocionais - Padrão" (estilo predefinido)
- Código no repositório: `templates/noticiasdevocionais/`
- Pacote de instalação: `noticiasdevocionais_template.zip` (na raiz do projeto)
- Prefixo das tabelas da base de dados: `fzvai_`

---

## 1. Arquitetura

### 1.1 Estrutura de ficheiros

```text
templates/noticiasdevocionais/
├── templateDetails.xml        Configuração do template, parâmetros, posições de módulos e idiomas
├── index.php                  Estrutura HTML de todas as páginas (inicial e interiores)
├── helper.php                 Classe TplNoticiasDevocionaisHelper (dados, imagens, links, menu, breadcrumbs)
├── component.php              Layout sem cabeçalho/rodapé (vista de componente isolada)
├── error.php                  Página de erro
├── offline.php                Página de site offline
├── joomla.asset.json          Registo dos assets (CSS e JS) no Web Asset Manager
├── partials/
│   ├── card.php               Cartão de artigo (imagem, categoria, data, resumo, ligação)
│   └── theme-init.php         Script inline que aplica o tema claro/escuro antes da pintura
├── language/
│   ├── pt-PT/tpl_noticiasdevocionais.ini
│   ├── pt-PT/tpl_noticiasdevocionais.sys.ini
│   ├── en-GB/tpl_noticiasdevocionais.ini
│   └── en-GB/tpl_noticiasdevocionais.sys.ini
└── media/
    ├── css/template.css       Estilo único (mobile first, variáveis CSS, modo escuro)
    ├── js/template.js         Tema, menu em ecrã inteiro, menu de 2 níveis, slider
    └── images/template_thumbnail.png
```

Os assets são servidos a partir de `media/templates/site/noticiasdevocionais/` (cópia de `media/`). O Joomla copia `media/` automaticamente na instalação do template.

### 1.2 Fluxo de `index.php`

1. Deteta o contexto: `option`, `view`, `task`, `Itemid` e item de menu ativo.
2. Considera a página inicial (`$isHome`) apenas quando o item ativo tem `home = 1` **e** o pedido corresponde a esse item (evita mostrar a página inicial em artigos/categorias sem item de menu próprio, que usam o item inicial como `Itemid` de recurso).
3. Carrega os assets (`template.noticiasdevocionais` e `template.noticiasdevocionais.js`).
4. Prepara logótipo (`logoFile` ou nome do site), frase de topo, texto do rodapé (com `{year}` e `{sitename}`), ligações do rodapé e ícones das redes sociais.
5. Se for a página inicial, obtém os dados:
   - Categoria de notícias (`newsCatid`, com deteção automática por alias `noticias`, `noticia`, `news`, `blog`).
   - Categorias de mensagens e testemunhos (com deteção automática).
   - Notícias do dia (`getNewsOfDay`), artigos/devocionais do dia (`getDayArticles`), artigo fixo no fim da grelha (`getArticleById`), últimos artigos (`getArticles`).
   - Identificadores já mostrados (`$shownIds`) para não repetir artigos nos "Últimos artigos".
6. Renderiza o HTML:
   - Cabeçalho com logótipo, frase, botão de tema e botão de menu.
   - Menu em ecrã inteiro (overlay) com pesquisa `com_finder`, módulo de menu na posição `menu` ou menu de reserva gerado pelo helper.
   - **Página inicial**: slider de destaques + grelha "Artigos e devocionais do dia" + barra lateral ("Notícias anteriores", "Últimos artigos", módulos da posição `sidebar`).
   - **Páginas interiores**: breadcrumbs, posições `main-top`/`main-bottom`, mensagens do sistema e componente.
   - Rodapé com módulos da posição `footer`, ligações, redes sociais e texto.
7. Aplica `data-theme` em `<html>` com o script `partials/theme-init.php` (evita cintilação).

### 1.3 Secções da página inicial (ordem)

1. **Slider de destaques** (`section.hero`), com até 4 slides:
   - Slide "Notícia do dia" (`hero-slide--featured`, usa `<h1>`): notícia em destaque se `newsCatid` tiver artigos.
   - Slide "Portão" (`hero-slide--gate`, `<h2>`): título, texto e botões "Artigos anteriores" (`gateMenuPrev`) e "Todos os artigos" (`gateMenuAll`).
   - Slide "Mensagens" (`hero-slide--messages`): usa o módulo publicado na posição `home-messages` (módulo 221, "Sermões e Estudos", `mod_custom`). Sem módulo, usa artigos da categoria `messagesCatid`.
   - Slide "Testemunhos" (`hero-slide--testimonies`): artigos da categoria `testimoniesCatid`.
   - Controlos: anterior/seguinte, pontos, botão pausar/retomar (só aparece com autoplay ativo), teclado (setas), gesto de toque.
2. **Grelha "Artigos e devocionais do dia"** (`section.home-news`):
   - Itens de `getDayArticles` (dos dois dias de publicação mais recentes, das categorias escolhidas ou de todas exceto a de notícias), até `dailyCount`.
   - Depois, o artigo fixo `dailyLastArticle` (por omissão 24904 — "Reunião Zoom Online"), sempre no fim e fora da contagem.
   - Cartões via `partials/card.php`; o primeiro cartão recebe `post-card--lead` e resumo maior.
3. **Barra lateral** (`aside.home-sidebar`):
   - "Notícias anteriores": até 3 notícias de dias anteriores (`getNewsOfDay`).
   - "Últimos artigos": módulo na posição `position-1` (módulo 107, `mod_articles_latest`) ou, sem módulo, lista gerada por `getArticles` com `latestCatid`/`latestCount`, excluindo `$shownIds`. Tem âncora `#ultimos-artigos`.
   - Módulos da posição `sidebar` (ex.: módulo 184, "Login Support").
4. Posições `home-top` e `home-bottom`, se tiverem módulos publicados.

### 1.4 Métodos principais de `helper.php`

| Método | Função |
|---|---|
| `catIds($value)` | Converte um id ou lista de ids (string/array) num array de inteiros únicos. |
| `resolveCategoryId($value, $aliases)` | Devolve o primeiro id de categoria; se vazio, procura por alias/título. |
| `resolveCategoryIds($value, $aliases)` | Igual, mas devolve todos os ids encontrados. |
| `getCategoryIds($exclude)` | Todos os ids de categorias publicadas de `com_content`, menos as excluídas. |
| `getArticles($catids, $limit, $ordering, $direction, $exclude, $featured)` | Usa o modelo `Articles` do `com_content`; devolve artigos com `slug`, `link`, `introtext` (preparado) e respeita acessos. |
| `getArticleById($id)` | Consulta direta a `#__content` + `#__categories` para obter um artigo publicado (com janela `publish_up`/`publish_down` e controlo de acesso), com `category_title`, `slug`, `link` e `introtext`. |
| `getNewsOfDay($catid, $count, $previousCount)` | Separa a notícia em destaque, as notícias do mesmo dia e as anteriores. |
| `getDayArticles($catids, $count, $days)` | Artigos dos `$days` dias distintos mais recentes, ordenados por `publish_up DESC`, limitados a `$count`. |
| `getImage($item)` | Imagem do artigo: `image_intro`, `image_fulltext` ou a primeira `<img>` do texto. Devolve `src` e `alt`. |
| `excerpt($html, $length)` | Texto simples, sem HTML, cortado com "…". |
| `dateParts($date)` | `day`, `month`, `full` (dd/mm/aaaa). |
| `homeLink()` | Link do item de menu predefinido. |
| `getBreadcrumbs()` / `renderBreadcrumbs()` | Caminho: Início > itens de menu > pathway do componente; ignora duplicados e separadores. |
| `menuItemLink($id)` | Link SEF de um item de menu pelo id (ou `#`/vazio). |
| `allArticlesLink($menuId, $catid)` | Botão "Todos os artigos": menu escolhido → categoria → primeira página de artigos → `view=featured`. |
| `getFallbackMenu()` / `renderFallbackMenu()` | Menu de reserva quando não há módulo na posição `menu`; limita a dois níveis e cria o botão de subcategorias. |

### 1.5 Assets (CSS e JS)

- `template.css` (≈1800 linhas): mobile first, com breakpoints em `640px` (tablet) e `960px` (desktop). Usa variáveis CSS (`--nd-bg`, `--nd-surface`, `--nd-text`, `--nd-primary`, `--nd-accent`, `--nd-radius`, etc.).
- Modo escuro: `:root[data-theme="dark"]` redefine as variáveis. O botão `[data-theme-toggle]` guarda a escolha em `localStorage` com a chave `nd-theme`; sem escolha, segue `prefers-color-scheme`.
- `template.js`: tema claro/escuro, menu overlay com foco controlado (Escape, Tab, `inert`, `aria-expanded`), menu de dois níveis (botão de subcategorias; remove níveis 3+), slider (autoplay com pausa em hover/foco/aba oculta/botão, pontos, setas, toque, `prefers-reduced-motion`).
- `joomla.asset.json` regista os assets `template.noticiasdevocionais` (CSS) e `template.noticiasdevocionais.js` (JS com `defer`).

---

## 2. Detalhes técnicos

### 2.1 Parâmetros do template (`templateDetails.xml`)

Grupo **Básico**:

| Parâmetro | Tipo | Omissão | Função |
|---|---|---|---|
| `logoFile` | media | — | Imagem do logótipo (valor atual: `images/logo_iqc_FC.png`). Vazio = texto do nome do site. |
| `siteTitle` | text | — | Texto alternativo ao logótipo. |
| `siteTagline` | text | — | Frase curta ao lado do logótipo. |
| `footerText` | textarea | `© {year} {sitename}. Todos os direitos reservados.` | Texto do rodapé; aceita `{year}` e `{sitename}`. |

Grupo **Página inicial**:

| Parâmetro | Tipo | Omissão | Função |
|---|---|---|---|
| `newsCatid` | category | automático | Categoria das notícias do dia. |
| `newsCount` | number (1–12) | 4 | Número de notícias do dia. |
| `dailyCatid` | category (múltipla) | vazio = todas exceto notícias | Categorias dos artigos/devocionais do dia. |
| `dailyCount` | number (1–12) | 4 | Número de artigos na grelha (dos 2 dias mais recentes). |
| `dailyLastArticle` | modal_article | 24904 | Artigo fixo no fim da grelha. Vazio = não mostrar. |
| `gateTitle` | text | texto do idioma | Título do slide de entrada (Portão). |
| `gateText` | textarea | texto do idioma | Texto do slide de entrada. |
| `gateMenuAll` | menuitem | automático | Botão "Todos os artigos". |
| `gateMenuPrev` | menuitem | `#ultimos-artigos` | Botão "Artigos anteriores". |
| `sliderAutoplay` | radio | 1 | Avanço automático do slider. |
| `sliderInterval` | number (3000–30000) | 7000 | Intervalo entre slides, em ms (mínimo 3000). |
| `messagesCatid` | category | automático | Categoria das mensagens (usada só sem módulo em `home-messages`). |
| `messagesCount` | number (1–9) | 3 | Número de mensagens no slide. |
| `testimoniesCatid` | category | automático | Categoria dos testemunhos. |
| `testimoniesCount` | number (1–9) | 3 | Número de testemunhos no slide. |
| `latestCatid` | category | vazio = todas | Categoria dos últimos artigos. |
| `latestCount` | number (1–12) | 6 | Número de últimos artigos. |

Valores guardados no estilo 24 (início de 2026-12):
`newsCatid=18`, `newsCount=4`, `gateMenuAll=384`, `gateMenuPrev=201`, `sliderAutoplay=1`, `sliderInterval=7000`, `messagesCatid=30`, `messagesCount=3`, `testimoniesCatid=32`, `testimoniesCount=3`, `latestCatid=198`, `latestCount=6`, `logoFile=images/logo_iqc_FC.png`.
Os parâmetros `dailyCatid`, `dailyCount` e `dailyLastArticle` não estão guardados; aplicam-se as omissões. As chaves antigas `newsTodayOnly`, `newsFallbackLatest`, `eventsCatid` e `eventsCount` já não são usadas e podem ser limpas.

### 2.2 Posições de módulos

`menu`, `position-1`, `home-top`, `home-messages`, `home-bottom`, `sidebar`, `breadcrumbs`, `main-top`, `main-bottom`, `footer`, `debug`.

Módulos relevantes em uso:

| Id | Título | Tipo | Posição | Notas |
|---|---|---|---|---|
| 12 | Admin Menu | `mod_menu` | `menu` | Menu principal no overlay (atribuição a "Todos os menus" / menu predefinido). |
| 221 | Sermões e Estudos | `mod_custom` | `home-messages` | Conteúdo do slide "Mensagens" (HTML personalizado). |
| 107 | Últimos Artigos | `mod_articles_latest` | `position-1` | Lista "Últimos artigos" na barra lateral; `count=15`, cache 900s. |
| 184 | Login Support | `mod_loginsupport` | `sidebar` | Módulo de exemplo/apoio na barra lateral. |
| 80 | Author Menu | `mod_menu` | `position-1` | Não publicado. |
| 132 | Admin Menu - SEBLOD | `mod_menu` | `menu` | Não publicado. |

### 2.3 Menu e ligações fixas

- Item inicial: id `124` "Portão" → `view=category&layout=blog&id=18` (categoria de notícias).
- Subitens do Portão: id `201` "Artigos" (`view=featured`) e id `384` "Todas as Notícias e Artigos" (categoria 198).
- Rodapé: ligações fixas, por esta ordem: item de menu `123` (Ligação), item de menu `127` (Localização), artigo `5969` (Declaração de Fé) e item de menu `139` (FAQs); redes sociais fixas no `index.php` (Facebook, YouTube, X/Twitter).
- As ligações do rodapé a itens de menu dependem do item estar publicado (`published=1`), mas não precisam de estar no menu principal. Os itens `123` e `127` estão no menu `paginas-ocultas` ("Páginas Ocultas").
- Para tirar uma ligação do menu principal e manter no rodapé: no administrador, editar o item de menu e mudar o campo `Menu` para `Páginas Ocultas`. Não despublicar nem apagar (o rodapé deixaria de mostrar a ligação).
- Artigo "Reunião Zoom Online": id `24904`, categoria `170` ("Predica"), item de menu `388` ("Reunião Zoom", tipo oculto, SEF `/iqc/zoom`).
- Pesquisa do menu: formulário para `com_finder` (`option=com_finder&view=search`).

### 2.4 Dados e publicações

- **Artigos e devocionais do dia**: `getDayArticles` usa os **dois dias distintos mais recentes** com artigos publicados (não apenas hoje), com `publish_up` até 60 itens de base. No estado atual, os devocionais são publicados por volta das 23:02 UTC do dia anterior (categorias 57 Meditações; 65 e 36 Respigos).
- **Categoria das notícias**: por omissão id 18. Os artigos do dia usam todas as categorias publicadas de `com_content` exceto a categoria de notícias, salvo se `dailyCatid` estiver definido.
- **Último cartão fixo**: `getArticleById` valida `state=1`, janela de publicação e nível de acesso. Se o artigo não existir ou não estiver publicado/acessível, o cartão não é acrescentado (sem erro).
- **Consulta direta**: `getArticleById` usa `->select('a.*, c.title AS category_title')`. Não usar `quoteName(['a.*','c.title'], ...)` nessa consulta (a consulta falha e devolve `null`).
- **Caching**: o template não tem cache próprio; os módulos têm a sua cache. Depois de alterações, limpar a cache do Joomla (`cache/`).

### 2.5 Idiomas

Textos em `language/pt-PT` e `language/en-GB`, prefixo `TPL_NOTICIASDEVOCIONAIS_`. Ao criar uma chave nova, adicionar nos dois ficheiros `.ini` (e nos `.sys.ini` se for um parâmetro/descrição do formulário do template).

---

## 3. Instalação e atualização

### 3.1 Instalação pelo administrador (recomendada)

1. Confirmar que `noticiasdevocionais_template.zip` foi gerado depois da última alteração (ver 4.4).
2. Entrar no administrador do Joomla (`/iqc/administrator`).
3. `Sistema` → `Instalação` → `Extensões` → separador `Carregar pacote`.
4. Selecionar `noticiasdevocionais_template.zip` e instalar.
5. `Sistema` → `Estilos (Templates)` → confirmar que "Notícias Devocionais - Padrão" (`noticiasdevocionais`, id 24) está marcado como predefinido para o site.
6. Abrir as opções do estilo e preencher os parâmetros (ver 2.1).
7. Limpar a cache: `Sistema` → `Manutenção` → `Limpar cache`.

O zip contém os ficheiros do template na raiz (`templateDetails.xml`, `index.php`, …) e a pasta `media/`; o Joomla coloca o template em `templates/noticiasdevocionais` e os assets em `media/templates/site/noticiasdevocionais`. O mesmo zip serve para instalar de novo ou para atualizar (ver 3.3): o `templateDetails.xml` tem `method="upgrade"`.

### 3.2 Instalação manual (cópia de ficheiros)

No ambiente atual (Docker), o site está em `/var/www/html/iqc` dentro do contentor `joomla_web`; a pasta do projeto no anfitrião é a mesma instalação (por isso o template já está instalado). Para instalar noutro Joomla, copiar os ficheiros de `templates/noticiasdevocionais/` para `<raiz-do-joomla>/templates/noticiasdevocionais/` e o conteúdo de `media/` para `<raiz-do-joomla>/media/templates/site/noticiasdevocionais/`:

```bash
# Exemplo a partir deste repositório, com DESTINO = raiz do outro Joomla
DESTINO=/caminho/para/outro/joomla
cp -r templates/noticiasdevocionais "$DESTINO/templates/"
mkdir -p "$DESTINO/media/templates/site/noticiasdevocionais"
cp -r templates/noticiasdevocionais/media/* "$DESTINO/media/templates/site/noticiasdevocionais/"
```

Se o comando for executado no anfitrião e o site estiver num contentor, usar `docker exec joomla_web` com os caminhos `/var/www/html/iqc/...`.

Caso o estilo ainda não exista na base de dados, criar em `Sistema` → `Estilos (Templates)` → `Novo` → escolher `noticiasdevocionais` e marcar como predefinido. Em alternativa, inserir na tabela `fzvai_template_styles` (colunas `template='noticiasdevocionais'`, `home='1'`).

### 3.3 Atualizar o template (alterações locais → site)

O fluxo depende do local onde o template é editado.

**Caso A — neste ambiente local (Docker).** A pasta do projeto no anfitrião está montada no contentor (`/home/dbotas/web-server/htdocs` → `/var/www/html`). Logo, editar `templates/noticiasdevocionais/` já altera o site em `http://localhost:8081/iqc/`; não é preciso zip nem instalação. Passos:

1. Editar os ficheiros em `templates/noticiasdevocionais/`.
2. Se alterou CSS ou JS, copiar para a cópia servida (ver 4.1):
   ```bash
   cp templates/noticiasdevocionais/media/css/template.css media/templates/site/noticiasdevocionais/css/template.css
   cp templates/noticiasdevocionais/media/js/template.js  media/templates/site/noticiasdevocionais/js/template.js
   ```
3. Verificar a sintaxe (`php -l` no contentor) e validar o XML, se o alterou (ver 4.2).
4. Limpar a cache e abrir a página para confirmar:
   ```bash
   docker exec joomla_web sh -c 'rm -rf /var/www/html/iqc/cache/*'
   curl -s -o /tmp/home.html -w "%{http_code}\n" http://localhost:8081/iqc/
   ```
5. Reconstruir o zip (4.4) para que o pacote fique pronto para um site remoto.

**Caso B — site remoto (produção) ou outro Joomla.** Levar as alterações de duas formas:

- **B1. Pelo zip (recomendado):**
  1. Subir a versão em `templateDetails.xml` (`<version>1.0.0</version>` → ex.: `1.0.1`) para confirmar depois qual está instalado.
  2. Reconstruir `noticiasdevocionais_template.zip` (4.4).
  3. No administrador do site: `Sistema` → `Instalação` → `Extensões` → `Carregar pacote` → escolher o zip → instalar. O Joomla substitui os ficheiros do template e os de `media/templates/site/noticiasdevocionais`. O estilo existente (id 24), os parâmetros e as atribuições de menu mantêm-se.
  4. Confirmar a versão em `Sistema` → `Extensões` → `Gerir` (filtro `Template`).
  5. Limpar a cache (`Sistema` → `Manutenção` → `Limpar cache`) e abrir o site.
- **B2. Por cópia de ficheiros (FTP/Gestor de ficheiros):** copiar `templates/noticiasdevocionais/` para `<raiz>/templates/noticiasdevocionais/` e `templates/noticiasdevocionais/media/*` para `<raiz>/media/templates/site/noticiasdevocionais/`. Limpar a cache. Não é preciso alterar a base de dados.

**O que a atualização não faz:**

- Não apaga ficheiros que foram removidos do template; se apagou um ficheiro no local, apague-o também no site.
- Não altera os parâmetros do estilo nem os módulos/menus (ficam na base de dados). Parâmetros novos do `templateDetails.xml` aparecem com o valor de omissão.
- Não envia imagens do site, como o logótipo `images/logo_iqc_FC.png` ou imagens de artigos; essas estão fora do zip.
- No caso B1, se o formulário do template tiver chaves novas de idioma, a nova pasta `language/` é substituída; limpar a cache para os textos aparecerem.

### 3.4 Dependências do site

- Módulo na posição `menu` (ex.: id 12) para o menu principal; sem ele, o menu de reserva é usado automaticamente.
- Módulo `home-messages` (id 221) é opcional; sem ele, o slide usa a categoria `messagesCatid`.
- Módulo `position-1` (id 107) é opcional; sem ele, a lista de últimos artigos é gerada pelo template.
- `com_finder` para a pesquisa (opcional).
- Itens de menu ids `123`, `127`, `139` (publicados) e artigo `5969` (publicado e acessível) para as ligações do rodapé. Se faltarem, a ligação correspondente não aparece.

---

## 4. Manutenção

### 4.1 Alterações de estilo e scripts

O CSS e o JS têm **duas cópias** que devem ficar iguais:

- `templates/noticiasdevocionais/media/css/template.css` e `media/js/template.js` (fonte e conteúdo do zip)
- `media/templates/site/noticiasdevocionais/css/template.css` e `media/js/template.js` (cópia servida pelo site)

Depois de editar a fonte:

```bash
cp templates/noticiasdevocionais/media/css/template.css media/templates/site/noticiasdevocionais/css/template.css
cp templates/noticiasdevocionais/media/js/template.js  media/templates/site/noticiasdevocionais/js/template.js
```

Para CSS/JS, basta o Web Asset Manager (versão de cache) ou limpar a cache.

### 4.2 Verificações rápidas (Docker)

Não há PHP/MySQL no anfitrião; usar os contentores:

```bash
# Sintaxe PHP
docker exec joomla_web php -l /var/www/html/iqc/templates/noticiasdevocionais/index.php
docker exec joomla_web php -l /var/www/html/iqc/templates/noticiasdevocionais/helper.php
docker exec joomla_web php -l /var/www/html/iqc/templates/noticiasdevocionais/partials/card.php

# Validar XML do template
python3 -c "import xml.dom.minidom as m; m.parse('templates/noticiasdevocionais/templateDetails.xml')"

# Limpar cache
docker exec joomla_web sh -c 'rm -rf /var/www/html/iqc/cache/*'

# Verificar a página inicial (código HTTP e erros PHP)
curl -s -o /tmp/home.html -w "%{http_code}\n" http://localhost:8081/iqc/
grep -ci "warning\|fatal\|notice" /tmp/home.html
```

A base de dados acede-se com:

```bash
docker exec -i joomla_db sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" joomla_db' < consulta.sql
```

### 4.3 Tarefas comuns

- **Mudar o artigo fixo da grelha**: `Sistema` → `Estilos` → abrir "Notícias Devocionais - Padrão" → `Página inicial` → "Último cartão da grelha" (`dailyLastArticle`). Vazio = sem cartão fixo.
- **Mudar as categorias da grelha**: `dailyCatid` (múltipla). Vazio = todas exceto a de notícias.
- **Mudar a quantidade**: `dailyCount`, `newsCount`, `messagesCount`, `testimoniesCount`, `latestCount`.
- **Trocar o logótipo**: substituir `images/logo_iqc_FC.png` ou alterar `logoFile`.
- **Trocar o texto do rodapé**: parâmetro `footerText` (suporta `{year}` e `{sitename}`).
- **Adicionar uma ligação ao rodapé**: alterar o array em `index.php`. Cada entrada é `chave de idioma => ['menu' | 'article', id]`; usar `'menu'` para um item de menu (`menuItemLink`) ou `'article'` para um artigo (`articleLink`). Adicionar também a string no `.ini` (pt-PT e en-GB).
- **Mudar o artigo da Declaração de Fé**: alterar o id `5969` na entrada `TPL_NOTICIASDEVOCIONAIS_FOOTER_LINK_FAITH` em `index.php`.
- **Tirar uma ligação do menu principal sem a remover do rodapé**: em `Menus` → menu principal, abrir o item e mudar o campo `Menu` para `Páginas Ocultas`. Não despublicar nem apagar.
- **Alterar as categorias de mensagens/testemunhos**: parâmetros `messagesCatid` / `testimoniesCatid`.
- **Novo texto na interface**: adicionar a chave `TPL_NOTICIASDEVOCIONAIS_...` nos dois idiomas (pt-PT e en-GB) e usar `Text::_()`.
- **Alterar o menu**: editar os itens em `Menus` → menu principal; o overlay suporta dois níveis (o segundo é aberto pelo botão ao lado do item).

### 4.4 Reconstruir o pacote de instalação

O zip tem os seguintes 16 ficheiros (caminhos relativos):

```text
templateDetails.xml
component.php
index.php
joomla.asset.json
helper.php
error.php
offline.php
partials/theme-init.php
partials/card.php
language/pt-PT/tpl_noticiasdevocionais.sys.ini
language/pt-PT/tpl_noticiasdevocionais.ini
language/en-GB/tpl_noticiasdevocionais.sys.ini
language/en-GB/tpl_noticiasdevocionais.ini
media/css/template.css
media/images/template_thumbnail.png
media/js/template.js
```

```bash
python3 - <<'PY'
import zipfile
from pathlib import Path
src = Path('templates/noticiasdevocionais')
files = [
    'templateDetails.xml', 'component.php', 'index.php', 'joomla.asset.json',
    'helper.php', 'error.php', 'offline.php',
    'partials/theme-init.php', 'partials/card.php',
    'language/pt-PT/tpl_noticiasdevocionais.sys.ini',
    'language/pt-PT/tpl_noticiasdevocionais.ini',
    'language/en-GB/tpl_noticiasdevocionais.sys.ini',
    'language/en-GB/tpl_noticiasdevocionais.ini',
    'media/css/template.css', 'media/images/template_thumbnail.png',
    'media/js/template.js',
]
with zipfile.ZipFile('noticiasdevocionais_template.zip', 'w', zipfile.ZIP_DEFLATED) as z:
    for f in files:
        z.write(src / f, f)
PY
```

Se criar um ficheiro novo no template, adicioná-lo a `<files>` no `templateDetails.xml` e à lista acima.

### 4.5 Resolução de problemas

| Sintoma | Causa provável | Solução |
|---|---|---|
| Página inicial aparece em artigos/categorias sem item de menu | Item de menu "Portão" com `home=1` usado como Itemid de recurso | O `index.php` já valida `view` e `id` do item ativo; confirmar que o item de menu ativo tem `home` só o Portão. |
| Cartão fixo não aparece | Artigo não publicado, fora da janela de datas, sem acesso ou id errado | Confirmar o artigo e o parâmetro `dailyLastArticle`. |
| Menu sem subcategorias | Módulo de menu sem estrutura de 2 níveis | O JS cria o botão automaticamente e remove níveis 3+. |
| Imagens dos cartões em falta | Imagem externa (hotlink) ou ficheiro inexistente em `images/` | Alojar a imagem no site ou corrigir o caminho no artigo. Ex.: imagens de oradores de dezembro (`José_Carvalho_20DEZ26.jpg`, `Carlos_Oliveira_18DEZ26.jpg`, `Paulo_Ferreira_13DEZ26.jpg`) não existem em `images/` e dão 404. |
| Alteração ao CSS não aparece | Cópia em `media/templates/site/...` desatualizada ou cache | Copiar o CSS para `media/...` e limpar a cache. |
| Alteração local não aparece no site remoto | Zip não reconstruído ou ficheiros não copiados; cache | Reconstruir o zip e instalar de novo (3.3 B1) ou copiar os ficheiros (3.3 B2); limpar a cache. Confirmar a versão em `Extensões` → `Gerir`. |
| Lista "Últimos artigos" não atualiza | Cache do módulo 107 (900s) | Limpar a cache do Joomla ou reduzir `cache_time` do módulo. |

---

## 5. Notas e limitações conhecidas

- A validação feita até agora foi por HTTP/HTML e sintaxe PHP; não há browser/Chrome/Playwright neste ambiente, por isso o aspeto visual não foi revisto em ecrã real.
- O artigo 23686 tem uma imagem externa alojada em `https://horadeorar.com/...` (pode responder 406 a pedidos automáticos; não é problema do template).
- O template não tem ficheiro de configuração próprio; todos os dados vêm de parâmetros do estilo, de módulos e de `com_content`.
- O repositório não tem commits; as alterações estão apenas nos ficheiros locais.
