# Blog Pessoal

Blog técnico do Cristiano Raffi Cunha, publicado em [blog.cristianoprogramador.com](https://blog.cristianoprogramador.com).

Site estático feito com [Hugo](https://gohugo.io/), com layouts próprios que seguem a mesma identidade visual do [site principal](https://www.cristianoprogramador.com/) (mesmas cores, fontes, topo, rodapé e tom de texto). Deploy automático no GitHub Pages.

## Requisitos

- **Hugo** 0.146 ou superior (o build do GitHub Actions usa a 0.174.0). A versão padrão basta: não há Sass nem PostCSS.

No macOS:

```bash
brew install hugo
```

## Rodando local

```bash
hugo server -D
```

O `-D` inclui os rascunhos (`draft: true`). O site sobe em <http://localhost:1313>.

Para gerar os arquivos finais em `public/`:

```bash
hugo --minify
```

## Escrevendo um artigo

Cada artigo é um bundle em `content/posts/<categoria>/<slug>/index.md`, com as imagens em `images/` ao lado. Para criar um novo com o front matter padrão:

```bash
hugo new posts/arquitetura/meu-artigo/index.md
```

Campos do front matter:

| Campo | Uso |
| --- | --- |
| `title`, `date`, `lastmod` | Título e datas. `lastmod` aparece como "Atualizado em" quando é mais de um dia depois de `date`. |
| `description` | Aparece abaixo do título, na lista de artigos e nas metatags. Vale preencher sempre. |
| `categories`, `tags` | Categoria é o assunto amplo (Arquitetura, Segurança, C#...); tag é o recorte fino. |
| `images` | Caminho da capa, usado nas prévias de redes sociais (Open Graph). |
| `tableOfContents: true` | Mostra o sumário no início do artigo. |
| `math: true` | Carrega o KaTeX para equações (`$...$` e `$$...$$`). |
| `mermaid: true` | Renderiza blocos ```` ```mermaid ```` como diagramas, acompanhando o tema claro ou escuro. |

## Deploy

Todo push na `main` dispara o workflow [deploy.yml](.github/workflows/deploy.yml), que instala o Hugo, faz o build com `--minify` e publica no GitHub Pages. Também é possível disparar na mão pela aba Actions (`workflow_dispatch`).

O domínio customizado vem do arquivo [CNAME](CNAME). Se ele for removido do repositório, o Pages volta a servir no domínio padrão do GitHub.

## Estrutura

| Caminho | Conteúdo |
| --- | --- |
| [config/_default/hugo.toml](config/_default/hugo.toml) | baseURL, idioma, paginação, realce de código, saída `llms.txt` |
| [config/_default/params.toml](config/_default/params.toml) | nome, cargo, e-mail, links dos perfis, ids de verificação, do Clarity e do giscus |
| [config/_default/menus.toml](config/_default/menus.toml) | menu do topo e páginas do site principal listadas no rodapé |
| [layouts/](layouts/) | templates: `home`, `page` (artigo), `section`, `taxonomy`, `term`, `404` e as partials em `_partials/` |
| [layouts/_markup/](layouts/_markup/) | render hooks do Markdown: links externos em outra aba, imagens com dimensões, tabelas com rolagem |
| [assets/css/main.css](assets/css/main.css) | estilo do blog, com os mesmos tokens do site principal |
| [assets/css/chroma.css](assets/css/chroma.css) | realce de sintaxe (gerado com `hugo gen chromastyles`, estilos `github` e `github-dark`) |
| [static/fonts/](static/fonts/) | Saira Extra Condensed e Open Sans, as mesmas do site principal |

Os comentários usam [giscus](https://giscus.app): cada artigo vira uma discussion na categoria Announcements das Discussions deste repositório, e o iframe só carrega quando a pessoa chega ao fim do artigo. Não há cookie para quem só lê; para comentar é preciso entrar com o GitHub. O app giscus precisa estar instalado no repositório. Os ids ficam no bloco `[giscus]` do `params.toml`; para desligar, basta remover o bloco.
