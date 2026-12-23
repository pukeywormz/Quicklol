# QuickLol Updates

Repositorio público destinado **exclusivamente** a distribuir actualizaciones firmadas de QuickLol.

- El código fuente de QuickLol permanece en un repositorio privado o en el entorno de desarrollo.
- No subir aquí código fuente, archivos de configuración privados, claves privadas, tokens ni archivos de desarrollo.
- Los instaladores y paquetes de actualización se publican como **GitHub Release assets**, no como commits en la rama `main`.

## Canales de actualización

QuickLol tiene dos ediciones con funcionalidades distintas. Cada una consulta su propio manifiesto:

- Base: [latest-base.json](https://github.com/pukeywormz/quicklol-updates/releases/latest/download/latest-base.json)
- Full: [latest-full.json](https://github.com/pukeywormz/quicklol-updates/releases/latest/download/latest-full.json)

Estos enlaces estarán disponibles cuando se publique la primera release que incluya ambos manifiestos. No son archivos servidos desde la rama `main`.

## Contenido esperado de cada Release

Cada versión (por ejemplo, `v0.2.4`) debe incluir:

- `latest-base.json`
- `latest-full.json`
- Paquete(s) de actualización de Tauri para Base y Full, según el formato configurado (NSIS o MSI).
- Instaladores normales para descarga manual, si se desea.

Los manifiestos deben apuntar a los paquetes de actualización de **esa misma release** e incluir la firma generada por Tauri para cada paquete. No se debe reutilizar una firma entre ediciones o versiones.

## Seguridad de las firmas

La clave pública se incorpora a la configuración de QuickLol y puede ser pública. La clave privada de Tauri debe permanecer fuera de este repositorio, en un equipo seguro o en un gestor de secretos. Nunca subirla a GitHub ni incluirla en artefactos públicos.

## Publicación

Consulta [PUBLISHING.md](PUBLISHING.md) para configurar el token de alcance mínimo, los secretos de firma y el proceso de publicación desde el repositorio privado.

La compilación debe ejecutarse desde el repositorio privado de código. El workflow de publicación podrá crear/actualizar releases en este repositorio usando un token de alcance mínimo con permiso de escritura únicamente sobre este repositorio.

La publicación no está lista hasta que:
1. Los dos manifiestos estén adjuntos a la release más reciente.
2. Las URLs de los paquetes sean accesibles sin iniciar sesión.
3. Las firmas correspondan exactamente a los paquetes publicados.
4. Una instalación de prueba de cada edición detecte e instale la actualización.
