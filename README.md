# TechNova Solutions — Portal Institucional

Projeto desenvolvido nas **Sprints 1 e 2** da disciplina de Linguagem de Marcação (LIMA), seguindo o wireframe de média fidelidade ([figma.png](figma.png)).

## Estrutura do Projeto

```text
tech-nova-sophia/
├── index.html          # Estrutura semântica HTML5 completa
├── css/
│   └── style.css       # Folha de estilos CSS3 (Box Model, Grid/Flexbox, Sticky, Scroll Snap)
├── img/                # Imagens otimizadas em formato .webp
├── figma.png           # Wireframe de média fidelidade
└── README.md           # Documentação do projeto
```

## Funcionalidades Implementadas

### Sprint 1 — Planejamento e Estrutura Semântica HTML5
- Metadados de SEO (`charset`, `viewport`, `description`) e comentários estruturados por seção.
- Cabeçalho (`<header>`) com navegação por âncoras (`#inicio`, `#sobre`, `#servicos`, `#blog`, `#contato`).
- Hero Section (`<section id="inicio">`) com único `<h1>`, CTA e galeria de destaques com `<figure>` e `<figcaption>`.
- Seção **Sobre nós & Equipe** (`<section id="sobre">`) com história institucional (`<strong>`, `<em>`), cards de Missão/Visão/Valores e grade de 4 especialistas em `<article>`.
- Seção **Catálogo de Serviços** (`<section id="servicos">`) com 3 cards de soluções e tabela comparativa (`<table>`, `<caption>`, `<thead>`, `<tbody>`, `<tfoot>`, `scope`, `rowspan` e `colspan`).
- Seção **Blog & Central de Notícias** (`<section id="blog">`) com campo de busca (`type="search"`), categorias e 3 artigos com `<time>`.
- Seção **Contato & Localização** (`<section id="contato">`) com formulário acessível (`<fieldset>`, `<legend>`, `<label for="...">`, validação nativa) e `<aside>` com mapa e `<address>`.
- Rodapé (`<footer>`) com links úteis, redes sociais e âncora `<a href="#topo">Voltar ao Topo</a>`.

### Sprint 2 — Otimização Gráfica (WebP/SVG) e Estilização CSS3
- Imagens convertidas e otimizadas para **`.webp`** na pasta `img/` com `alt`, `width`, `height` e `object-fit: cover`.
- Vetores **SVG inline** para o logotipo, ícones de serviços, lupa de busca e ícones sociais com estilização `fill`/`stroke` no `:hover`.
- Menu fixo no topo (`position: sticky; top: 0; z-index: 1000`).
- Carrossel Hero com `scroll-snap-type: x mandatory`.
- Badges de categoria flutuantes no blog (`position: relative` + `position: absolute`).
- Tabela com `border-collapse: collapse`, efeito zebrado (`:nth-child(even)`) e destaque `:hover`.
- Gradientes (`linear-gradient`), microinterações (`transition`, `transform`) e estados `:focus` no formulário.

## Validação W3C

Após publicar no GitHub Pages (`Settings > Pages > Branch: main`):
- **W3C Markup Validator (HTML):** validar a URL pública em `https://validator.w3.org/` (0 erros).
- **W3C CSS Validator:** validar a URL pública em `https://jigsaw.w3.org/css-validator/` (0 erros).
