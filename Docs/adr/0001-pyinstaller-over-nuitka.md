---
status: current
last_reviewed: 2026-07-05
description: Decisao de empacotar com PyInstaller (single .exe) em vez de Nuitka, apos comparar tamanho, deteccoes e UX
---

# ADR 0001 — PyInstaller em vez de Nuitka

**Status:** accepted (2026-05-15)

## Contexto

Testamos Nuitka como alternativa ao PyInstaller pra tentar zerar deteccoes de antivirus.
Comparativo medido:

| Build | Tamanho | VirusTotal | Microsoft Defender |
|---|---|---|---|
| PyInstaller (oficial) | 35.73 MB | 2/70 | Limpo |
| Nuitka `--onefile` | 19.76 MB | 6/69 | Wacatac.B!ml |
| Nuitka standalone (pasta) | 5.5 MB (.exe) + 65 MB DLLs | 2/67 | Limpo |

## Decisao

Empacotar com **PyInstaller em single .exe**.

## Consequencias

- Nuitka onefile foi PIOR: entropia 8.0 na secao `.rdata` disparou ML/Defender (Wacatac.B!ml).
- Nuitka standalone teve deteccoes um pouco melhores (matou o Bkav), mas distribui como pasta
  zipada de ~65 MB com ~50 arquivos — UX ruim pro usuario final.
- PyInstaller single .exe da a melhor experiencia: "baixa, clica, roda".
- Trade-off aceito: 2 falso-positivos (Bkav + SecureAge, vendors irrelevantes pro publico-alvo)
  em troca de um .exe unico e simples.
- Mitigacoes aplicadas no `.spec`: metadata de versao do Windows embutida + UPX desabilitado.

## Caminho futuro (se um dia atacar os 2 FPs)

Code-signing certificate (~$80-300/ano) e a solucao definitiva; um cert OV elimina ~95% dos FPs
de ML e serve pra todos os apps futuros da marca.
