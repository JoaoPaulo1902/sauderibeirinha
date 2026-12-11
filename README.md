# SaúdeRibeirinha — Artigo científico

Artigo **SaúdeRibeirinha: Um Aplicativo de Apoio à Saúde em Comunidades Rurais e Ribeirinhas de Bragança (PA)**, desenvolvido no contexto do IFPA — Campus Bragança.

O artigo apresenta a proposta de um aplicativo móvel offline-first de apoio à saúde em comunidades rurais e ribeirinhas.

## Estrutura

- `Artigo.tex`: documento principal em LaTeX.
- `Figuras/`: figuras e diagramas em PDF.
- `Tabelas/`: imagem de tabela.
- `Referencias/`: arquivo bibliográfico.
- Arquivos `.sty`, `.bst` e `sbgames_info.tex`: componentes do projeto original.

## Compilação

No Overleaf, importe o projeto e selecione `Artigo.tex` como documento principal. Localmente, com uma distribuição LaTeX instalada e as dependências necessárias, execute:

```bash
latexmk -pdf Artigo.tex
```

O artigo original contém uma seção de bibliografia escrita no próprio arquivo `.tex`. Os arquivos bibliográficos originais também foram preservados.

## Versionamento

Os arquivos-fonte e as figuras fazem parte do repositório. Arquivos auxiliares de compilação são ignorados pelo Git.
