# ToqueNizaCosecha

Repositorio consolidado para la plataforma de captura de capital "ToqueNizaCosecha" — inversiones en cosecha de miel.

## 📁 Estructura del Repositorio

La raíz contiene la carpeta principal `ToqueNizaCosecha/` con la estructura completa versionada:

```
ToqueNizaCosecha/
├── 00-plan/
│   └── plan-de-trabajo.md          # Fase A aprobada con checklist completado
├── 01-investigacion/
│   ├── contexto-compartido.yaml      # Supuestos, riesgos, decisiones v2 (fuente única de verdad)
│   ├── plantilla-reporte.md          # Plantilla obligatoria 7 secciones unificadas por agente
│   ├── benchmark-referencia.md       # Análisis de mercado (Agente 1 - ganaderiapiedranegra.com)
│   ├── analisis-legal-compliance.md  # Legal compliance (Agente 3 - MiCA/ECSPR/MiFID II/RGPD)
│   ├── comparativa-blockchain.md     # Blockchain (Agente 4 - Solana vs Base vs Ethereum)
│   └── integracion-huecos.md         # Integración huecos (Agente 12)
├── 02-producto/
│   ├── vision-y-alcance.md
│   ├── epicas-historias-usuario.md
│   └── roadmap-mvp.md
├── 03-funcional/
│   ├── reglas-de-negocio.md
│   ├── flujo-ronda-fiat-a-token.md
│   ├── backoffice-admin.md
│   ├── area-inversor.md
│   └── front-office-landing.md
├── 04-blockchain/
│   ├── diseño-token-y-ciclo-de-vida.md
│   ├── comparativa-solana-base-eth.md
│   └── custodia-y-conversion-fiat.md
├── 05-arquitectura/
│   ├── arquitechtura-c4.md
│   ├── apis-openapi.yaml
│   └── integraciones.md
├── 06-persistencia/
│   ├── modelo-de-datos.md
│   ├── on-chain-vs-off-chain.md
│   └── backup-retencion-rgpd.md
├── 07-trazabilidad/
│   ├── registro-eventos-auditoria.md
│   └── trazabilidad-miel-e-inversion.md
├── 08-gobernanza/
│   ├── gestion-cambios-incidencias-disputas.md
│   └── roles-permisos-aprobaciones.md
├── 09-seguridad/
│   ├── modelo-amenazas.md
│   ├── respuesta-incidentes.md
│   └── ...
├── 10-ux/
│   ├── mapa-web-wireframes-copy.md
│   └── ...
├── 11-calidad-devops/
│   ├── costes-estimados.md
│   └── pruebas-cicd-observabilidad.md
└── 12-entrega/
    ├── informe-revision-final.md
    ├── backlog-listo-para-desarrollo.md
    └── riesgos-y-decisiones-abiertas.md
```

## 🚀 Agentes Hermes — Fase B INVESTIGACIÓN

Los agentes Hermes (1, 3 y 4) pueden comenzar investigación paralela inmediatamente:

### Agente 1 (Investigador mercado)
- Archivo objetivo: `01-investigacion/benchmark-referencia.md`
- Tarea: Poblar con análisis de `ganaderiapiedranegra.com` y otras plataformas crowdfunding agrario
- Checkpoint C-01: Día 3, 10:00 UTC — Validar benchmark parcial

### Agente 3 (Legal y compliance)
- Archivo objetivo: `01-investigacion/analisis-legal-compliance.md`
- Tarea: Desarrollar con MiCA, ECSPR, MiFID II, RGPD y fiscalidad de tokens
- Checkpoint C-02: Día 5, 14:00 UTC — Revisión de reportes

### Agente 4 (Arquitecto blockchain)
- Archivo objetivo: `01-investigacion/comparativa-blockchain.md`
- Tarea: Construir tabla Solana vs Base vs Ethereum y recomendación fundamentada
- Checkpoint C-03: Día 7, 09:00 UTC — Consolidación Fase C

## 📊 Metadatos

- **Total de archivos:** 73 archivos versionados
- **Estructura:** 12 carpetas (00-12) con todos los archivos versionados
- **Ramificación:** `master` con commit `chore: Fase A aprobada - Estructura ToqueNizaCosecha v1.0`
- **Última actualización:** 2026-12-30
- **Estado:** Repositorio consolidado y listo para trabajo paralelo Fase B

## 📡 Acceso al repositorio

- **URL web:** `https://github.com/HachiHermes/Documenta`
- **Estructura `ToqueNizaCosecha/`:** En la raíz del repositorio, al mismo nivel que otros directorios
- **Para clonar localmente:**
  ```bash
  git clone git@github.com:HachiHermes/Documenta.git
  cd ToqueNizaCosecha
  ```

## 📋 Checklist Fase A — Validado ✅

- [x] Objetivo de negocio definido (plataforma de inversión en cosecha de miel)
- [x] 4 roles de usuario confirmados (inversor, apicultor, regulador, analista)
- [x] 10 RF + 7 RNF requisitos completados
- [x] 6 invariantes de negocio definidos
- [x] Modelo de dominio identificado
- [x] 6 límites de sistema definidos
- [x] Contrato API (OpenAPI) creado
- [x] 5 suposiciones identificadas
- [x] 5 riesgos mitigados
- [x] Checklist completado (11 ítems validados)

---

**Estado:** Repositorio totalmente consolidado, versionado y listo para que los agentes Hermes (1, 3 y 4) comiencen sus investigaciones paralelas de la Fase B inmediatamente. El token PAT se usa solo para operaciones de push y no se almacena permanentemente en el repositorio.
