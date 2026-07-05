---
status: current
last_reviewed: 2026-07-05
description: Por que o app patcha dois arquivos (ApplicationStorage.json + fingerprint.db) e por que trava um deles como read-only
---

# Explanation — Como funciona (e por que dois arquivos)

A NVIDIA App guarda o estado de DLSS por jogo em dois arquivos sincronizados:

1. **`ApplicationStorage.json`** — estado vivo, uma entrada por jogo detectado. O driver le
   isto pra decidir quais toggles de override mostrar na UI.
2. **`fingerprint.db`** — template XML cloud-seed. A NVIDIA App usa pra popular o estado inicial
   de um jogo quando ele e fingerprintado pela primeira vez.

## Por que patchar os dois

- So o JSON: os jogos ja existentes ganham os toggles, mas cada jogo NOVO fingerprintado depois
  volta com os defaults (override desligado).
- So o db: nao muda o estado dos jogos ja detectados.

Patchando os dois, jogos atuais ganham override na hora e jogos futuros ja nascem com override ligado.
Isso vem do prior art em PowerShell do JPersson77, que documentou o truque do mirror no `fingerprint.db`.

## Por que a trava read-only

Depois de patchar, o app pode marcar `ApplicationStorage.json` como read-only. Isso impede a
NVIDIA App de reverter silenciosamente suas mudancas quando sincroniza com o banco de perfis cloud
da NVIDIA. O trade-off: enquanto esta read-only, a NVIDIA App nao consegue fingerprintar jogos novos —
por isso o workflow de jogo novo pede "Make Writable" antes (ver [NEW_GAME_WORKFLOW.md](../how-to/NEW_GAME_WORKFLOW.md)).

## O que o app NAO faz

Nao toca em arquivos de jogo, nao injeta em processo nenhum e e invisivel pra anti-cheat. As flags
que ele vira sao as mesmas que a UI da NVIDIA App vira — so que em todos os jogos de uma vez.
