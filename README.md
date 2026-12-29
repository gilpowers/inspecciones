# Inspecciones — App Móvil para Mina (PWA)

Aplicación web progresiva (**PWA**) *offline-first* para inspecciones técnicas y de seguridad en faena minera, optimizada para **iPhone (Safari)** y **Android (Chrome)**.

## Características principales
- **100% Offline**: guarda formularios y fotos comprimidas localmente en `IndexedDB` y precarga la aplicación con *Service Worker*.
- **Ingreso de Inspección**: múltiples **Inspectores** con su área (`MP` / `LP`), **Autoverificación Personal de Seguridad** (ítems 1–5, con botones `Sí / No / N/A`, comentarios y fotos por pregunta) y **fotos de ingreso / EPP**.
- **Bucle por Mina, Veta y Nivel**: al inicio de cada bucle se elige el tipo de inspección (**Ingeniería**, **Seguridad** o **Ambas**), **Mina** (8 modelos), **Veta** filtrada según mina (excluyendo `SIN_VETA` y registros solo en sólidos) y **Nivel** con sugerencias y escritura manual (más sector/postura opcional).
- **Cuestionarios MP**: preguntas de **Seguridad** (condiciones del sector, ítems 6–16) e **Ingeniería** (habilitación, ítems 1–20 con selección múltiple de fortificaciones en el ítem 1), todas con botones `Sí / No / N/A`, comentarios y fotos por pregunta, más fotos y comentario general del sector.
- **Generación de PDF Offline**: genera el informe `.pdf` directamente en el dispositivo sin librerías externas ni conexión a internet, incluyendo fotos y líneas de firma para los inspectores.

## Cómo instalar en el celular
1. Abre la URL de GitHub Pages en **Safari** (iPhone) o **Chrome** (Android).
2. En **iPhone**: toca **Compartir → Agregar a inicio**.
3. En **Android**: toca **⋮ → Instalar aplicación**.
4. Ábrela una vez con conexión antes de entrar a la mina para dejarla lista en modo offline.
