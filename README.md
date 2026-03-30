# RheumaGuide AR v2.0

**Asistente Integral de Soporte a la Decisión Clínica para Artritis Reumatoide**  
*Clinical Decision Support Tool for Rheumatoid Arthritis Management*

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)

---

## 🔗 Acceso directo / Direct access

**https://astounding-bubblegum-94d3ae.netlify.app/**

---

## Descripción / Description

RheumaGuide AR v2.0 es una herramienta web integral de soporte a la decisión clínica para el manejo de la Artritis Reumatoide, desarrollada como aplicación web de archivo único (single-file HTML/CSS/JavaScript) sin dependencias externas.

RheumaGuide AR v2.0 is a comprehensive web-based clinical decision support tool for Rheumatoid Arthritis management, implemented as a single-file web application (HTML/CSS/JavaScript) without external dependencies.

---

## 🧩 Módulos / Modules (14 total)

| # | Módulo | Función principal |
|---|--------|------------------|
| 1 | 🎯 Asistente Principal | Recomendaciones personalizadas PANLAR 2025 / EULAR 2025 |
| 2 | 📊 Calculadora de Actividad | DAS28-VSG/PCR, CDAI, SDAI, Boolean ACR/EULAR 2022 |
| 3 | 📈 Respuesta EULAR | Evaluación con ventana terapéutica (<3m, 3-6m, >6m) |
| 4 | 🚦 Semáforo de Seguridad | Matriz 10 DMARDs × 15 comorbilidades con indicador ★ preferente |
| 5 | 🗺️ Secuenciación Terapéutica | Timeline visual del algoritmo escalonado |
| 6 | 🔴 D2T-RA | Definición EULAR 2021, diagnóstico diferencial, opciones |
| 7 | 🔥 Manejo de Brote | Diferenciación oligoarticular vs poliarticular + inmunogenicidad |
| 8 | 🔧 Perioperatorio | Tablas por fármaco + alerta anti-IL6R/PCR, JAKi ≥7d cirugía mayor |
| 9 | 😖 Dolor Residual | Algoritmo inflamatorio vs nociplástico + FiRST |
| 10 | 🤰 Salud Reproductiva | Tabla con tiempo seguro por trimestre, washout, lactancia |
| 11 | ✅ Calidad PANLAR | 13 indicadores proceso + 6 desenlace (REAL-PANLAR) |
| 12 | 🔬 Pre-AR | Criterios EULAR 2017 + anti-CarP + ACPA-IgA + US Doppler |
| 13 | 🌎 Acceso/Disponibilidad | Arsenal real, gap analysis cuantitativo, CIE-10, MIPRES |
| 14 | 🔗 Sincronización | Propagación automática de datos entre módulos |

---

## 🏗️ Arquitectura técnica / Technical architecture

- **Tipo:** Single-file web application (HTML/CSS/JavaScript nativo)
- **Dependencias externas:** Ninguna (fonts de Google Fonts únicamente)
- **Compatibilidad:** Chrome, Firefox, Safari, Edge — escritorio y móvil
- **Funcionamiento offline:** Sí, una vez cargada la página
- **Almacenamiento de datos:** Solo cliente (client-side) — ningún dato del paciente se transmite
- **Despliegue:** Netlify (acceso abierto, sin costo para el usuario)
- **Líneas de código:** ~1,254

---

## 📋 Bases de evidencia / Evidence base

- PANLAR 2025 (*Lancet Rheumatol*. 2026;8(1):e53-e65)
- EULAR 2025 (*Ann Rheum Dis*. 2025;84(5):625-641)
- ACR/EULAR 2022 (criterios remisión Boolean)
- ACR/AAHKS 2017 (manejo perioperatorio)
- EULAR D2T-RA 2021 (*Ann Rheum Dis*. 2021;80(1):31-35)
- EULAR Reproducción 2024 (*Ann Rheum Dis*. 2024;83(5):580-596)
- EULAR Pre-AR 2017 (*Ann Rheum Dis*. 2017;76(3):491-496)
- ORAL Surveillance (seguridad JAKi)
- CERRERA Registry (rituximab en AR-EPI)
- REAL-PANLAR (indicadores de calidad)

---

## ⚕️ Aviso legal / Disclaimer

Esta herramienta tiene **fines educativos y de soporte clínico**. No reemplaza el juicio del reumatólogo tratante. No validada prospectivamente. Todas las decisiones terapéuticas son responsabilidad exclusiva del médico prescriptor.

*This tool is for educational and clinical support purposes only. It does not replace the judgment of the treating rheumatologist. Not prospectively validated.*

---

## 👤 Autor / Author

**Juan Sebastián Therán León, MD, MSc**  
- ORCID: [0000-0002-4742-0403](https://orcid.org/0000-0002-4742-0403)  
- Afiliación: SERVIMED S.A.S. / Universidad de Santander (UDES), Bucaramanga, Colombia  
- Email: jtheran554@unab.edu.co

**Andrés Felipe Otero Rueda, MD**  
- ORCID: [0000-0001-9366-580X](https://orcid.org/0000-0001-9366-580X)  
- Afiliación: SERVIMED S.A.S., Bucaramanga, Colombia

---

## 📄 Cómo citar / How to cite

```
Therán-León JS, Otero-Rueda AF. RheumaGuide AR v2.0: Desarrollo y descripción 
metodológica de una herramienta de soporte a la decisión clínica para Artritis 
Reumatoide adaptada al contexto de acceso latinoamericano. 
Global Rheumatology by PANLAR. 2026. (Under review — GR-2026-87341)

Therán-León JS, Otero-Rueda AF. RheumaGuide AR v2.0 [Software]. 
GitHub. 2026. https://github.com/jtheran/rheumaGuide-AR-v2
```

---

## 📜 Licencia / License

Este proyecto se distribuye bajo licencia **Creative Commons Atribución 4.0 Internacional (CC BY 4.0)**.  
This project is distributed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)

---

## 🔄 Versionado / Versioning

| Versión | Fecha | Cambios principales |
|---------|-------|---------------------|
| v2.0 | Enero 2026 | 14 módulos integrados, sincronización cruzada, módulo Acceso/MIPRES |
| v1.0 | 2025 | Versión inicial con calculadoras y semáforo básico |

---

## 🤝 Contribuciones / Contributing

Para reportar errores clínicos o sugerir mejoras, abrir un Issue en este repositorio o contactar directamente al autor de correspondencia.
