# PRE-EPOC — Plataforma Médica de Valoración de EPOC

Aplicación web educativa para la valoración integral de la Enfermedad Pulmonar Obstructiva Crónica (EPOC). Funciona 100% en el cliente (HTML/JS), sin backend ni instalación.

## Características

- **Diagnóstico espirométrico**: FEV1/FVC Pre y Post-BD, criterio fijo GOLD y LLN, grado GOLD, grupo de riesgo y subtipo fenotípico.
- **Valoración multidimensional**: DLCO, eosinófilos, FeNO, disnea mMRC, CAT Score y historial de exacerbaciones.
- **Imagenología (TC)**: enfisema score, tapones de moco, engrosamiento bronquial e integridad de cisuras.
- **Panel de expertos**: 5 consensos (Fisiología Pulmonar, Epidemiología, Imagenología, Rehabilitación y Vacunación) con citas clave y áreas de impacto.
- **Rehabilitación pulmonar**: módulo de ejercicio adaptado con actividades, cronómetro y seguimiento de VO2.
- **Generador PWA/TWA**: produce `manifest.json`, service worker (`pwabuilder-sw.js`) y `assetlinks.json` con huella SHA-256 para empaquetado Android.

## Uso

1. Abre `index.html` en cualquier navegador moderno, o
2. Sirve el repositorio con GitHub Pages (Settings → Pages → rama `master`, raíz).

No requiere servidor, base de datos ni claves de API.

## Tecnologías

- HTML5 + Tailwind CSS (CDN)
- JavaScript vanilla (código ofuscado en grado alto)

## Aviso

Herramienta de docencia y apoyo a la inferencia clínica. No reemplaza el juicio clínico ni las guías oficiales de práctica médica.
