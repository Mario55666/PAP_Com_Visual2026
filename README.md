# Guía PAP — Comunicación Audiovisual · IDC 2026

Aplicación web interactiva y generador de documentos oficiales para el **Proyecto de Aplicación Profesional (PAP)** del Programa de Estudios de Comunicación Audiovisual del **Instituto de Educación Superior Público Diseño y Comunicación (IDC)**, Lima, Perú.

---

## Descripción

Esta herramienta centraliza toda la información normativa, estructural y metodológica que los estudiantes necesitan para elaborar su PAP. Además, incluye un **formulario oficial validado** que genera automáticamente el documento Word del Plan del PAP con formato APA 7.ª edición listo para presentar a la Coordinación del Programa.

---

## Características principales

- **Marco normativo integrado** — Referencias a Ley N.° 30512, D.S. N.° 010-2017-MINEDU, RVM N.° 103-2022-MINEDU, Lineamientos Académicos Generales, Normas APA 7.ª ed. y Memorando Múltiple N.° 05-JUI-IDC-2025-II.
- **6 líneas transversales institucionales** — Sostenibilidad ambiental, Transformación digital, Identidad cultural, Emprendimiento, Educación y cambio social, e Inclusión y accesibilidad.
- **5 fichas de investigación por programa** (Comunicación Audiovisual):
  - `CA-L1` Producción audiovisual y cine documental
  - `CA-L2` Periodismo digital y comunicación multimedia
  - `CA-L3` Fotografía y narrativa visual
  - `CA-L4` Publicidad audiovisual y branded content
  - `CA-L5` Educomunicación y nuevos medios interactivos
- **Verbos de Bloom** — Tabla interactiva clasificada por nivel cognitivo (Conocimiento → Síntesis).
- **Comparativa Plan vs. Informe** — Diferencias clave entre ambos documentos con gráficos Chart.js (distribución de esfuerzo por capítulo y radar de calidad PAP estándar vs. PAP de excelencia).
- **Especificaciones de formato APA 7** — Parámetros inamovibles: fuente Times New Roman 12 pt, interlineado 1.5, márgenes, numeración, jerarquía de encabezados (Niveles 1–5).
- **Apéndices recomendados** — Tarjetas 3D flip (A–J) con descripción de cada apéndice; A, B y C son obligatorios en el Informe final.
- **Generador de documentos Word** — Formulario de 10 secciones que valida los datos y exporta un archivo `.docx` con estructura institucional completa.
- **Modo PWA** — Instalable como aplicación web progresiva en dispositivos móviles y de escritorio.

---

## Estructura del proyecto

```
/
├── index.html          # Aplicación completa (single-file HTML)
├── LogoIDC.png         # Logotipo institucional del IDC
└── README.md           # Documentación del proyecto
```

> Toda la lógica (HTML, CSS, JavaScript y generación de Word en cliente) está embebida en el archivo `index.html`. No requiere servidor backend ni dependencias npm; solo un navegador moderno.

---

## Dependencias externas (CDN)

| Librería | Versión | Uso |
|---|---|---|
| Bootstrap | 5.x | Sistema de rejilla y componentes UI |
| Chart.js | 4.x | Gráficos circulares y radar |
| JSZip (integración nativa) | — | Generación del archivo `.docx` en cliente |

---

## Formulario: secciones del Plan PAP

El formulario oficial cubre las 10 secciones institucionales:

| N.° | Sección | Descripción |
|---|---|---|
| 1 | Título del trabajo | Máx. 25 palabras: verbo de acción + objeto + línea temática + lugar + año |
| 2 | Programa de estudios | Carrera, año de egreso, línea CA y línea transversal |
| 3 | Integrantes | Matrícula, nombres, teléfono, correo (máx. 2 del mismo programa; 4 si es multidisciplinario) |
| 4 | Formulación del problema | Problema general (pregunta central) y problemas específicos |
| 5 | Objetivos | Objetivo general y específicos con verbos en infinitivo prospectivo |
| 6 | Justificación | Trascendencia, magnitud, vulnerabilidad y factibilidad |
| 7 | Descripción técnica | Resumen del contenido y resultados esperados (máx. 300 palabras) |
| 8 | Cronograma | Diagrama de Gantt por semestre (Apéndice A) |
| 9 | Presupuesto y recursos | Aportes financieros, laboratorios, equipos y materiales |
| 10 | Referencias bibliográficas | APA 7.ª ed., orden alfabético, antigüedad máx. 5 años |

---

## Uso

1. **Abrir** `index.html` directamente en el navegador (sin servidor requerido).
2. **Navegar** por las secciones informativas para familiarizarse con la normativa y las líneas de investigación.
3. **Completar** el formulario en la sección *Generador del Plan*.
   - Usar el botón **Cargar DEMO** para ver un ejemplo precargado.
   - Usar el botón **Solo la Plantilla en blanco** para obtener la plantilla vacía.
4. **Generar** el documento: presionar **Generar documento en Word**. El archivo `.docx` se descarga automáticamente con nombre `PlanPAP_CA-LX_<ApellidoEstudiante>.docx`.
5. **Instalar** como PWA (botón flotante inferior derecho) para acceso sin conexión.

---

## Autoridades institucionales

| Cargo | Nombre |
|---|---|
| Coordinación del Programa de Estudios de Comunicación Audiovisual | Mg. Alejandro Seminario Campos |
| Jefatura de la Unidad de Investigación | Mg. Mario Quiroz Martínez |

---

## Marco normativo aplicado

- **Ley N.° 30512** — Ley de Institutos y Escuelas de Educación Superior (Art. 21: investigación aplicada e innovación como modalidad de titulación).
- **D.S. N.° 010-2017-MINEDU** — Reglamento de la Ley N.° 30512 y sus modificatorias.
- **Resolución Viceministerial N.° 103-2022-MINEDU** — Condiciones Básicas de Calidad (CBC) para IES Tecnológicos.
- **Lineamientos Académicos Generales para los IES** — Organización curricular, perfiles de egreso y titulación.
- **Normas APA, 7.ª edición** — Citación y referencias bibliográficas en todo el informe.
- **Memorando Múltiple N.° 05-JUI-IDC-2025-II** — Aprobación de las veinte líneas de investigación institucionales.

---

## Compatibilidad

Probado en Chrome 120+, Firefox 121+, Edge 120+ y Safari 17+. Se recomienda pantalla de al menos 768 px de ancho para una experiencia óptima del formulario.

---

## Licencia

© 2026 Instituto de Educación Superior Público Diseño y Comunicación — Lima, Perú. Todos los derechos reservados.  
Uso exclusivo para fines académicos e institucionales del IDC.
