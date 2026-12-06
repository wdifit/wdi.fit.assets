# GIFs próprios do WDI Academia

Animações criadas por nós (por exemplo, com IA a partir da nossa modelo) que substituem as
animações clássicas do catálogo. Quando um exercício tem GIF aqui, a tela do exercício mostra
o **Novo** como principal e o antigo na aba **Clássico**.

Diferente de `catalog-raw/`, esta pasta **é versionada**: o conteúdo é nosso. Antes de publicar,
confira os termos de uso da ferramenta de IA usada (uso comercial e direitos sobre o resultado).

## Como adicionar

1. Descubra o id do exercício (é o final da URL da tela do exercício, ou o campo `id` em
   `catalog/catalog.json`). Ex.: `aducao-do-quadril-com-cabo`.
2. Salve a animação como `media/gifs/<id>.gif` (ou `.webp` animado).
3. Opcional: salve a miniatura (primeiro quadro) como `media/thumbs/<id>.png` (ou `.jpg`/`.webp`).
   Sem ela, as listas continuam mostrando a miniatura clássica.
4. Nesta pasta (wdi.fit.assets), rode `npm run build` e, no app, `npm run catalog:pull`.
   O app reimporta o catálogo sozinho na próxima abertura.
5. Em desenvolvimento, `npm run serve` (aqui) serve estes arquivos em `http://<host>:8090/wdi/...`.
   Em produção, envie a pasta para a CDN sob o prefixo `wdi/` (mesma URL base dos clássicos).

## Especificação recomendada

| Item          | Valor                                               |
| ------------- | --------------------------------------------------- |
| Formato       | GIF ou WebP animado, em loop contínuo               |
| Proporção     | 1:1 (quadrado), de 480×480 a 720×720 px             |
| Duração       | 2 a 4 s por repetição completa (ida e volta)        |
| Fundo         | Claro e liso (branco ou creme), sem texto           |
| Tamanho       | Até ~2 MB (prefira WebP se o GIF ficar grande)      |
| Enquadramento | Corpo inteiro e o equipamento visíveis, câmera fixa |

## Prompt de exemplo (ferramenta de imagem → vídeo)

> Animação em loop, estilo ilustração digital semi-realista, da mesma personagem da imagem de
> referência (rabo de cavalo castanho, top e short brancos), executando **adução do quadril no
> cabo**: em pé, de lado para a polia baixa, tornozeleira presa na perna de dentro, mão apoiada
> na torre; a perna presa cruza à frente da perna de apoio de forma controlada e volta devagar.
> Tronco ereto, sem balanço. Câmera fixa em vista frontal, corpo inteiro e a polia visíveis,
> fundo creme liso, sem texto. Movimento contínuo de ~3 segundos, primeiro e último quadro
> iguais para o loop.

Depois de gerar o vídeo, converta para GIF/WebP quadrado (por exemplo, com `ffmpeg`) e recorte o
loop para que o primeiro e o último quadro coincidam.
