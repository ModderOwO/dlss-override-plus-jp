---
status: current
last_reviewed: 2026-07-05
description: Como escolher presets DLSS 4.5 (K/M/L), configurar dlsstweaks.ini e ajustes in-game para Star Citizen
---

# How-to — Tuning DLSS 4.5 no Star Citizen

Meta atual da comunidade (Reddit / Spectrum), baseada em teste extensivo. Para a referencia
de flags, ver [NVIDIA_APP_FLAGS.md](../reference/NVIDIA_APP_FLAGS.md).

## Com DLLs DLSS 4.5 (mais recentes)

| Cenario | Preset | Quando usar |
|---|---|---|
| DLAA (qualidade nativa max) | K | RTX 4080/4090 — anti-aliasing perfeito, joga a carga na GPU pra evitar gargalo de CPU |
| DLSS Quality / Balanced | K | Melhor imagem — Preset K (Transformer DLSS 4.0) e o default/melhor da NVIDIA pra Quality/Balanced |
| DLSS Performance | M | Quando precisa de FPS — Transformer 2a geracao afinado pra Performance; corrige shimmering de naves distantes |
| DLSS Ultra Performance | L | Max FPS (ex.: 4K) — Transformer 2a geracao afinado pra Ultra Performance |

> Vale testar Preset L vs M (DLSS 4.5): tem menos shimmering e ghosting que os antigos.
> Teste os dois no seu rig. Resultado atual bom com DLSS Quality + Preset L, mas teste M tambem
> e fique com o que rodar/ficar melhor. A tabela acima e o mapping oficial da NVIDIA; na pratica, experimente.

## Com DLLs antigas (DLSS 3.7 / 3.8)

| Cenario | Preset | Nota |
|---|---|---|
| Upscaling | E | Antigo padrao-ouro — melhor clareza de movimento, controla ghosting |
| DLAA | C | Menor ghosting absoluto |

## `dlsstweaks.ini`

```ini
[DLSS]
ForceDLAA = true
OverrideAutoMultiple = true
OverrideAppId = true

[DLSSPresets]
DLAA = K            ; na v3.7 use C
Quality = K         ; na v3.7 use E
Balanced = K
Performance = M     ; Preset M e afinado pra Performance
UltraPerformance = L ; Preset L e afinado pra 4K Ultra Performance
```

## Ajustes in-game

- Upscale Tech: Transformer (nao "Legacy")
- Smooth Motion: ON (exige Windows HAGS ligado)
- V-Sync: OFF — deixe o G-Sync do monitor cuidar (relatos de +30 FPS so com essa mudanca)

O passo mais esquecido e o de maior impacto e ligar o Smooth Motion. O botao "3. Smooth Motion (SC)"
do app abre o RTSS e guia os 2 cliques (perfil `StarCitizen.exe` + Microsoft Detours API hooking).
