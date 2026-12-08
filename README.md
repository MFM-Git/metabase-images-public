# Imagens públicas do Metabase da MFM

Imagens usadas nos painéis do Metabase do Grupo MFM, guardadas num repositório público para o Metabase poder exibi-las pelo endereço do arquivo.

| Campo | Valor |
|---|---|
| Cliente | Grupo MFM |
| Tipo | acervo |
| Situação | acervo, só consulta |
| No ar | não publicado (as imagens são lidas direto do GitHub) |
| Versão | [última release](https://github.com/MFM-Git/metabase-images-public/releases/latest), no padrão `vX.Y.Z` |
| Deploy | sem tag de deploy |

## Como publicar

### Versões e tags

Cada versão é uma tag anotada `vX.Y.Z` com uma release no GitHub, com as notas geradas pelos PRs. Correção sobe o último número, novidade o do meio e mudança que quebra o uso, o primeiro.

## Estrutura

| Pasta | Para quê |
|---|---|
| `expedicao(stermax)/` | ícones e capas dos cartões do painel de expedição da Stermax (separação, coleta, nota fiscal e atrasos) |

## Cuidados

O repositório é público: não coloque aqui nada além das imagens dos painéis. Renomear ou mover uma imagem quebra o cartão do Metabase que aponta para ela.
