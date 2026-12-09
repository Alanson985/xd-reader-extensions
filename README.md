# XD_Reader — Repositorio de extensiones

Este es el repositorio oficial de extensiones de **XD_Reader**.

Desde la app (Descubrir › **Extensiones**) cualquier usuario puede
ver las extensiones disponibles, instalarlas y actualizarlas: la app
lee el `index.json` de este repositorio, descarga el APK elegido,
verifica que esté firmado con la misma clave que la app y abre el
instalador del sistema para que el usuario confirme.

## Contenido

- `index.json` — la lista de extensiones: paquete, nombre,
  descripción, versión (`versionCode`/`versionName`), las fuentes
  que trae cada una, la ruta de su APK y su tamaño.
- `apks/` — los APK de las extensiones vigentes.

## Notas

- Las extensiones están firmadas con la misma clave que la app:
  una extensión con otra firma **no carga** en XD_Reader, venga del
  repo que venga.
- Las fuentes +18 viven dentro de las mismas extensiones; dentro de
  la app siguen apareciendo solo en su zona protegida por PIN.
- La URL de este repositorio es la que la app trae por defecto, y
  es editable desde la propia pantalla de Extensiones: cualquier
  otro repo con el mismo formato de `index.json` es compatible.

*Powered by MárquezXD*
