# App de comissionamento — pacote comercial

Assets preparados para apresentar o app TECSCI em páginas comerciais sem
recriar ou alterar a interface do produto.

## Destaques

- `preview.jpg`: visão geral rápida do pacote.
- `images/app-iphone-stack.png`: composição transparente com três iPhones.
- `images/app-iphone-commissioning.png`: mockup principal, com a tela real de
  comissionamento.
- `video/app-iphone-demo.mp4`: demonstração em loop de comissionamento, controle
  local, operação remota, telemetria e atualização de firmware.
- `video/app-iphone-demo-poster.png`: poster do vídeo.
- `video/app-iphone-demo.metadata.json`: contrato técnico do vídeo.
- `images/tcu-product.png`: TCU isolada em fundo transparente.
- `images/tcu-in-field-refined.webp`: fotografia de campo refinada para uso
  institucional, com identidade visual e controles alinhados.
- `images/automation-panel-product.png`: painel industrial isolado em fundo
  transparente.
- `images/monitoring-operations-room.png`: ambiente real do sistema de
  monitoramento.

As telas em `images/screens/` foram capturadas do build Flutter real do app, em
viewport móvel. O vídeo preserva essas capturas sem alterar textos, estados ou
componentes. Os capítulos de operação remota e telemetria usam visualizações
vetoriais funcionais, renderizadas em código a partir dos fluxos implementados
no aplicativo; elas não são apresentadas como capturas literais.

O aparelho metálico do vídeo, os gestos, os indicadores e as transições são
gerados de forma determinística por `scripts/render-app-showcase.mjs`. Os
mockups PNG legados continuam usando a moldura neutra original descrita no
manifesto.

## Regeneração do vídeo

Requisitos:

- Node.js 20.9 ou superior;
- FFmpeg disponível no `PATH`;
- dependências do site instaladas.

Na raiz do projeto:

```bash
npm run media:app
```

O renderizador usa `sharp` para rasterizar cada quadro e FFmpeg para codificar
H.264 com perfil de cor compatível com navegadores. O comando atualiza o MP4, o
poster e o arquivo de metadados no mesmo diretório.

## Exemplo de vídeo

```html
<video
  autoplay
  loop
  muted
  playsinline
  poster="/assets/app-comissionamento/video/app-iphone-demo-poster.png"
>
  <source
    src="/assets/app-comissionamento/video/app-iphone-demo.mp4"
    type="video/mp4"
  />
</video>
```

## Observações de uso

- Prefira os PNGs de produto sobre fundos claros ou neutros.
- `app-iphone-stack.png` funciona melhor em seções horizontais.
- Os mockups individuais funcionam bem em cards, páginas de produto e
  transições de scroll.
- O vídeo tem 16 segundos, 1080 × 1350, 30 fps, H.264, sem áudio e está
  preparado para autoplay.
