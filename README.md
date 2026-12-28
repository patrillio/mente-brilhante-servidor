# Mente Brilhante — Servidor de Atualizações

Repositório de conteúdo dos jogos da firma Mente Brilhante.
Os jogos conferem o manifesto de versão ao iniciar e baixam só o conteúdo novo (assets, dados, eventos e configs). O binário do jogo é publicado pela Google Play Store — nada de código executável por aqui.

## Estrutura

- `luminar/manifesto.json` — manifesto de conteúdo do Luminar: Guardiões das Clareiras
  - `luminar/patches/` — pacotes .pck só com assets/dados (sem scripts)
- `mente-brilhante/manifesto.json` — manifesto de conteúdo do Mente Brilhante

## Como atualizar

1. Subir o arquivo novo (patch/asset) na pasta do jogo.
2. No `manifesto.json` do jogo: adicionar nome + sha256 + tamanho em `arquivos` e somar +1 em `versao_conteudo`.
3. Publicar uma Release com a nova versão de conteúdo.
