# wdi.fit.assets

Mídia dos exercícios do WDI Fit, separada do app (`app.wdi.fit`):

- **GIFs e miniaturas** de cada exercício, servidos por URL (não vão dentro do app);
- **catálogo** (`catalog/catalog.json`) com nome, grupo, equipamento e músculos de cada exercício,
  que o app embute e usa para montar a lista;
- **servidor de desenvolvimento** que entrega os GIFs na rede local (porta 8090).

Não tem dependências: só Node.js 22.13 ou mais novo (ver `.nvmrc`).

## Pastas

| Pasta          | O que tem                                                         | Versionar? |
| -------------- | ----------------------------------------------------------------- | ---------- |
| `catalog-raw/` | GIFs (.wdig), miniaturas (.wdip) e o `inventario.wdi`            | Sim        |
| `media/`       | GIFs próprios do WDI (substituem os clássicos) — ver `media/README.md` | Sim   |
| `catalog/`     | `catalog.json` gerado por `npm run build`                         | Sim        |
| `scripts/`     | download, geração do catálogo, servidor e testes                  | Sim        |

> **Licença:** os GIFs e as miniaturas são de licença aberta. Os arquivos de trabalho do
> download (`catalog-raw/*.json` e `*.log`) ficam fora do git.

## Comandos

```bash
WDI_SOURCE_URL=<url> npm run download   # baixa GIFs e miniaturas para catalog-raw/ (retomável)
npm run protect      # GIFs → <hash>.wdig, miniaturas → <hash>.wdip, grava catalog-raw/inventario.wdi
npm run protect:restore  # desfaz: volta para <id>.gif e <id>.png
npm run build        # gera catalog/catalog.json a partir de catalog-raw/ e media/
npm run build:app    # o mesmo, e grava direto em ../app.wdi.fit/assets/catalog/
npm run serve        # serve catalog-raw/ (e media/ em /wdi/) em http://<seu-ip>:8090
npm test             # testes dos scripts (node --test)
```

## GIFs protegidos (.wdig + inventário)

Os GIFs de `catalog-raw/gifs` não ficam com o nome do exercício:

1. **Tabela de/para** — `catalog-raw/inventario.wdi` (texto, formato YAML, na mesma pasta que `gifs/` e `thumbs/`) liga cada exercício
   ao arquivo dele:

   ```yaml
   wdi:
     version: 1.0.0
     resource:
       abducao-de-quadril-com-cabo: 5f1c…e9.wdig
   ```

2. **Arquivo .wdig** — é o próprio GIF, com o nome trocado pelo hash SHA-256 do nome original
   (`<id>.gif`, 32 caracteres) e a extensão `.wdig`.

3. **Miniatura .wdip** — a miniatura (`thumbs/<id>.png`) recebe **o mesmo hash** do GIF do exercício,
   com a extensão `.wdip` (é o próprio PNG).

O app baixa o inventário primeiro, descobre o arquivo `.wdig` do exercício e, na hora de usar,
trata o arquivo como GIF (no celular salva com a extensão `.gif`; na web cria a imagem como GIF).

> Isso esconde os nomes e dificulta copiar os GIFs em massa, mas **não é criptografia**: quem
> baixar um `.wdig` e trocar a extensão vê o GIF.

## Como o app usa

- **Catálogo:** depois de `npm run build`, rode `npm run catalog:pull` no app (ou use
  `npm run build:app` aqui). O app reimporta o catálogo na próxima abertura.
- **GIFs em desenvolvimento:** com `npm run serve` ligado, o app busca os GIFs em
  `http://<ip-do-metro>:8090/` automaticamente (no celular, mesma rede Wi-Fi).
- **GIFs em produção:** publique `catalog-raw/gifs`, `catalog-raw/thumbs` e `media/` (no prefixo
  `wdi/`) numa CDN com HTTPS e configure `EXPO_PUBLIC_CATALOG_BASE_URL` no app.
