# Papel de Trabajo — WP-ITGC-01: Revisión de Accesos Privilegiados e IAM

- **Entidad simulada:** IberiaPay FinTech, S.L. (entidad de pago pequeña, ~35 usuarios)
- **Dominio:** ITGC — Gestión de identidades y accesos (IAM)
- **Referencias normativas (para validar en cuaderno):** ISO/IEC 27001:2022 (control de accesos/privilegios), Reglamento DORA (gestión de riesgos TIC), RGPD Art. 32.
- **Estado:** Borrador formativo (simulación)

## 1. Objetivo del control
Verificar que solo el personal autorizado y vigente mantiene acceso privilegiado a sistemas críticos y que las bajas se revocan de forma oportuna.

## 2. Población y muestra
- **Población:** 35 cuentas activas (6 con privilegios administrativos).
- **Muestra seleccionada:** 6 cuentas administrativas + 2 bajas recientes de RR. HH. (muestreo intencional por riesgo).

## 3. Procedimiento aplicado
1. Solicitar exportación de cuentas privilegiadas y grupos de administración.
2. Cruzar contra el listado de altas/bajas de RR. HH. del último trimestre.
3. Verificar aprobación formal (ticket/correo) para cada privilegio.

## 4. Evidencia requerida en auditoría real (no adjunta por simulación)
- `EV-01_IAM_admins_export.csv` (con fecha de extracción y responsable).
- `EV-02_RRHH_bajas_Q4.xlsx`.
- `EV-03_tickets_aprobacion.pdf`.

## 5. Dictamen y hallazgo (simulado)
- **Resultado:** **Excepción (Riesgo Medio-Alto)**
- **Observación:** 1 cuenta con permisos administrativos de excolaborador permanecía activa 14 días tras la baja.
- **Causa raíz:** Falta de automatización/checklist de revocación vinculada al cierre contractual.
- **Recomendación:** Revocar de inmediato, implantar revisión trimestral firmada por IT y RR. HH., y exigir segregación de funciones.
