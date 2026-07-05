---
status: current
last_reviewed: 2026-07-05
description: Referencia das flags patchadas em ApplicationStorage.json e fingerprint.db, mais os hex IDs driver-side do nvidiaProfileInspector (NPI)
---

# Referencia — Flags da NVIDIA App e IDs driver-side (NPI)

Fatos crus sobre o que o DLSS Override+ altera. Para o *porque*, ver [HOW_IT_WORKS.md](../explanation/HOW_IT_WORKS.md).

## Flags em `ApplicationStorage.json`

Arquivo: `%LOCALAPPDATA%\NVIDIA Corporation\NVIDIA app\NvBackend\ApplicationStorage.json`.
Uma entrada por jogo detectado. O driver le este arquivo pra decidir quais toggles de override mostrar na UI.

| Chave | Valor aplicado | Efeito | Hardware |
|---|---|---|---|
| `Disable_FG_Override` | `false` | DLSS Frame Generation override | RTX 40 / 50 |
| `Disable_RR_Override` | `false` | DLSS Ray Reconstruction override | Todas RTX |
| `Disable_SR_Override` | `false` | DLSS Super Resolution override | Todas RTX |
| `Disable_RR_Model_Override` | `false` | Selecao do modelo RR (Transformer) | Todas RTX |
| `Disable_SR_Model_Override` | `false` | Modelo SR (Preset J / K / Transformer) | Todas RTX |
| `DLSS_Override_No_OPS` | `false` | Permite override sem perfil cloud OPS | — |
| `IsMultiGPUInferenceAllowed` | `true` | Multi-Frame Generation 3x / 4x / 6x | RTX 50 |
| `PinnedSLVersion` | (opcional) | Atualiza o pin da Streamline SDK por jogo | — |

As mesmas flags sao espelhadas em `fingerprint.db` (template XML cloud-seed), senao a NVIDIA App
re-aplica os defaults a cada jogo recem-fingerprintado.

## Limites de hardware (independem das flags)

- MFG 3x/4x/6x — so RTX 50
- DLSS-FG 2x — RTX 40 e 50
- Super Resolution + Ray Reconstruction — todas RTX
- Presets M / L (FP8 Transformer, DLSS 4.5) — so RTX 40/50; em RTX 20/30 fique no Preset K (sem hardware FP8)

O runtime limita ao que o hardware suporta, mesmo com a flag ligada.

## IDs driver-side (nvidiaProfileInspector)

Ficam no banco de perfis do driver, NAO em `ApplicationStorage.json`. Usar o
[nvidiaProfileInspector](https://github.com/Orbmu2k/nvidiaProfileInspector). O botao in-app
"Driver-side overrides (NPI)" mostra a tabela completa.

| Hex ID | Setting | Valores |
|---|---|---|
| `0x104D6667` | DLSS-MFG Fixed Frame Generation Count | 0=N/A, 1=2x, 2=3x, 3=4x, 4=5x, 5=6x |
| `0x10562D0F` | DLSS-MFG Dynamic Frame Generation Count | 0=N/A, 2=ate 2x, 3=3x, ..., 6=6x |
| `0x10E41DF3` | DLSS-SR Forced Preset Letter | 5=E, 6=F, 0xA=J, 0x00FFFFFF=K (DLSS 4) |
| `0x10E41DF4` | DLSS-SR Force all levels to DLAA | 0=Off, 1=On |
| `0x10E41DF7` | DLSS-RR Forced Render Preset | seletor de preset |
