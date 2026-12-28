# Academias parceiras

O app (Perfil → Academias parceiras) lê `academias.json` pela internet cada vez que a tela abre.
Para incluir, mudar ou tirar uma academia, basta alterar este arquivo, colocar as imagens em
`imagens/` e publicar (commit e push). Não precisa de versão nova do app.

| Campo            | Obrigatório | O que é                                                                          |
| ---------------- | ----------- | -------------------------------------------------------------------------------- |
| `id`             | sim         | Identificador único, sem espaços nem acentos (ex.: `lafit-prea`)                 |
| `nome`           | sim         | Nome da academia                                                                 |
| `imagemQuadrada` | sim         | Imagem da lista (3 por linha). Quadrada, de preferência 720 × 720 px             |
| `imagemVertical` | sim         | Banner grande, na vertical de celular. De preferência 1080 × 1920 px             |
| `somenteImagem`  | não         | `true`: a lista mostra só a imagem. `false` (padrão): mostra a imagem e os nomes |
| `outroNome`      | não         | Segunda linha embaixo do nome (cidade, unidade, slogan)                          |
| `ativo`          | não         | `false` esconde a academia sem apagar os dados (padrão: `true`)                  |
| `corFundo`       | não         | Cor em volta das imagens, no formato `#RRGGBB` (padrão: preto)                   |
| `endereco`       | não         | Aparece no banner e é usado no "Abrir no mapa"                                   |
| `mapa`           | não         | Link `https` do mapa. Vazio: o app pesquisa pelo nome e endereço                 |
| `whatsapp`       | não         | Com DDI e DDD, só números (ex.: `5588999999999`)                                 |
| `telefone`       | não         | Com DDD (ex.: `(88) 99999-9999`)                                                 |
| `instagram`      | não         | Só o usuário (ex.: `wdifit.app`)                                                 |
| `site`           | não         | Link começando com `https://`                                                    |

- Campo vazio não aparece no app: sem `whatsapp`, por exemplo, não há o botão do WhatsApp.
- Ao trocar uma imagem, use um **nome de arquivo novo** e atualize o JSON: o celular guarda a
  imagem antiga pelo nome.
- `npm test` confere se o JSON está certo e se as imagens existem.
