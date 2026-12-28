# Recomendaciones de Fases Lunares para ATLAS

**Origen:** `cedaniel200/FasesLunares` @ `cf2b31c6` (`main`, 2026-12-28), tras la auditoría KMP R2.0.
**Detalle:** todo lo citado se puede revisar con `git show cf2b31c6:<ruta>` en Fases Lunares.
**Carácter:** propuesta breve; no modifica el contrato de ATLAS hasta que el equipo decida.

## 1. Sincronizar correcciones `managed` y separar hechos de app

- Fases corrigió 26 ficheros `managed` respecto del estado anterior a la auditoría: 10 skills en
  `.agents/skills/`, 5 agentes en `.atlas/agents/`, 10 ficheros del pack en `.atlas/packs/android-kmp/`
  y `openspec/schemas/spec-driven-with-adr/schema.yaml`. Ficheros: `git show cf2b31c6 --stat`.
- El manifiesto local fijó los hashes de esas correcciones: un `actualizar-arnes.mjs` contra v0.4.0
  las revertiría (AUD-02). Subirlas al template antes de cualquier nueva actualización.
- El pack `android-kmp` es local y aún tiene hechos de Fases en su `README.md` («Fases Lunares» y
  «Facts this pack is written against») y en `pack.yaml`; al subirlo, dejar el pack genérico y llevar
  los hechos a `docs/project-context.md`. Decidir si ATLAS incorpora también los roles opcionales
  `auditor` y `design-ux` (`.atlas/agents/`).

## 2. Herramienta de verificación configurable

- Cinco agentes de la plantilla fijan `Context7` (10 menciones: `analyst`, `doc-writer`, `engineer`,
  `mentor`, `reviewer`). Un proyecto puede usar otra herramienta o ninguna.
- Propuesta: placeholder de contrato (p. ej. `DOC_VERIFY_TOOL`) con `Context7` como valor por defecto
  y `N/A` permitido (en ese caso toda afirmación externa se marca `NOT VERIFIED`).

## 3. Manifiesto y deriva local

- `validar-manifiesto.mjs` compara también ficheros `owned`: cualquier cambio de documentación rompe
  la validación y empuja a regenerar el manifiesto. Al regenerarlo, `generar-manifiesto.mjs` fija el
  hash local de los `managed` modificados y `actualizar-arnes.mjs` los sobrescribe sin conflicto
  (relacionado con la issue abierta #62).
- Propuesta: validar `owned` solo como aviso; separar hash base de plantilla y hash local (o preservar
  el base al regenerar y reportar la deriva); un `managed` con deriva local debe generar conflicto y
  no sobrescritura silenciosa.

## 4. Fortalecer la política ADR (qué va y qué no)

- **Va:** una decisión durable por ADR (política, tecnología, frontera, contrato o gobernanza), con
  drivers/restricciones/supuestos/alcance, al menos una alternativa rechazada, consecuencias,
  confirmación y condición de revisión; `Status` + `Supersedes`; aceptado es inmutable.
- **No va:** versiones exactas como decisión (salvo política de compatibilidad declarada); conteos,
  métricas o hashes como política o requisito (solo evidencia fechada no vinculante en Contexto);
  tareas, plazos, hitos, roadmap, backlog, deuda técnica o ids de auditoría/ticket; meta-proceso del
  arnés dentro de un ADR de decisión; secretos o datos reales. Los enlaces son citas, no seguimiento.
- **Subidas de versión:** cambio justificado con compatibilidad verificada, gate y revalidaciones
  vigentes; no exigen ADR nuevo ni supersesión salvo que cambie la política o la decisión de
  tecnología.
- **ADR heredados:** solo el núcleo durable es contrato; el detalle táctico es histórico no vinculante
  y cambiarlo no exige ADR ni supersesión.
- Redacción vigente en Fases: `adr/README.md`, `adr/template.md`, `docs/architecture/adr-higiene.md`
  y `docs/architecture/adr-legacy-triage.md` (`cf2b31c6`).

## 5. Frontera con `template-kmp`

- En `template-kmp` (revisión aparte): workflows CI/CD/security, `buildSrc`/gates/Ads/firma, scripts,
  `perf`, plugins de convención y Dependabot parametrizados.
- En ATLAS: rol `auditor`, pack `android-kmp` genérico, guards, esquema OpenSpec y convención ADR.
