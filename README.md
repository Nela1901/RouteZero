<div align="center">

# 🌿 RouteZero
### Optimizador de Rutas Sostenibles para Flotas de Reparto

[![Estado](https://img.shields.io/badge/Estado-En%20Desarrollo-yellow?style=for-the-badge)]()
[![Versión](https://img.shields.io/badge/Versión-v1.0.0-blue?style=for-the-badge)]()
[![Licencia](https://img.shields.io/badge/Licencia-MIT-green?style=for-the-badge)]()
[![Python](https://img.shields.io/badge/Python-3.11+-blue?style=for-the-badge&logo=python)]()
[![React](https://img.shields.io/badge/React-18+-61DAFB?style=for-the-badge&logo=react)]()
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=for-the-badge&logo=fastapi)]()
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-336791?style=for-the-badge&logo=postgresql)]()

[![CI](https://github.com/Nela1901/RouteZero/actions/workflows/ci.yml/badge.svg)](https://github.com/Nela1901/RouteZero/actions/workflows/ci.yml)
[![Pruebas](https://github.com/Nela1901/RouteZero/actions/workflows/tests.yml/badge.svg)](https://github.com/Nela1901/RouteZero/actions/workflows/tests.yml)
[![Despliegue a producción](https://github.com/Nela1901/RouteZero/actions/workflows/deploy-production.yml/badge.svg)](https://github.com/Nela1901/RouteZero/actions/workflows/deploy-production.yml)

**Taller de Proyectos 2 — Ingeniería de Sistemas e Informática**
**Universidad Continental | Huancayo, Perú | 2026**

</div>

---

## 📋 Tabla de Contenido

- [Sobre el Proyecto](#-sobre-el-proyecto)
- [Problemática](#-problemática)
- [Solución](#-solución)
- [Justificación del MVP](#-justificación-del-mvp)
- [Objetivos](#-objetivos)
- [Stack Tecnológico](#-stack-tecnológico)
- [Arquitectura del Sistema](#-arquitectura-del-sistema)
- [Equipo de Desarrollo](#-equipo-de-desarrollo)
- [Estándares Aplicados](#-estándares-aplicados)
- [Enfoque de Desarrollo](#-enfoque-de-desarrollo)
- [Estructura del Repositorio](#-estructura-del-repositorio)
- [Documentación](#-documentación)
- [Instalación](#-instalación)

---

## 🌿 Sobre el Proyecto
[↑ Volver a la Tabla de Contenido](#-tabla-de-contenido)

**RouteZero** es una plataforma web de optimización de rutas logísticas sostenibles desarrollada como Proyecto Final de Asignatura (PFA) del curso Taller de Proyectos 2 de la carrera de Ingeniería de Sistemas e Informática de la Universidad Continental.

El sistema está diseñado para **Andina Reparto S.A.C.**, empresa ficticia de distribución logística con sede en el **Parque Industrial de El Tambo, Huancayo**, que realiza entregas diarias a bodegas, mercados y pequeños comerciantes del distrito de Huancayo, Junín.

RouteZero aplica algoritmos metaheurísticos para resolver el **Problema de Ruteo de Vehículos con Ventanas de Tiempo (VRPTW)** con variante ecológica **(Green VRP)**, optimizando simultáneamente la distancia recorrida, el consumo de combustible, las emisiones de CO₂ y el cumplimiento de horarios de entrega.

---

## 🚨 Problemática
[↑ Volver a la Tabla de Contenido](#-tabla-de-contenido)

Andina Reparto S.A.C. enfrenta cuatro desafíos operativos críticos en su operación diaria dentro del distrito de Huancayo:

### 1. Alta congestión vehicular
Las principales vías del distrito presentan congestión severa en horas punta:
- **Horas punta**: 7:30–9:30 | 12:00–14:30 | 17:00–21:00
- **Vías críticas**: Av. Ferrocarril (hasta 3,186 vehículos/hora), Av. Giráldez y Calle Real
- La Av. Ferrocarril, desde el puente Los Andes hasta el Jr. Tarapacá, puede generar esperas de hasta **1 hora** en hora punta

### 2. Altos costos operativos
- El combustible y mantenimiento de la flota representan una parte significativa de los costos totales
- La planificación manual de rutas genera recorridos ineficientes y tiempos muertos

### 3. Impacto ambiental
- La flota genera emisiones de CO₂ evitables mediante una planificación inteligente de rutas
- Ausencia de métricas de sostenibilidad y planes de compensación de carbono

### 4. Incumplimiento de ventanas de tiempo
- Un porcentaje significativo de entregas se realiza fuera del horario acordado
- Genera penalidades económicas y pérdida de clientes

---

## 💡 Solución
[↑ Volver a la Tabla de Contenido](#-tabla-de-contenido)

RouteZero resuelve estos problemas mediante una plataforma web moderna que:

- 🗺️ **Calcula rutas óptimas** aplicando metaheurísticas (Algoritmo Genético + VRPTW + Green VRP)
- ⚡ **Genera soluciones en ≤ 45 segundos** para hasta 150 pedidos y 15 vehículos
- 📍 **Visualiza rutas** en mapa interactivo con Leaflet + OpenStreetMap
- 📊 **Monitorea en tiempo real** métricas de CO₂, combustible y cumplimiento de entregas
- 📄 **Genera reportes PDF** de sostenibilidad e impacto ambiental
- 🔄 **Re-optimiza dinámicamente** ante cancelaciones, nuevos pedidos o incidentes de tráfico
- 🌱 **Propone planes de compensación de carbono** alineados a objetivos de cero carbono neto

---

## 🎯 Justificación del MVP
[↑ Volver a la Tabla de Contenido](#-tabla-de-contenido)

El MVP de RouteZero se justifica por la necesidad de demostrar en un entorno académico controlado que la aplicación de algoritmos metaheurísticos a la logística urbana de Huancayo genera un impacto medible en la eficiencia operativa y la sostenibilidad ambiental. La plataforma web permite validar el modelo de optimización con datos reales de la geografía y el tráfico del distrito de Huancayo, estableciendo una base escalable para futuras versiones del sistema.

---

## 🎯 Objetivos
[↑ Volver a la Tabla de Contenido](#-tabla-de-contenido)

### Objetivo General
Desarrollar una plataforma web funcional que optimice las rutas de reparto de Andina Reparto S.A.C. en el distrito de Huancayo, minimizando distancia, consumo de combustible, emisiones de CO₂ y penalizaciones por incumplimiento de ventanas de tiempo.

### Objetivos Específicos
- Implementar un algoritmo metaheurístico (VRPTW + Green VRP) en Python con tiempo de respuesta ≤ 45 segundos
- Desarrollar una interfaz web intuitiva con React.js que incluya visualización de rutas en mapa interactivo
- Construir una API REST con FastAPI que gestione flota, pedidos, conductores y rutas
- Generar reportes de sostenibilidad con métricas reales de CO₂ y costos operativos
- Cumplir con los estándares W3C, ISO/IEC 25010, OWASP Top 10 (2025), WCAG 2.2 y Green Software

---

## 🛠️ Stack Tecnológico
[↑ Volver a la Tabla de Contenido](#-tabla-de-contenido)

| Capa | Tecnología | Versión | Justificación |
|---|---|---|---|
| **Frontend** | React.js | 18+ | Ecosistema amplio, integración nativa con Leaflet, componentes reutilizables |
| **Backend** | Python + FastAPI | 3.11+ / 0.100+ | Ideal para APIs REST, genera Swagger automáticamente, perfecto para algoritmos en Python |
| **Base de datos** | PostgreSQL | 15+ | Robusto, open source, soporte para datos geoespaciales |
| **Mapas** | Leaflet + OpenStreetMap | NV | Gratuito, sin límites de uso, datos precisos para Huancayo |
| **Algoritmo** | Python (metaheurísticas) | NV | VRPTW + Green VRP implementado en Python puro |
| **Control de versiones** | Git + GitHub | NV | Flujo Feature Branch Workflow con versionado semántico |
| **Documentación API** | Swagger / OpenAPI | NV | Generado automáticamente por FastAPI |

---

## 🏗️ Arquitectura del Sistema
[↑ Volver a la Tabla de Contenido](#-tabla-de-contenido)

> La arquitectura detallada se encuentra en [`docs/01 Inicio/`](docs/01%20Inicio/)

El sistema sigue una arquitectura de **tres capas** con separación clara de responsabilidades:
```
Frontend (React.js)
      ↕ HTTP / REST API
Backend (Python + FastAPI)
      ↕ ORM / SQL
Base de datos (PostgreSQL)
```

**Componentes principales:**
- **Motor de optimización**: algoritmo metaheurístico VRPTW + Green VRP
- **API REST**: endpoints para gestión de flota, pedidos, rutas y reportes
- **Interfaz web**: dashboard, mapa interactivo y módulos de gestión
- **Motor de reportes**: generación de PDFs con métricas de sostenibilidad

---

## 👥 Equipo de Desarrollo
[↑ Volver a la Tabla de Contenido](#-tabla-de-contenido)

| Rol | Integrante |
|---|---|
| 🏛️ **Arquitecta de Software** | Inciso Aguilar Elizabeth Antonela |
| 🤖 **Ingeniero de IA e Integración** | Espinoza Tiza Yago Imanol |
| ⚙️ **Desarrollador Backend** | Guerra Lozano Keen |
| 🎨 **Desarrollador Frontend** | Uscuvilca Ramos Abraham Luis |

**Universidad Continental — Ingeniería de Sistemas e Informática**
**Taller de Proyectos 2 | Huancayo, Perú | 2026**

---

## 📐 Estándares Aplicados
[↑ Volver a la Tabla de Contenido](#-tabla-de-contenido)

| Estándar | Aplicación |
|---|---|
| **W3C** | Validación de HTML, CSS y JavaScript |
| **ISO/IEC 25010** | Evaluación de calidad del software en 8 características |
| **OWASP Top 10 (2025)** | Mitigación de vulnerabilidades web críticas |
| **WCAG 2.2 AA** | Accesibilidad web para todos los usuarios |
| **Green Software** | Diseño energéticamente eficiente |
| **ISO 14083** | Medición y reporte de huella de carbono logística |
| **Ley N° 29733** | Protección de Datos Personales del Perú |
| **DS 033-2001-MTC** | Reglamento Nacional de Tránsito (incluye las restricciones de circulación que dicte la autoridad competente) |

---

## 🔄 Enfoque de Desarrollo
[↑ Volver a la Tabla de Contenido](#-tabla-de-contenido)

RouteZero aplica un **enfoque híbrido adaptativo-dominante** (promedio de evaluación: **3.6/5**) que combina:

**Componente adaptativo — Scrum-Kanban**
- 4 iteraciones con entregables parciales (semanas 1–14)
- Backlog de historias de usuario por épicas funcionales
- Tablero Kanban con límite WIP

**Componente predictivo — PMBOK 7ª Edición**
- Acta de constitución y documentación formal por fase
- Diagrama de Gantt para seguimiento del cronograma
- Matriz de riesgos con probabilidad e impacto

---

## 📁 Estructura del Repositorio

[↑ Volver a la Tabla de Contenido](#-tabla-de-contenido)

```
RouteZero/
├── docs/
│   ├── 01 Inicio/
│   │   ├── 01. Selección del enfoque del proyecto V_1_2_0.md
│   │   ├── 02. Acta de constitución V_1_0_0.md
│   │   ├── 03. Declaración de la visión V_1_0_0.md
│   │   ├── 04. Registro de supuestos y restricciones V_1_2_0.md
│   │   ├── 05. Registro de interesados V_1_2_0.md
│   │   ├── 06. Requisitos funcionales V_1_1_0.md
│   │   ├── 07. Requisitos no funcionales V_1_2_0.md
│   │   ├── 08. Usuarios V_1_0_0.md
│   │   ├── 09. Reglas de negocio V_1_1_0.md
│   │   ├── 10. Stack tecnológico V_1_2_0.md
│   │   ├── 11. Base de datos V_1_10_0.md
│   │   ├── 12. Modelo C4 V_1_3_0.md
│   │   ├── 13. Restricciones V_1_2_0.md
│   │   ├── 14. Contexto, soluciones similares e impacto V_1_0_0.md
│   │   └── historial Inicio/   (27 versiones anteriores)
│   ├── 02 Planificación/
│   │   ├── 01 Transformando a ágil V_1_1_0.md
│   │   ├── 02 Artefactos Jira V_1_1_0.md
│   │   ├── 03 Registro de riesgos V_1_0_0.md
│   │   ├── 04 Presupuesto del proyecto V_1_1_0.md
│   │   └── historial Planificación/   (3 versiones anteriores)
│   ├── 03 Implementación/
│   │   ├── Sprint 1/
│   │   │   ├── 01 Informe de estado del proyecto V_1_3_0.md
│   │   │   ├── 02 Registro de Impedimentos V_1_1_0.md
│   │   │   ├── 03 Revisión del Sprint V_1_1_0.md
│   │   │   ├── 04 Retrospectiva del Sprint V_1_1_0.md
│   │   │   ├── historial Sprint 1/   (6 versiones anteriores de esos cuatro documentos)
│   │   │   └── Plan y documentos técnicos/
│   │   │       ├── 01 Sprint 1 Plan de ejecución y estado V_1_5_0.md
│   │   │       ├── 02 Implementación del módulo de autenticación V_1_0_0.md
│   │   │       ├── 03 Plan y resultados de pruebas V_1_0_0.md
│   │   │       └── historial Plan y documentos técnicos/   (5 versiones anteriores)
│   │   ├── Sprint 2/
│   │   │   ├── 01 Informe de estado del proyecto V_1_6_0.md
│   │   │   ├── 02 Registro de Impedimentos V_1_2_0.md
│   │   │   ├── 03 Revisión del Sprint V_1_6_0.md
│   │   │   ├── 04 Retrospectiva del Sprint V_1_4_0.md
│   │   │   ├── historial Sprint 2/   (18 versiones anteriores de esos cuatro documentos)
│   │   │   └── Plan y documentos técnicos/
│   │   │       ├── 01 Sprint 2 Plan de ejecución y estado V_1_8_0.md
│   │   │       ├── 02 Implementación del motor de rutas V_1_5_0.md
│   │   │       └── historial Plan y documentos técnicos/   (13 versiones anteriores)
│   │   ├── Sprint 3/
│   │   │   ├── 01 Informe de estado del proyecto V_1_7_0.md
│   │   │   ├── 02 Registro de Impedimentos V_1_1_0.md
│   │   │   ├── 03 Revisión del Sprint V_1_3_0.md
│   │   │   ├── 04 Retrospectiva del Sprint V_1_5_0.md
│   │   │   ├── 05 Calidad de código V_1_2_0.md
│   │   │   ├── 06 Evaluación de seguridad OWASP V_1_2_0.md
│   │   │   ├── 07 Evaluación de accesibilidad WCAG V_1_0_0.md
│   │   │   ├── historial Sprint 3/   (20 versiones anteriores de esos siete documentos)
│   │   │   └── Plan y documentos técnicos/
│   │   │       ├── 01 Sprint 3 Plan de ejecución y estado V_1_7_0.md
│   │   │       ├── 02 Implementación de la re-optimización V_1_3_0.md
│   │   │       ├── 03 Estrategia y resultados de pruebas V_1_6_0.md
│   │   │       ├── 04 Implementación del mapa de rutas V_1_3_0.md
│   │   │       ├── 05 Implementación de la vista del conductor V_1_2_0.md
│   │   │       ├── 06 Calidad de la interfaz y pruebas de extremo a extremo V_1_1_0.md
│   │   │       └── historial Plan y documentos técnicos/   (22 versiones anteriores)
│   │   ├── Sprint 4/
│   │   │   ├── 01 Revisión del Sprint V_1_0_0.md
│   │   │   ├── 02 Retrospectiva del Sprint V_1_0_0.md
│   │   │   ├── 03 Analisis PlayWrigth V_1_0_0.md
│   │   │   ├── 04 Usabilidad V_1_0_0.md
│   │   │   ├── evidencias/   (informe HTML de Playwright y resultados del monitoreo de producción)
│   │   │   ├── historial Sprint 4/   (7 versiones anteriores de la revisión, la retrospectiva, el informe de estado y el registro de impedimentos)
│   │   │   └── Plan y documentos técnicos/
│   │   │       ├── 01 Sprint 4 Plan de ejecución y estado V_1_5_0.md
│   │   │       ├── 02 Implementación de la sostenibilidad V_1_4_0.md
│   │   │       ├── 05 Informe de estado del proyecto V_1_2_0.md
│   │   │       ├── 06 Registro de Impedimentos V_1_1_0.md
│   │   │       └── historial Plan y documentos técnicos/   (9 versiones anteriores)
│   │   └── reduccion del impacto ambiental/   (Inspección 04: Green Software y estándares)
│   │       ├── 01 Informe de reduccion del impacto ambiental V_1_6_0.md
│   │       ├── 02 Estandares Ingeniería de software V_1_6_0.md
│   │       ├── evidencias/   (reportes de Lighthouse, cálculo SWDM v4 y capturas)
│   │       └── historial reduccion del impacto ambiental/   (12 versiones anteriores)
│   ├── 04 Cierre/   (evaluación final: siete reportes de gestión y cierre)
│   │   ├── 01 Reporte de Estado V_1_0_0.md
│   │   ├── 02 Reporte de Variación V_1_0_0.md
│   │   ├── 03 Reporte de Análisis de Valor Ganado - EVM V_1_0_0.md
│   │   ├── 04 Tableros de Control - Híbridos V_1_0_0.md
│   │   ├── 05 Radiadores de Información V_1_0_0.md
│   │   ├── 06 Reporte Final del Proyecto V_1_0_0.md
│   │   ├── 07 Reporte Final de Lecciones Aprendidas V_1_0_0.md
│   │   └── evidencias/   (capturas de Jira y de la retrospectiva, y gráficos del valor ganado)
│   └── 05 Video proyecto/   (video de unos 5 minutos: presentación y demostración funcional)
├── backend/
│   ├── src/   (algoritmo, auditoria, auth, clientes, conductores, core, flota, pedidos, red_vial, rutas, sostenibilidad)
│   ├── tests/
│   ├── scripts/   (migraciones y datos_demo.sql)
│   ├── data/
│   └── requirements.txt
├── frontend/
│   ├── src/   (api, assets, components, context, layout, pages, theme)
│   ├── e2e/   (pruebas de extremo a extremo y auditorías de calidad)
│   ├── lighthouserc.json   (presupuesto de rendimiento de Lighthouse CI)
│   └── public/
├── .github/workflows/   (ci.yml: calidad y compilación; tests.yml: pruebas; deploy-production.yml: despliegue a Render y Vercel; green-audit.yml: auditoría Green IT)
├── openspec/
│   ├── specs/
│   └── changes/archive/
├── scripts/
│   ├── verificar_enlaces.py
│   ├── calcular_huella_swdm.py
│   └── usabilidad/   (formulario y procesamiento de la escala SUS)
├── render.yaml
├── .env.example
├── .gitignore
└── README.md
```

Cada carpeta de documentos muestra solo la **última versión** de cada archivo. Las versiones anteriores se conservan en una subcarpeta de esa misma carpeta, con el mismo nombre, para no perder la trazabilidad. La subcarpeta se llama `historial` seguido del nombre de la carpeta a la que pertenece: `historial Inicio`, `historial Planificación`, `historial reduccion del impacto ambiental` y, en cada sprint, dos: `historial Sprint N` (informe de estado, registro de impedimentos, revisión, retrospectiva y, en el Sprint 3, las evaluaciones de calidad, seguridad y accesibilidad) e `historial Plan y documentos técnicos` (plan de ejecución, implementación técnica y pruebas del sprint). En cada sprint, los documentos de seguimiento están a la vista al entrar y los técnicos en `Plan y documentos técnicos`.

Antes de abrir un Pull Request con cambios en la documentación se ejecuta `python scripts/verificar_enlaces.py`, que revisa todos los enlaces, las secciones enlazadas y el enlace de retorno de cada documento.

---

## 📚 Documentación
[↑ Volver a la Tabla de Contenido](#-tabla-de-contenido)

### Fase 01: Inicio

| Documento | Ubicación |
|---|---|
| Selección del enfoque del proyecto | [`docs/01 Inicio/01. Selección del enfoque del proyecto V_1_2_0.md`](docs/01%20Inicio/01.%20Selecci%C3%B3n%20del%20enfoque%20del%20proyecto%20V_1_2_0.md) |
| Acta de constitución | [`docs/01 Inicio/02. Acta de constitución V_1_0_0.md`](docs/01%20Inicio/02.%20Acta%20de%20constituci%C3%B3n%20V_1_0_0.md) |
| Declaración de la visión | [`docs/01 Inicio/03. Declaración de la visión V_1_0_0.md`](docs/01%20Inicio/03.%20Declaraci%C3%B3n%20de%20la%20visi%C3%B3n%20V_1_0_0.md) |
| Registro de supuestos y restricciones | [`docs/01 Inicio/04. Registro de supuestos y restricciones V_1_2_0.md`](docs/01%20Inicio/04.%20Registro%20de%20supuestos%20y%20restricciones%20V_1_2_0.md) |
| Registro de interesados | [`docs/01 Inicio/05. Registro de interesados V_1_2_0.md`](docs/01%20Inicio/05.%20Registro%20de%20interesados%20V_1_2_0.md) |
| Requisitos funcionales | [`docs/01 Inicio/06. Requisitos funcionales V_1_1_0.md`](docs/01%20Inicio/06.%20Requisitos%20funcionales%20V_1_1_0.md) |
| Requisitos no funcionales | [`docs/01 Inicio/07. Requisitos no funcionales V_1_2_0.md`](docs/01%20Inicio/07.%20Requisitos%20no%20funcionales%20V_1_2_0.md) |
| Usuarios | [`docs/01 Inicio/08. Usuarios V_1_0_0.md`](docs/01%20Inicio/08.%20Usuarios%20V_1_0_0.md) |
| Reglas de negocio | [`docs/01 Inicio/09. Reglas de negocio V_1_1_0.md`](docs/01%20Inicio/09.%20Reglas%20de%20negocio%20V_1_1_0.md) |
| Stack tecnológico | [`docs/01 Inicio/10. Stack tecnológico V_1_2_0.md`](docs/01%20Inicio/10.%20Stack%20tecnol%C3%B3gico%20V_1_2_0.md) |
| Base de datos | [`docs/01 Inicio/11. Base de datos V_1_10_0.md`](docs/01%20Inicio/11.%20Base%20de%20datos%20V_1_10_0.md) |
| Modelo C4 | [`docs/01 Inicio/12. Modelo C4 V_1_3_0.md`](docs/01%20Inicio/12.%20Modelo%20C4%20V_1_3_0.md) |
| Restricciones | [`docs/01 Inicio/13. Restricciones V_1_2_0.md`](docs/01%20Inicio/13.%20Restricciones%20V_1_2_0.md) |
| Contexto, soluciones similares e impacto | [`docs/01 Inicio/14. Contexto, soluciones similares e impacto V_1_0_0.md`](docs/01%20Inicio/14.%20Contexto%2C%20soluciones%20similares%20e%20impacto%20V_1_0_0.md) |

---

### Fase 02: Planificación del Proyecto

| Documento | Ubicación |
|---|---|
| Transformando a Ágil | [`docs/02 Planificación/01 Transformando a ágil V_1_1_0.md`](docs/02%20Planificaci%C3%B3n/01%20Transformando%20a%20%C3%A1gil%20V_1_1_0.md) |
| Artefactos Jira | [`docs/02 Planificación/02 Artefactos Jira V_1_1_0.md`](docs/02%20Planificaci%C3%B3n/02%20Artefactos%20Jira%20V_1_1_0.md) |
| Registro de Riesgos | [`docs/02 Planificación/03 Registro de riesgos V_1_0_0.md`](docs/02%20Planificaci%C3%B3n/03%20Registro%20de%20riesgos%20V_1_0_0.md) |
| Presupuesto del Proyecto | [`docs/02 Planificación/04 Presupuesto del proyecto V_1_1_0.md`](docs/02%20Planificaci%C3%B3n/04%20Presupuesto%20del%20proyecto%20V_1_1_0.md) |

---

### Fase 03: Implementación

#### Sprint 1 — Base del sistema

| Documento | Ubicación |
|---|---|
| Sprint 1: plan de ejecución y estado | [`docs/03 Implementación/Sprint 1/Plan y documentos técnicos/01 Sprint 1 Plan de ejecución y estado V_1_5_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%201/Plan%20y%20documentos%20t%C3%A9cnicos/01%20Sprint%201%20Plan%20de%20ejecuci%C3%B3n%20y%20estado%20V_1_5_0.md) |
| Implementación del módulo de autenticación | [`docs/03 Implementación/Sprint 1/Plan y documentos técnicos/02 Implementación del módulo de autenticación V_1_0_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%201/Plan%20y%20documentos%20t%C3%A9cnicos/02%20Implementaci%C3%B3n%20del%20m%C3%B3dulo%20de%20autenticaci%C3%B3n%20V_1_0_0.md) |
| Plan y resultados de pruebas | [`docs/03 Implementación/Sprint 1/Plan y documentos técnicos/03 Plan y resultados de pruebas V_1_0_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%201/Plan%20y%20documentos%20t%C3%A9cnicos/03%20Plan%20y%20resultados%20de%20pruebas%20V_1_0_0.md) |

**Entregables de cierre del Sprint 1** (`docs/03 Implementación/Sprint 1/`):

| Documento | Ubicación |
|---|---|
| Informe de Estado del Proyecto | [`docs/03 Implementación/Sprint 1/01 Informe de estado del proyecto V_1_3_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%201/01%20Informe%20de%20estado%20del%20proyecto%20V_1_3_0.md) |
| Registro de Impedimentos | [`docs/03 Implementación/Sprint 1/02 Registro de Impedimentos V_1_1_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%201/02%20Registro%20de%20Impedimentos%20V_1_1_0.md) |
| Revisión del Sprint | [`docs/03 Implementación/Sprint 1/03 Revisión del Sprint V_1_1_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%201/03%20Revisi%C3%B3n%20del%20Sprint%20V_1_1_0.md) |
| Retrospectiva del Sprint | [`docs/03 Implementación/Sprint 1/04 Retrospectiva del Sprint V_1_1_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%201/04%20Retrospectiva%20del%20Sprint%20V_1_1_0.md) |

#### Sprint 2 — Personas y Algoritmo ACO (completado)

| Documento | Ubicación |
|---|---|
| Sprint 2: plan de ejecución y estado | [`docs/03 Implementación/Sprint 2/Plan y documentos técnicos/01 Sprint 2 Plan de ejecución y estado V_1_8_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%202/Plan%20y%20documentos%20t%C3%A9cnicos/01%20Sprint%202%20Plan%20de%20ejecuci%C3%B3n%20y%20estado%20V_1_8_0.md) |
| Implementación del motor de rutas | [`docs/03 Implementación/Sprint 2/Plan y documentos técnicos/02 Implementación del motor de rutas V_1_5_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%202/Plan%20y%20documentos%20t%C3%A9cnicos/02%20Implementaci%C3%B3n%20del%20motor%20de%20rutas%20V_1_5_0.md) |

**Entregables de cierre del Sprint 2** (`docs/03 Implementación/Sprint 2/`):

| Documento | Ubicación |
|---|---|
| Informe de Estado del Proyecto | [`docs/03 Implementación/Sprint 2/01 Informe de estado del proyecto V_1_6_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%202/01%20Informe%20de%20estado%20del%20proyecto%20V_1_6_0.md) |
| Registro de Impedimentos | [`docs/03 Implementación/Sprint 2/02 Registro de Impedimentos V_1_2_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%202/02%20Registro%20de%20Impedimentos%20V_1_2_0.md) |
| Revisión del Sprint | [`docs/03 Implementación/Sprint 2/03 Revisión del Sprint V_1_6_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%202/03%20Revisi%C3%B3n%20del%20Sprint%20V_1_6_0.md) |
| Retrospectiva del Sprint | [`docs/03 Implementación/Sprint 2/04 Retrospectiva del Sprint V_1_4_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%202/04%20Retrospectiva%20del%20Sprint%20V_1_4_0.md) |

#### Sprint 3 — Rutas y Visualización (completado)

| Documento | Ubicación |
|---|---|
| Sprint 3: plan de ejecución y estado | [`docs/03 Implementación/Sprint 3/Plan y documentos técnicos/01 Sprint 3 Plan de ejecución y estado V_1_7_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%203/Plan%20y%20documentos%20t%C3%A9cnicos/01%20Sprint%203%20Plan%20de%20ejecuci%C3%B3n%20y%20estado%20V_1_7_0.md) |
| Implementación de la re-optimización | [`docs/03 Implementación/Sprint 3/Plan y documentos técnicos/02 Implementación de la re-optimización V_1_3_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%203/Plan%20y%20documentos%20t%C3%A9cnicos/02%20Implementaci%C3%B3n%20de%20la%20re-optimizaci%C3%B3n%20V_1_3_0.md) |
| Estrategia y resultados de pruebas | [`docs/03 Implementación/Sprint 3/Plan y documentos técnicos/03 Estrategia y resultados de pruebas V_1_6_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%203/Plan%20y%20documentos%20t%C3%A9cnicos/03%20Estrategia%20y%20resultados%20de%20pruebas%20V_1_6_0.md) |
| Implementación del mapa de rutas | [`docs/03 Implementación/Sprint 3/Plan y documentos técnicos/04 Implementación del mapa de rutas V_1_3_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%203/Plan%20y%20documentos%20t%C3%A9cnicos/04%20Implementaci%C3%B3n%20del%20mapa%20de%20rutas%20V_1_3_0.md) |
| Implementación de la vista del conductor | [`docs/03 Implementación/Sprint 3/Plan y documentos técnicos/05 Implementación de la vista del conductor V_1_2_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%203/Plan%20y%20documentos%20t%C3%A9cnicos/05%20Implementaci%C3%B3n%20de%20la%20vista%20del%20conductor%20V_1_2_0.md) |
| Calidad de la interfaz y pruebas de extremo a extremo | [`docs/03 Implementación/Sprint 3/Plan y documentos técnicos/06 Calidad de la interfaz y pruebas de extremo a extremo V_1_1_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%203/Plan%20y%20documentos%20t%C3%A9cnicos/06%20Calidad%20de%20la%20interfaz%20y%20pruebas%20de%20extremo%20a%20extremo%20V_1_1_0.md) |

**Entregables de cierre del Sprint 3** (`docs/03 Implementación/Sprint 3/`; incluye las evaluaciones de calidad de código, seguridad y accesibilidad de la Inspección 03):

| Documento | Ubicación |
|---|---|
| Informe de Estado del Proyecto | [`docs/03 Implementación/Sprint 3/01 Informe de estado del proyecto V_1_7_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%203/01%20Informe%20de%20estado%20del%20proyecto%20V_1_7_0.md) |
| Registro de Impedimentos | [`docs/03 Implementación/Sprint 3/02 Registro de Impedimentos V_1_1_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%203/02%20Registro%20de%20Impedimentos%20V_1_1_0.md) |
| Revisión del Sprint | [`docs/03 Implementación/Sprint 3/03 Revisión del Sprint V_1_3_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%203/03%20Revisi%C3%B3n%20del%20Sprint%20V_1_3_0.md) |
| Retrospectiva del Sprint | [`docs/03 Implementación/Sprint 3/04 Retrospectiva del Sprint V_1_5_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%203/04%20Retrospectiva%20del%20Sprint%20V_1_5_0.md) |
| Evaluación de calidad de código (SonarQube) | [`docs/03 Implementación/Sprint 3/05 Calidad de código V_1_2_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%203/05%20Calidad%20de%20c%C3%B3digo%20V_1_2_0.md) |
| Evaluación de seguridad (OWASP Top 10 2025) | [`docs/03 Implementación/Sprint 3/06 Evaluación de seguridad OWASP V_1_2_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%203/06%20Evaluaci%C3%B3n%20de%20seguridad%20OWASP%20V_1_2_0.md) |
| Evaluación de accesibilidad (WCAG 2.2) | [`docs/03 Implementación/Sprint 3/07 Evaluación de accesibilidad WCAG V_1_0_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%203/07%20Evaluaci%C3%B3n%20de%20accesibilidad%20WCAG%20V_1_0_0.md) |

#### Sprint 4 — Sostenibilidad y Cierre (completado)

| Documento | Ubicación |
|---|---|
| Sprint 4: plan de ejecución y estado | [`docs/03 Implementación/Sprint 4/Plan y documentos técnicos/01 Sprint 4 Plan de ejecución y estado V_1_5_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%204/Plan%20y%20documentos%20t%C3%A9cnicos/01%20Sprint%204%20Plan%20de%20ejecuci%C3%B3n%20y%20estado%20V_1_5_0.md) |
| Implementación de la sostenibilidad | [`docs/03 Implementación/Sprint 4/Plan y documentos técnicos/02 Implementación de la sostenibilidad V_1_4_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%204/Plan%20y%20documentos%20t%C3%A9cnicos/02%20Implementaci%C3%B3n%20de%20la%20sostenibilidad%20V_1_4_0.md) |
| Informe de estado del proyecto | [`docs/03 Implementación/Sprint 4/Plan y documentos técnicos/05 Informe de estado del proyecto V_1_2_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%204/Plan%20y%20documentos%20t%C3%A9cnicos/05%20Informe%20de%20estado%20del%20proyecto%20V_1_2_0.md) |
| Registro de impedimentos | [`docs/03 Implementación/Sprint 4/Plan y documentos técnicos/06 Registro de Impedimentos V_1_1_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%204/Plan%20y%20documentos%20t%C3%A9cnicos/06%20Registro%20de%20Impedimentos%20V_1_1_0.md) |

**Entregables de cierre del Sprint 4** (`docs/03 Implementación/Sprint 4/`, Inspección 05):

| Documento | Ubicación |
|---|---|
| Revisión del Sprint | [`docs/03 Implementación/Sprint 4/01 Revisión del Sprint V_1_0_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%204/01%20Revisi%C3%B3n%20del%20Sprint%20V_1_0_0.md) |
| Retrospectiva del Sprint | [`docs/03 Implementación/Sprint 4/02 Retrospectiva del Sprint V_1_0_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%204/02%20Retrospectiva%20del%20Sprint%20V_1_0_0.md) |
| Pruebas E2E y monitoreo con Playwright | [`docs/03 Implementación/Sprint 4/03 Analisis PlayWrigth V_1_0_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%204/03%20Analisis%20PlayWrigth%20V_1_0_0.md) |
| Evaluación de usabilidad con la escala SUS | [`docs/03 Implementación/Sprint 4/04 Usabilidad V_1_0_0.md`](docs/03%20Implementaci%C3%B3n/Sprint%204/04%20Usabilidad%20V_1_0_0.md) |
| Evidencias (informe HTML de Playwright y monitoreo de producción) | [`docs/03 Implementación/Sprint 4/evidencias/`](docs/03%20Implementaci%C3%B3n/Sprint%204/evidencias/) |

**Integración y despliegue continuos** (GitHub Actions, `.github/workflows/`):

| Workflow | Función | Estado |
|---|---|---|
| [`ci.yml`](.github/workflows/ci.yml) | Estilo, compilación, análisis estático, dependencias e higiene del repositorio | [![CI](https://github.com/Nela1901/RouteZero/actions/workflows/ci.yml/badge.svg)](https://github.com/Nela1901/RouteZero/actions/workflows/ci.yml) |
| [`tests.yml`](.github/workflows/tests.yml) | Pruebas unitarias y de extremo a extremo (Chromium, Firefox y WebKit) con informes como artefactos | [![Pruebas](https://github.com/Nela1901/RouteZero/actions/workflows/tests.yml/badge.svg)](https://github.com/Nela1901/RouteZero/actions/workflows/tests.yml) |
| [`deploy-production.yml`](.github/workflows/deploy-production.yml) | Despliegue a Render y Vercel con Secrets, cuando `ci.yml` y `tests.yml` terminan en verde, y comprobación posterior | [![Despliegue](https://github.com/Nela1901/RouteZero/actions/workflows/deploy-production.yml/badge.svg)](https://github.com/Nela1901/RouteZero/actions/workflows/deploy-production.yml) |

**Reducción del impacto ambiental y estándares de ingeniería de software** (Inspección 04, `docs/03 Implementación/reduccion del impacto ambiental/`):

| Documento | Ubicación |
|---|---|
| Informe de reducción del impacto ambiental (8 optimizaciones, mediciones antes y después y cálculo SWDM v4) | [`docs/03 Implementación/reduccion del impacto ambiental/01 Informe de reduccion del impacto ambiental V_1_6_0.md`](docs/03%20Implementaci%C3%B3n/reduccion%20del%20impacto%20ambiental/01%20Informe%20de%20reduccion%20del%20impacto%20ambiental%20V_1_6_0.md) |
| Estándares de ingeniería de software y guía de desarrollo verde (ISO/IEC 25010, GSF, W3C WSG y matriz de mapeo) | [`docs/03 Implementación/reduccion del impacto ambiental/02 Estandares Ingeniería de software V_1_6_0.md`](docs/03%20Implementaci%C3%B3n/reduccion%20del%20impacto%20ambiental/02%20Estandares%20Ingenier%C3%ADa%20de%20software%20V_1_6_0.md) |
| Reportes consolidados de auditoría (Lighthouse en producción y local antes y después, cálculo SWDM v4 y capturas) | [`docs/03 Implementación/reduccion del impacto ambiental/evidencias/`](docs/03%20Implementaci%C3%B3n/reduccion%20del%20impacto%20ambiental/evidencias/) |

---

### Fase 04: Cierre del proyecto (evaluación final)

Siete reportes de gestión y cierre, con la línea base de 14 semanas sin modificar (no hubo re-baseline) y el cierre final de las semanas 15 y 16 registrado como cambio de alcance CR-01. Los valores monetarios y los índices del EVM salen del documento 03.

| Documento | Ubicación |
|---|---|
| Reporte de Estado (Status Report) | [`docs/04 Cierre/01 Reporte de Estado V_1_0_0.md`](docs/04%20Cierre/01%20Reporte%20de%20Estado%20V_1_0_0.md) |
| Reporte de Variación (cronograma, costo y calidad) | [`docs/04 Cierre/02 Reporte de Variación V_1_0_0.md`](docs/04%20Cierre/02%20Reporte%20de%20Variaci%C3%B3n%20V_1_0_0.md) |
| Reporte de Análisis de Valor Ganado - EVM | [`docs/04 Cierre/03 Reporte de Análisis de Valor Ganado - EVM V_1_0_0.md`](docs/04%20Cierre/03%20Reporte%20de%20An%C3%A1lisis%20de%20Valor%20Ganado%20-%20EVM%20V_1_0_0.md) |
| Tableros de Control Híbridos | [`docs/04 Cierre/04 Tableros de Control - Híbridos V_1_0_0.md`](docs/04%20Cierre/04%20Tableros%20de%20Control%20-%20H%C3%ADbridos%20V_1_0_0.md) |
| Radiadores de Información (burndown, burnup, tablero, mood chart y retrospectiva) | [`docs/04 Cierre/05 Radiadores de Información V_1_0_0.md`](docs/04%20Cierre/05%20Radiadores%20de%20Informaci%C3%B3n%20V_1_0_0.md) |
| Reporte Final del Proyecto | [`docs/04 Cierre/06 Reporte Final del Proyecto V_1_0_0.md`](docs/04%20Cierre/06%20Reporte%20Final%20del%20Proyecto%20V_1_0_0.md) |
| Reporte Final de Lecciones Aprendidas | [`docs/04 Cierre/07 Reporte Final de Lecciones Aprendidas V_1_0_0.md`](docs/04%20Cierre/07%20Reporte%20Final%20de%20Lecciones%20Aprendidas%20V_1_0_0.md) |
| Evidencias (capturas reales de Jira y de la retrospectiva, y gráficos del valor ganado) | [`docs/04 Cierre/evidencias/`](docs/04%20Cierre/evidencias/) |
| Video del proyecto (presentación y demostración funcional, 4:59 y 41.3 MB) | [**Ver el video en línea (Google Drive)**](https://drive.google.com/file/d/1TaNZeSg6Gke3PZNUJ8K7wn8wNEmquRW5/view?usp=sharing) · [Descargar](https://github.com/Nela1901/RouteZero/raw/main/docs/05%20Video%20proyecto/Video%20proyecto_RouteZero.mp4) · [ubicación en el repositorio](docs/05%20Video%20proyecto/Video%20proyecto_RouteZero.mp4) |

> **Cómo ver el video:** GitHub no reproduce en línea los archivos de este tamaño. Usa **Ver el video en línea**, que lo reproduce en el navegador desde Google Drive, o **Descargar** para bajar el archivo `.mp4` y abrirlo con cualquier reproductor, como el Reproductor multimedia de Windows o VLC. Contenido del video: **0:00** elevator pitch · **1:00** demostración funcional · **3:40** vista del conductor.

*El Sprint 4 es el último del plan; el cierre final se documenta en `docs/04 Cierre/` y el video en `docs/05 Video proyecto/`.*

---

## 💻 Instalación
[↑ Volver a la Tabla de Contenido](#-tabla-de-contenido)

Requisitos: Python 3.11 o superior, Node.js con npm y un proyecto de Supabase (PostgreSQL) cuyas credenciales van en el archivo `.env`.

### 1. Variables de entorno

Copiar `.env.example` a `.env` en la raíz del repositorio y completar sus valores. El `.env` nunca se sube al repositorio. El frontend lee `VITE_API_URL` de `frontend/.env.local` (por defecto `http://127.0.0.1:8000`).

### 2. Backend (desde `backend/`)

```bash
python -m pip install -r requirements.txt
uvicorn src.main:app --port 8000
```

La documentación interactiva (Swagger) queda en `http://127.0.0.1:8000/docs`. Las pruebas se ejecutan contra la base real:

```bash
python -m pytest tests
```

### 3. Frontend (desde `frontend/`)

```bash
npm install
npm run dev
```

Para comprobar el empaquetado y las pruebas: `npm run build` y `npx vitest run`.

### 4. Datos de demostración

El script [`backend/scripts/datos_demo.sql`](backend/scripts/datos_demo.sql) deja la base con un escenario de ejemplo (flota, conductores, clientes y pedidos). Se ejecuta en el SQL Editor de Supabase y borra los datos de esas tablas, por lo que no debe usarse en un entorno con datos reales.

### 5. Guía de despliegue

El sistema se despliega en tres servicios gratuitos: base de datos en Supabase, backend en Render y frontend en Vercel. Ninguna credencial va en el repositorio; solo los nombres de las variables (ver `.env.example` y `frontend/.env.example`).

1. **Base de datos (Supabase).** Crear el proyecto y los roles `app_backend` (sin `BYPASSRLS`) y `app_admin` (solo para mantenimiento). Ejecutar a mano, en el SQL Editor, los scripts idempotentes `migracion_*.sql` de [`backend/scripts/`](backend/scripts/) **antes** de desplegar el código que los usa (no hay herramienta de migraciones). Crear los usuarios en Authentication y su fila en `usuarios` con el rol que corresponda. El modelo de datos está en [`docs/01 Inicio/11. Base de datos V_1_10_0.md`](docs/01%20Inicio/11.%20Base%20de%20datos%20V_1_10_0.md).
2. **Backend (Render).** Servicio web desde [`render.yaml`](render.yaml): `rootDir: backend`, construcción con `pip install -r requirements.txt` e inicio con `uvicorn src.main:app --host 0.0.0.0 --port $PORT`. Variables de entorno: `DATABASE_URL`, `DATABASE_ADMIN_URL`, `SUPABASE_URL`, `SUPABASE_ANON_KEY` y `FRONTEND_ORIGIN` (la URL del frontend, para el CORS). Las variables de Cloudinary son opcionales (foto del conductor). La comprobación de salud es `/api/health`.
3. **Frontend (Vercel).** Importar el repositorio con la carpeta raíz `frontend`, comando de construcción `npm run build` y la variable `VITE_API_URL` apuntando a la URL del backend en Render. [`frontend/vercel.json`](frontend/vercel.json) define las reescrituras de la aplicación de una sola página y las cabeceras de seguridad.
4. **Despliegue automático.** El flujo [`deploy-production.yml`](.github/workflows/deploy-production.yml) despliega en Render y Vercel con *deploy hooks* guardados como Secrets de GitHub (`RENDER_DEPLOY_HOOK` y `VERCEL_DEPLOY_HOOK`) solo cuando `ci.yml` y `tests.yml` terminan en verde para ese commit, y luego comprueba que la API y el frontend respondan.
5. **Primera ejecución.** El plan gratuito de Render se apaga tras un periodo sin tráfico y la primera petición puede tardar casi un minuto; conviene abrir `/api/health` unos minutos antes de una demostración.

### Sistema desplegado

- Frontend: [https://route-zero-omega.vercel.app](https://route-zero-omega.vercel.app)
- Backend: [https://routezero-7k7j.onrender.com](https://routezero-7k7j.onrender.com), que redirige a su documentación interactiva. Si el servicio estaba inactivo, la primera respuesta tarda unos segundos.

---

<div align="center">

**RouteZero** — Optimizando rutas, reduciendo huella 🌿

*Universidad Continental | Ingeniería de Sistemas e Informática | 2026*

</div>

[↑ Volver a la Tabla de Contenido](#-tabla-de-contenido)