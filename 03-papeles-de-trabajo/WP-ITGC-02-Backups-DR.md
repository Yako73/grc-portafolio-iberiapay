# Papel de Trabajo — WP-ITGC-02: Copias de Seguridad y Recuperación (Backups / DR)

- **Entidad simulada:** IberiaPay FinTech, S.L. (entidad de pago pequeña, ~35 usuarios)
- **Dominio:** ITGC — Continuidad operativa y recuperación ante desastres (BCP/DRP)
- **Control mapeado:** `MAP-02`
- **Referencias normativas (para validar en cuaderno):** ISO/IEC 27001:2022 (A.8.13), Reglamento DORA (continuidad y recuperación TIC), NIS2 (continuidad de actividad), RGPD Art. 32.1.c.
- **Estado:** Borrador formativo (simulación)

## 1. Objetivo del control
Verificar que las copias de seguridad de sistemas críticos (bases de datos de transacciones y servidores Linux) se ejecutan con la periodicidad definida, están cifradas y cuentan con pruebas de restauración verificables.

## 2. Población y muestra
- **Población:** 4 políticas/trabajos de respaldo activos (BD transaccional, servidor API, logs, configuración firewall).
- **Muestra seleccionada:** 2 trabajos críticos (BD transaccional y logs) + última acta de prueba de restauración (muestreo intencional por impacto).

## 3. Procedimiento aplicado
1. Revisar política de respaldos (RPO/RTO definidos y retención).
2. Inspeccionar registros (logs) de ejecución del último trimestre para detectar fallos silenciosos.
3. Solicitar evidencia de restauración en entorno de pruebas (no solo "éxito del job").

## 4. Evidencia requerida en auditoría real (no adjunta por simulación)
- `EV-04_politica_backups_RPO_RTO.pdf`.
- `EV-05_logs_backup_Q4_export.csv` (con códigos de error/cifrado).
- `EV-06_acta_prueba_restauracion_2026.pdf`.

## 5. Dictamen y hallazgo (simulado)
- **Resultado:** **Satisfactorio con observación (Riesgo Medio)**
- **Observación:** Los respaldos diarios se completan con cifrado, pero no existe acta formal de restauración de la BD transaccional en los últimos 12 meses.
- **Causa raíz:** Falta de calendario obligatorio de simulacros de recuperación con firma de Sistemas y Responsable de Continuidad.
- **Recomendación:** Ejecutar una prueba de restauración trimestral en entorno aislado, registrar tiempos reales (RTO/RPO) y archivar el acta firmada.
