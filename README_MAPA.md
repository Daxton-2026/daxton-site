# Mapa do site daxton.com.br

Atualizado em 09/12/2026. Regra: **`public/` = em operação (publicado). Desenvolvimento = ramo do Git, com endereço de teste do Vercel.**
Padrão de nome: `divisao-marca-tipo-nome.html`. Status fica na pasta/ramo, não no nome.
Imagens: `public/marcas/bonfiglioli/`, `public/marcas/csm/` e `public/marcas/real-escadas/` (uma pasta por marca). Os endereços antigos de imagem têm redirect permanente.

## Em operação (`public/`)

| Divisão | O que é | Arquivo | URL pública |
|---|---|---|---|
| Transversal | Home Daxton | `public/index.html` | `/` |
| Transversal | Links (estilo linktree) | `public/transversal-links.html` | `/links` |
| Indústria | Página Bonfiglioli | `public/industria/bonfiglioli/industria-bonfiglioli-pagina.html` | `/bonfiglioli` |
| Indústria | Configurador 300M (geral e elevação) | `.../industria-bonfiglioli-configurador-300m.html` | `/configurador` |
| Indústria | Configurador ACF | `.../industria-bonfiglioli-configurador-acf.html` | `/configurador-acf` |
| Indústria | Configurador VFW | `.../industria-bonfiglioli-configurador-vfw.html` | `/configurador-vfw` |
| Indústria | Configurador Guinchos (gerado por `assemble.py`, não editar o HTML) | `.../industria-bonfiglioli-configurador-guinchos.html` | `/configurador-guinchos` |
| Varejo | Página CSM | `public/varejo/csm/varejo-csm-pagina.html` | `/csm` |
| Varejo | Catálogo CSM 2026 | `public/varejo/csm/varejo-csm-catalogo-2026.pdf` | `/catalogo-csm-2026.pdf` |
| Varejo | Real Escadas (parada por ora, nomes antigos de propósito) | `public/real-escadas.html` | `/real-escadas` |

## Em desenvolvimento (ramos do Git, não estão no `main`)

| Ramo | O que é | Divisão | Situação em 09/12/2026 |
|---|---|---|---|
| `app-teste` | App "Dimensionar" (PWA, `/app/`) | Indústria | Último commit 28/10; 127 commits atrás do `main`; tem `/app/fotos/` referenciado e inexistente |
| `configurador-equivalencia` | Configurador de Equivalência SEW → Bonfiglioli (página, rewrite e card) | Indústria | 1 commit à frente, 40 atrás do `main` |
| `elevacao-v2` | Nada à frente do `main` | Indústria | Já incorporado: candidato a apagar |

## Arquivo (`_arquivo/`, não publicado)

`industria-bonfiglioli-configuradores-indice.html`: página antiga de índice dos configuradores; o redirect `/configuradores` → `/bonfiglioli#ferramenta` a tornou inalcançável.

## Arquivo morto

- `_arquivo/videos-home/`: vídeo antigo da home (jun/2026) e vídeo novo (out/2026, usado só nas branches `app-teste` e `configurador-equivalencia`). Fora do site por decisão de 09/12/2026; para voltar, mover para `public/` e referenciar no `index.html`.
