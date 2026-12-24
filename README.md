# LetraChica — Prototipo interactivo

Prototipo de una micro app para leer contratos sin perderse en la letra chica:
resume el documento en una ficha fija de 4 bloques y permite **verificar cada
punto en un clic**, saltando a la página exacta con la cita literal resaltada.

> **Estado:** prototipo funcional de interfaz. Todavía no analiza PDFs reales
> con IA; incluye dos contratos de ejemplo con hallazgos precargados y un
> analizador heurístico local para texto pegado o archivos `.txt`.

## Qué hace

- **Ficha fija de 4 bloques:** fechas clave, montos y penalidades,
  compromisos y cláusulas llamativas.
- **Verificación en un clic:** cada hallazgo salta a su página y resalta la
  cita literal en el documento.
- **Niveles de alerta:** alta, revisar y dato clave, con filtros por bloque.
- **Seguimiento de revisión:** marca cada punto como revisado y mira tu avance.
- **Sugerencias de negociación** en cada hallazgo.
- **Copiar ficha:** exporta el resumen con la cita literal y la página de
  cada punto.
- **Probar tu texto:** pega cláusulas o suelta un `.txt` y el analizador
  local detecta fechas, montos, obligaciones y cláusulas sensibles
  (una misma oración puede aparecer en varias categorías).
- **Tema claro y oscuro** según la preferencia del sistema.
- **Sin dependencias:** un solo archivo HTML, sin CDN, funciona sin internet.

## Cómo probarlo

Abre `index.html` en cualquier navegador moderno. No necesita servidor,
instalación ni conexión.

## Privacidad

El análisis del prototipo corre **localmente en tu navegador**: el texto que
pegas o el archivo que sueltas no se sube ni se guarda en ningún servidor.

## Limitaciones conocidas

- No lee PDFs todavía (es el siguiente paso: extracción de texto por página
  con pdf.js + análisis con IA y verificación automática de citas).
- El analizador de texto es heurístico (patrones), no comprensión legal.
- En texto propio resalta el fragmento detectado, no la cita completa.
- Muestra hasta 20 hallazgos por análisis y avisa si llega al tope.

## Aviso

LetraChica resume documentos para ayudarte a leerlos; **no es asesoría legal**.
Ante una cláusula importante, consulta con un profesional.

## Hoja de ruta

1. Subida de PDF con extracción de texto por página.
2. Análisis con IA en formato estructurado (bloque, título, detalle, riesgo,
   página, cita literal).
3. Verificación automática: si la cita no aparece literalmente en la página
   indicada, el hallazgo se marca como «no verificado».
4. Comparación entre dos versiones de un mismo contrato.

---

Hecho por [Jordy Javier Prado Chilán](https://github.com/jordyjavier099).
