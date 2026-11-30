# Windows Server 2025 · Centralitza, protegeix i verifica

Proyecto individual de ASIX (CIP FP Batoi · Alcoi). Transformar el Windows Server 2025 del laboratorio en una infraestructura que gestione identidades, equipos y recursos de forma coherente y segura para una empresa con una única sede en Alcoi (Dirección, Administración, Comercial, Producción y SAT).

> Totes les dades són fictícies. Entorn: màquines virtuals.

## Estat dels lliuraments

| Lliurament | Repte | Estat |
|---|---|---|
| 1 | Auditoria i disseny | Pendent |
| 2 | Domini i autenticació | Pendent |
| 3 | Redundància i administració (DC02, GPO, SMB, LAPS) | Pendent |
| 4 | Seguretat i recuperació | Pendent |

## Entorn

| Màquina | Rol | Nom | IP | Notes |
|---|---|---|---|---|
| VM1 | Windows Server 2025 (DC01) | _pendent_ | _pendent_ | Adreçament heretat de «Naix un sistema» |
| VM2 | Windows Server 2025 (DC02) | _pendent_ | _pendent_ | Es crea al lliurament 3 |
| VM3 | Windows 11 (client 1) | _pendent_ | _pendent_ | |
| VM4 | Windows 11 (client 2) | _pendent_ | _pendent_ | Calen almenys dos clients per al lliurament 2 |

## Estructura

- `docs/`: un document per lliurament (guió de 6 apartats).
- `tecnologias/`: un document tècnic per tecnologia (AD DS, DNS, GPO, SMB, LAPS...).
- `scripts/powershell/`: scripts reproduïbles.
- `diagramas/`: esquemes de xarxa, domini i OU.
- `evidencies/01..04/`: captures i eixides de comandes, datades i interpretades.

## Convencions

- Cada evidència: nom `AAAA-MM-DD_tema.png/txt` i referenciada des del document corresponent.
- Marcar sempre què està **executat**, **simulat** o **pendent**; si no hi ha recursos, **N/C** i proposta al professorat.
- Commits petits i amb missatge descriptiu (p. ej. `L2: promociona DC01 i verifica DNS`).
- Mai contrasenyes, claus, tokens, exports del directori ni dades reals.
- Si s'ha usat IA, indicar-ho al final del document corresponent.
