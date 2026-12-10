# Relicario — descargas

Instaladores de **Relicario** para Windows. El código no está aquí.

Descarga la última versión en [Releases](https://github.com/AlexSubx/Relicario-descargas/releases/latest): `Relicario-Setup-X.Y.Z.exe` (instalador) o el `.zip` (sin instalar).

Al abrirse, Relicario avisa cuando hay una versión nueva.

## Linux (Wine)

Relicario funciona en Linux con Wine (probado en Arch / CachyOS con Wine 11), pero el `d3dcompiler_47.dll` que trae Wine no compila uno de los shaders que usa Flutter y la ventana no llega a pintarse. En la salida de Wine verás en bucle:

```
E5017: Aborting due to not yet implemented feature: Flattening conditional blocks with non-discard jump instructions.
```

Solución: instala el `d3dcompiler_47` de Microsoft en el prefijo de Wine con [winetricks](https://github.com/Winetricks/winetricks):

```sh
WINEPREFIX=~/.wine winetricks -q d3dcompiler_47
```

Cambia `~/.wine` si usas otro prefijo. Después instala Relicario con `wine Relicario-Setup-X.Y.Z.exe` (o descomprime el `.zip` y ejecuta `wine Relicario.exe`). Si ya lo tenías abierto, ciérralo (`WINEPREFIX=~/.wine wineserver -k`) y vuelve a abrirlo.
