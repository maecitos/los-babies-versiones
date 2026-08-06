# Los Babies — versiones

Este repositorio **solo guarda los instaladores** de la app Los Babies, para que
la app pueda actualizarse sola desde adentro.

- `LosBabies.apk` — el instalador de la última versión
- `version.json` — el manifiesto que la app consulta al abrirse

Es público únicamente porque el teléfono tiene que poder descargar el APK sin
iniciar sesión. **El código fuente de la app vive en un repositorio privado.**

Se publica con `publicar-version.ps1` desde el proyecto.
