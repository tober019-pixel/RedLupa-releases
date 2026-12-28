# RedLupa · descargas

> **RedLupa ahora se llama Redar.** Las versiones nuevas están en [Redar-releases](https://github.com/tober019-pixel/Redar-releases). Las copias de RedLupa instaladas no se actualizan solas a Redar: descárgala de allí.

**RedLupa** es un escáner de la red local para Windows y Android.
Aquí se publican sus instaladores; el código fuente es privado.

## Descargar la última versión

| Sistema | Descarga directa |
|---|---|
| Windows 10 u 11 | [**RedLupa.exe**](https://github.com/tober019-pixel/RedLupa-releases/releases/latest/download/RedLupa.exe) |
| Android 8.0 o superior | [**RedLupa.apk**](https://github.com/tober019-pixel/RedLupa-releases/releases/latest/download/RedLupa.apk) |

Las versiones anteriores están en [todas las versiones](../../releases).

## Instalar en Windows

No necesita instalación ni permisos de administrador.

1. Copia `RedLupa.exe` a una carpeta que no vayas a mover (por ejemplo `C:\RedLupa`).
2. Clic derecho → *Propiedades* → marca «Desbloquear» → *Aplicar*.
3. Haz doble clic. Si aparece «Windows protegió su PC» (el programa no está firmado), elige «Más información» → «Ejecutar de todos modos».

## Instalar en Android

1. En el teléfono, descarga `RedLupa.apk` con el enlace de arriba.
2. Ábrelo y permite «Instalar apps desconocidas» para la app con la que lo abriste.
3. Si aparece Play Protect, elige «Más detalles» → «Instalar de todas formas».
4. Al abrir RedLupa, concede la ubicación precisa y las notificaciones.

## Actualizaciones automáticas

RedLupa busca actualizaciones una vez al día en este repositorio
(`releases/latest/download/version.json`), descarga la versión nueva, comprueba su SHA-256 y la instala
(Windows desde la versión 1.3.0, Android desde la 1.2.0).
Android solo acepta actualizaciones firmadas con la misma clave que la versión instalada.
Se puede desactivar en los ajustes de la app.

## Verificar una descarga

Las notas de cada versión incluyen el SHA-256 del APK y del EXE. En Windows:

```powershell
Get-FileHash .\RedLupa.exe -Algorithm SHA256
```

Huella SHA-256 del certificado de firma (Android):
`2cef75c98acb3c0d2ca6c3098f92bb59528c56c7f1fe93c140ce86f6b4f36d7f`
