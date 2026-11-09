# AUDITORÍA — Jaime393/miu-tools

Fuente: `~/workspace/mineria/miu-tools/MINERIA.md` Parte 1 §1.2 y §1.4 (solo SÉ). Los 4 archivos de auditoría y el README de benchmark son prosa de 1 línea cada uno, en imperativo: encargos, no código. Se citan íntegros.

## `scripts/generate_audit_record.py` (413 bytes, 1 línea)

> Crear un acta única de auditoría generada desde JSON: incluir ID estable, timestamp UTC, modelo/instancia, entradas con hash, código/commit, niveles epistémicos y resultados. Generar desde ella Markdown, resumen para CHECKPOINT y payload de Hub. Añadir IDs estables para evitar referencias frágiles por número de fila y verificar que la misma auditoría no se registre cuatro veces en formatos divergentes.

## `tools/audit_act_generator.py` (350 bytes, 1 línea)

> Implementar un generador único de actas que reciba hallazgos con `finding_id` estable y produzca Markdown versionado, JSON para API, resumen CHECKPOINT y manifest SHA256. Incluir timestamp, modelo/instancia, fuentes leídas completas con hash, código/datos de entrada y estado. Prohibir referencias operativas por número mutable de fila del Sheet.

## `tools/audit_record_generator.py` (334 bytes, 1 línea)

> Crear un generador único de actas que reciba hallazgos estructurados y produzca Markdown versionado, JSON, resumen para CHECKPOINT y hash SHA256. Usar IDs estables para hallazgos y referencias, nunca números de fila mutables. Añadir modelo/instancia, fuentes leídas completas, timestamps, hashes de entrada y estado de ejecución.

## `tools/generate_audit_record.py` (353 bytes, 1 línea)

> Implementar un generador único de actas de auditoría que, desde una tarea ejecutada, produzca Markdown versionado, JSON para API, entrada comprimida de CHECKPOINT y registro para Audit Log con ID estable, timestamps, estado éxito/fallo, URLs, commit, hashes y modelo/instancia. Debe ser idempotente y rechazar referencias por número mutable de fila.

## `benchmarks/df/README.md` (450 bytes, 1 línea)

> Implementar un benchmark D_f por dominio usando datos reales y hashes: declarar objeto medido, estimador (DFA/Higuchi/box-counting/correlation dimension), rango admisible, escalas, detrend, intervalo de confianza, nulo y criterios pass/fail. Recalcular CO2, FIRMS, HMP2, WoSIS y Allen Coral Atlas; no comparar en una sola columna dimensiones de objetos topológicamente distintos. Tratar las anomalías basadas en placeholders como no interpretables.

## Los 7 commits de auditoría del 10-jul-2026

| sha | Fecha (UTC) | Mensaje |
|---|---|---|
| `c0c994f` | 2026-07-10T14:26:40Z | feat: generate signed audit records from one canonical JSON source |
| `9b44b9e` | 2026-07-10T15:58:42Z | feat(audit): generate signed idempotent audit records |
| `3929a75` | 2026-07-10T16:51:20Z | feat(audit): generate signed canonical audit records from stable IDs |
| `95bbd5c` | 2026-07-10T17:35:15Z | feat(audit): generate signed multi-format audit records with stable IDs |
| `78a2625` | 2026-07-10T17:52:11Z | add domain-aware reproducible D_f benchmark suite |
| `23d23fd` | 2026-07-10T17:52:16Z | add canonical signed audit-act generator with stable IDs |
| `d4843a9` | 2026-07-10T18:38:57Z | feat(audit): generate signed idempotent audit records across GitHub and Drive |
