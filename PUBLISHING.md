# Publicación de QuickLol

Este repositorio solo recibe binarios y manifiestos de actualización. La compilación debe salir del repositorio privado de QuickLol.

## Requisitos en el repositorio privado

Crear estos GitHub Actions secrets en el repositorio privado:

| Secret | Contenido |
|---|---|
| `QUICKLOL_RELEASES_TOKEN` | Fine-grained PAT con acceso solo a `pukeywormz/quicklol-updates` y permiso `Contents: Read and write`. |
| `TAURI_SIGNING_PRIVATE_KEY` | Contenido de la clave privada Tauri. |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | Contraseña de la clave, si se configuró. |

No crear estos secrets en este repositorio público. Nunca guardar la clave privada ni el token en archivos versionados.

## Crear el fine-grained PAT

En GitHub, abrir Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token.

Configurar:
- Resource owner: `pukeywormz`.
- Repository access: Only select repositories.
- Seleccionar únicamente `quicklol-updates`.
- Repository permissions: `Contents: Read and write`.
- No conceder permisos adicionales salvo que el workflow real demuestre que son necesarios.

Guardar el token como `QUICKLOL_RELEASES_TOKEN` en Actions secrets del repositorio privado. No pegarlo en el código ni en este repositorio.

## Publicación de cada versión

La compilación se ejecuta desde el repositorio privado. El workflow debe:

1. Compilar Base y Full por separado con la misma versión de producto.
2. Generar los paquetes de actualización Tauri y sus archivos `.sig` con la misma clave privada correspondiente a la clave pública integrada en cada edición.
3. Crear o actualizar una única GitHub Release versionada, por ejemplo `v0.2.4`, en este repositorio.
4. Adjuntar los paquetes de actualización, las firmas y dos manifiestos independientes: `latest-base.json` y `latest-full.json`.
5. Verificar que ambos manifiestos apuntan al paquete correcto de su edición y que las URLs son públicas.

Los endpoints configurados en las aplicaciones son:

- Base: `https://github.com/pukeywormz/quicklol-updates/releases/latest/download/latest-base.json`
- Full: `https://github.com/pukeywormz/quicklol-updates/releases/latest/download/latest-full.json`

Ambos manifiestos deben permanecer adjuntos a la última release estable. Las firmas autentican los paquetes de actualización; el manifiesto contiene la firma correspondiente a cada paquete. No publicar una release estable hasta que ambos canales tengan paquetes y firmas válidos.

## Configuración de tauri-action

La compilación privada puede publicar en un repositorio distinto usando `owner: pukeywormz`, `repo: quicklol-updates`, un `GITHUB_TOKEN` que contenga el fine-grained PAT y `releaseCommitish: main` (o un SHA existente de la rama principal de este repositorio).

La opción `uploadUpdaterJson` de tauri-action genera un `latest.json` para el build que ejecuta. Como QuickLol tiene dos ediciones, no se debe permitir que un segundo build sobrescriba el manifiesto del primero. El workflow debe generar y adjuntar nombres separados para cada edición. La estrategia exacta debe ajustarse a los bundles y configuraciones reales de QuickLol antes de activar la publicación automática.

## Primera prueba

Antes de distribuir a usuarios, probar cada edición instalada en Windows: detección de nueva versión, descarga, validación de firma, instalación, reinicio y conservación de datos de AppData.
