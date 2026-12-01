# HypeTv · downloads

Os apps e instaladores do HypeTv, para baixar. O jeito mais fácil é pela página **Apps** do site, que mostra o
arquivo certo para o seu aparelho: **https://hypetvbr.com/apps**

Os arquivos ficam no release [`apps`](../../releases/tag/apps):

| Arquivo | Para quê |
|---|---|
| `HypeTv.apk` | Android (TV Box, Fire TV, Google TV e celular) |
| `Instalar-HypeTv-Samsung.zip` | Instalador para Windows que coloca o app numa TV Samsung |
| `Instalar-HypeTv-LG.zip` | Instalador para Windows que coloca o app numa TV LG (modo desenvolvedor) |
| `Instalar-HypeTv-LG-Antigas.zip` | O mesmo, para LG de 2018 e 2019 |
| `Instalar-HypeTv-LG.sh`, `Instalar-HypeTv-LG-Antigas.sh` | Os instaladores da LG para Linux |
| `HypeTv-lg.ipk`, `HypeTv-lg-antiga.ipk` | Só o app da LG, para instalar à mão |
| `Instalar-HypeTv-Roku.zip`, `Instalar-HypeTv-Roku.sh` | Instalador da Roku para Windows e para Linux |
| `Instalar-HypeTv-Roku.apk` | O instalador da Roku como app de Android |
| `HypeTv-roku.zip` | Só o app da Roku, para instalar à mão na página da Roku |

O HypeTv é um player: não vem com nenhum canal, filme ou série. Você usa a sua própria lista.

## Publicar uma versão nova

Coloque o arquivo em `publicar/` (com o nome do release, ex. `publicar/HypeTv.apk`) e faça push na `main`: o workflow
`.github/workflows/publicar.yml` envia para o release `apps`, por cima do arquivo com o mesmo nome, e os links do site
continuam os mesmos. (Do monorepo, `bun tv/downloads.ts` faz o mesmo direto, com o `gh` logado.)
