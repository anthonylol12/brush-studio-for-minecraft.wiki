# Instalación

## Requisitos

- Windows 10 u 11 de 64 bits.
- Unos 400 MB libres.
- **No** hace falta tener Minecraft ni ningún plugin instalado: la app funciona sola.

## Pasos

1. Abra la página de **[Releases](https://github.com/anthonylol12/brush-studio-for-minecraft/releases/latest)**.
2. En **Assets**, descargue `Brush-Studio-for-Minecraft-Setup-<versión>.exe`.
3. Ejecute el archivo descargado.
4. Si aparece **«Windows protegió su PC»** (SmartScreen), pulse **Más información** y después **Ejecutar de todas formas**. El aviso aparece porque el instalador no tiene firma digital de pago; no indica que tenga un virus.
5. Elija la carpeta de instalación (o deje la propuesta) y pulse **Instalar**.
6. Al terminar se crea un acceso directo **Minecraft Brush Studio** en el Escritorio y en el menú Inicio.

## Comprobar la descarga (opcional)

En las notas de cada release figura el **SHA-256** del instalador. Puede compararlo en PowerShell:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Brush-Studio-for-Minecraft-Setup-<versión>.exe" -Algorithm SHA256
```

Si el valor coincide, el archivo es exactamente el publicado.

## Actualizar

Descargue el instalador de la nueva versión y ejecútelo: sustituye a la anterior. Sus proyectos, escenarios propios y preferencias se conservan, porque se guardan aparte, en su perfil de usuario.

## Desinstalar

**Configuración → Aplicaciones → Aplicaciones instaladas → Minecraft Brush Studio → Desinstalar.**

Siguiente: [[Primeros pasos|Primeros-pasos]]
