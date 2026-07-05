---
status: current
last_reviewed: 2026-07-05
description: Decisao de manter a comunicacao sobre antivirus generica e tranquilizadora no README, sem citar numeros especificos de scan
---

# ADR 0002 — Comunicacao sobre antivirus

**Status:** accepted (2026-05-15)

## Contexto

Builds PyInstaller sem code-signing sofrem falso-positivos de alguns vendors de antivirus. A
questao e como comunicar isso ao usuario sem gerar alarme desnecessario.

## Decisao

Manter a comunicacao sobre antivirus **generica e focada em tranquilizar** no README/FAQ, sem
destacar contagens especificas de scan como comunicacao principal.

## Racional

- A FAQ do README ja explica o mecanismo (bootloader PyInstaller + falta de code-signing +
  reputacao SmartScreen) e por que o falso-positivo acontece.
- Destacar contagens especificas como manchete chama atencao pra algo que muitos usuarios nem
  reparariam, sem agregar seguranca real.
- O usuario que quer verificar tem o caminho aberto: subir o `.exe` no VirusTotal por conta
  propria e/ou rodar do codigo (ver [BUILD_FROM_SOURCE.md](../how-to/BUILD_FROM_SOURCE.md)).

## Consequencias

- A FAQ de antivirus permanece generica: explica o "porque", oferece verificar no VirusTotal,
  rodar do codigo, ou adicionar excecao no Defender.
- Se no futuro um code-signing cert for adquirido (ver [0001-pyinstaller-over-nuitka.md](0001-pyinstaller-over-nuitka.md)),
  a maioria dos FPs some e esta decisao pode ser revisada.
