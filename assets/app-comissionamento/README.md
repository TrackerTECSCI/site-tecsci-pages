# App de comissionamento — pacote comercial

Assets preparados para apresentar o app TECSCI em páginas comerciais sem
recriar ou alterar a interface do produto.

## Destaques

- `preview.jpg`: visão geral rápida do pacote.
- `video/app-flow.mp4`: gravação do app em uso real — início, frota, mapa,
  telemetria e comandos de uma TCU — sem moldura, na proporção da tela do
  celular com a faixa da barra de status.
- `video/app-flow-poster.jpg`: quadro de espera do vídeo.
- `images/app-iphone-stack.png` e `images/app-iphone-*.png`: mockups legados,
  com a moldura antiga; não são usados pelo site.
- `images/tcu-product.png`: TCU isolada em fundo transparente.
- `images/tcu-in-field-refined.webp`: fotografia de campo refinada para uso
  institucional.
- `images/automation-panel-product.png`: painel industrial isolado em fundo
  transparente.
- `images/monitoring-operations-room.png`: ambiente real do sistema de
  monitoramento.

## Como o site apresenta os vídeos

O app usa o aparelho tridimensional em `src/three/handset.ts`. A gravação
recebe a barra de status na textura da tela. Sem WebGL, o vídeo aparece
diretamente na página. O menu de ações é o último passo operacional do vídeo.
O comando e a confirmação ao lado dele são uma simulação local independente.

Os arquivos de reprodução em `public/media/campaign` foram derivados do
vídeo original. Para reproduzir as variantes do app, execute na raiz do site.

```powershell
ffmpeg -i public/assets/app-comissionamento/video/app-flow.mp4 -vf "scale=648:1488:flags=lanczos,setsar=1,fps=24" -an -c:v libx264 -crf 19 -g 48 -movflags +faststart public/media/campaign/app-small.mp4
ffmpeg -i public/assets/app-comissionamento/video/app-flow.mp4 -vf "scale=648:1488:flags=lanczos,setsar=1,fps=24" -an -c:v libvpx-vp9 -row-mt 1 -cpu-used 5 -crf 25 -b:v 0 -g 48 public/media/campaign/app-small.webm
```

O NCU Web continua no notebook renderizado pelo Cycles em
`src/components/screen-showcase.tsx`. O vídeo é encaixado em perspectiva.
Os capítulos das duas gravações estão em `app-showcase.tsx` e
`scada-showcase.tsx`. Confira os tempos e gere novamente os arquivos de
reprodução ao trocar as gravações.

### Molduras legadas e notebook

```bash
blender -b --python scripts/devices/render_devices.py -- <pasta de saída> 300
```

O script modela o celular e o notebook (genéricos, sem marca), renderiza os
dois PNG e grava `devices.json` com os cantos da tela em pixels. Passe um
caminho absoluto de saída. Depois recorte as margens, converta para WebP e
atualize `image` e `screen` em `screen-showcase.tsx`. Se o arquivo mantiver o
mesmo nome, o cache do otimizador de imagens do Next pode servir a versão
antiga; troque o nome ou limpe `.next/cache/images`.

## Regravar os vídeos

Os dois vídeos são gravados do produto de verdade, ligado a uma usina em
operação no ambiente de simulação do `server-tcu-golang`.

1. Suba a simulação isolada, a partir do `server-tcu-golang` (API em
   `127.0.0.1:18087`, volumes próprios):

   ```bash
   SIM_SCENARIO=small SIM_TCU_COUNT=48 SIM_GATEWAY_COUNT=2 docker compose -p tecsci-showcase --env-file .env.dev -f docker-compose.sim.yml -f <site>/scripts/app-showcase/sim.override.yml up -d --build app simulator
   ```

2. Gere a planta da usina e aplique nomes e posições das TCUs no banco
   `stemis` da simulação:

   ```bash
   python scripts/app-showcase/make-plant-layout.py <pasta>
   ```

   O script grava `plant-layout.json` (copie para `public/` do NCU Web, que o lê
   para desenhar mesas e relevo) e `plant-layout.sql`.
3. Instale a ferramenta de captura sem alterar o `package.json`:

   ```bash
   npm i --no-save puppeteer-core
   ```

### NCU Web

Sirva o `master` do NCU Web com `VITE_APP_URL_API=http://127.0.0.1:18087/api/v1.0/`
e `VITE_APP_URL_WS=ws://127.0.0.1:18087/ws` em `vite --port 8118` (a origem
liberada pela API). Entre uma vez e grave:

```bash
TARGET_URL=http://127.0.0.1:8118/ VIEWPORT=1600x1000@1 SIM_ENV_FILE=<server-tcu-golang>/.env.dev node scripts/app-showcase/capture.mjs scripts/app-showcase/steps-ncu-connect.json
```

```bash
TARGET_URL=http://127.0.0.1:8118/ VIEWPORT=1600x1000@1 node scripts/app-showcase/capture.mjs scripts/app-showcase/steps-ncu-video.json
```

### App

Gere o build web do app (`flutter build web --release`, com o Flutter exigido
pelo `pubspec.yaml`), aponte `APP_WEB_DIR` para `build/web` e pare o servidor do
NCU Web, que usa a mesma porta. Conecte o app à usina uma vez e grave:

```bash
VIEWPORT=393x852@2 SIM_ENV_FILE=<server-tcu-golang>/.env.dev node scripts/app-showcase/capture.mjs scripts/app-showcase/steps-connect.json
```

```bash
VIEWPORT=393x852@2 node scripts/app-showcase/capture.mjs scripts/app-showcase/steps-app-video.json
```

### Codificação

As gravações saem em WebM na pasta `.capture-profile/shots/`. O site usa MP4
H.264 sem áudio:

```bash
ffmpeg -i app-demo.webm -filter_complex "[0:v]split[a][b];[a]crop=iw:2:0:0,scale=786:100:flags=neighbor[top];[top][b]vstack,setsar=1,fps=30,format=yuv420p" -an -c:v libx264 -preset slow -crf 25 -movflags +faststart app-flow.mp4
```

```bash
ffmpeg -i ncu-web-demo.webm -t 22.3 -vf "scale=1280:800:flags=lanczos,fps=30,format=yuv420p" -an -c:v libx264 -preset slow -crf 26 -movflags +faststart ncu-web-flow.mp4
```

No vídeo do app, o filtro acrescenta no topo a faixa da barra de status,
repetindo a cor da primeira linha de cada quadro.

### O que a captura faz por conta própria

`scripts/app-showcase/capture.mjs` documenta as variáveis e o formato dos
passos. Vale saber que ele:

- bloqueia a varredura de rede que o app faz ao abrir, para que nenhuma
  sondagem saia da máquina;
- leva o endereço da usina até a simulação por uma regra de resolução do
  navegador, sem recompilar o app;
- desenha um círculo em cada toque ou clique durante a gravação;
- oculta, no vídeo do NCU Web, o aviso de uma rota que a versão simulada do
  servidor não tem.
