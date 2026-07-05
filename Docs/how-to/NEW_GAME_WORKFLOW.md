---
status: current
last_reviewed: 2026-07-05
description: O que fazer quando instala um jogo novo para que ele tambem herde os overrides de DLSS
---

# How-to — Instalei um jogo novo, e agora?

Rode o DLSS Override+ uma vez e os overrides "grudam". So precisa re-rodar quando:

- Instala um jogo novo (a NVIDIA App nao consegue fingerprintar enquanto o arquivo esta read-only)
- A NVIDIA App atualizou e reverteu suas mudancas (o app detecta isso via SHA-256)

## Passos para um jogo novo

1. Abra o DLSS Override+
2. Clique **Make Writable** (destrava o `ApplicationStorage.json`)
3. Abra a NVIDIA App e deixe ela detectar o jogo novo
4. De volta no DLSS Override+, clique **Process File**
5. Clique **Restart NVIDIA Services**

Pronto — o jogo novo passa a ter os toggles de override ligados. Por que o passo de read-only
importa esta em [HOW_IT_WORKS.md](../explanation/HOW_IT_WORKS.md).
