---
status: current
last_reviewed: 2026-07-05
description: Como rodar o DLSS Override+ direto do codigo e como buildar o .exe com PyInstaller
---

# How-to — Rodar do codigo e buildar o .exe

## Requisitos

- Windows 10/11
- Python 3.10+
- `pip install PyQt6 pyinstaller`

## Rodar direto do codigo (sem PyInstaller)

Util pra evitar o falso-positivo de antivirus do bootloader PyInstaller.

```bash
git clone https://github.com/innerthoughtgames/dlss-override-plus.git
cd dlss-override-plus
pip install PyQt6
python dlss_override_plus_v2.7.5.py
```

## Buildar o .exe

```bash
python -m PyInstaller --clean --noconfirm DLSS_Override_Editor.spec
# Saida: dist/dlss_override_plus_v2.7.5.exe
```

O `.spec` embute metadata de versao do Windows e desabilita UPX (reduz falso-positivos).
Ver a decisao de empacotamento em [0001-pyinstaller-over-nuitka.md](../adr/0001-pyinstaller-over-nuitka.md).

## Nota sobre antivirus

O `.exe` buildado pode ser marcado por poucos vendors (falso-positivo comum de binarios PyInstaller
sem code-signing). E seguro — o codigo esta aberto no repo. Ver a FAQ do README e
[0002-virustotal-communication.md](../adr/0002-virustotal-communication.md).
