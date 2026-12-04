# RevSpin 1.2.2 — Galvino Sound

Reverse reverb VST3 for Windows x64. Capture a vocal or sound, generate a reverse reverb swell, and drag it into your DAW.

![RevSpin](revspin-ui.png)

## Descargar

[**RevSpin-1.2.2-Setup-Fixed.exe**](https://github.com/ggcano/RevSpin-Downloads/releases/download/v1.2.2/RevSpin-1.2.2-Setup-Fixed.exe)

- Tamaño: 4.82 MB
- SHA-256: `066B734F9AF6CFAB27F9F5C0EB8F1BEB212581C179050709D76891BC225DCFFF`
- Instalador recomendado: usa una carpeta temporal propia en `C:\ProgramData` para evitar el error de acceso a `%TEMP%`.
- Muestra el mismo asistente y crea el mismo desinstalador.
- Requiere Windows 10/11 x64.

También está el [instalador Inno Setup estándar](https://github.com/ggcano/RevSpin-Downloads/releases/download/v1.2.2/RevSpin-1.2.2-Setup.exe) (SHA-256 `8640EA3F27BE80F204FC3C7F399A9874595124283DF67409E996B0EB1FC2A0AA`). Si ese muestra el error de carpeta temporal, usa el **Fixed**.

### Instalación

1. Cierra Ableton Live (o tu DAW) antes de empezar.
2. Ejecuta `RevSpin-1.2.2-Setup-Fixed.exe` y acepta el aviso de administrador.
3. El instalador copia el plugin a:

   ```text
   C:\Program Files\Common Files\VST3\RevSpin.vst3
   ```

4. Crea la entrada de desinstalación en **Aplicaciones instaladas**.
5. El desinstalador, la documentación y el icono se guardan en `C:\Program Files\Galvino Sound\RevSpin` para no ensuciar la carpeta compartida de VST3.
6. Abre Ableton y ve a **Preferences → Plug-Ins → VST3 → Rescan**.
7. Busca **Galvino Sound → RevSpin**.

El instalador no está firmado digitalmente. Windows puede mostrar SmartScreen; usa **Más información → Ejecutar de todas formas** solo si lo has descargado de este enlace oficial.

### Si el instalador muestra un error de carpeta temporal (Error 5)

El instalador recomendado (**Fixed**) ya evita ese error usando `C:\ProgramData` en lugar de `%TEMP%`. Si aun así aparece el mensaje “no pudo crear la carpeta …Temp\is-….tmp” o “Error 5: Acceso denegado”:

1. Descarga el archivo de nuevo y ejecútalo con **clic derecho → Ejecutar como administrador**.
2. Desbloquéalo en PowerShell: `Unblock-File "$env:USERPROFILE\Downloads\RevSpin-1.2.2-Setup-Fixed.exe"`.
3. Desactiva temporalmente el antivirus o añade una exclusión para el instalador.
4. Si sigue, usa la instalación manual del ZIP.

### Instalación manual con el ZIP (si nada de lo anterior funciona)

[**RevSpin-1.2.2-win64.zip**](https://github.com/ggcano/RevSpin-Downloads/releases/download/v1.2.2/RevSpin-1.2.2-win64.zip)

1. Descomprime el ZIP.
2. Copia la carpeta `RevSpin.vst3` a `C:\Program Files\Common Files\VST3\`.
3. Si quieres el standalone, copia `RevSpin.exe` a la carpeta que prefieras.
4. Abre Ableton y haz **Preferences → Plug-Ins → VST3 → Rescan**.

- SHA-256: `B242CB22FBFF87D5ACBC33657AD8B191ED58751B2205409C3104866758094D7D`

## Código fuente

El repositorio de desarrollo es privado. El código fuente correspondiente a este release se publica aquí:

[**RevSpin-1.2.2-Source.zip**](https://github.com/ggcano/RevSpin-Downloads/releases/download/v1.2.2/RevSpin-1.2.2-Source.zip)

- SHA-256: `E12555DD41B4221C91157B40A8C4A4EEEF96AC0D5E48D7329F1C80E47D4055F0`
- Licencia del código: GNU GPLv3.
- El ZIP incluye el proyecto completo, la licencia GPLv3 y el aviso de la tipografía.

## Licencias

- **Código:** GPLv3. El texto completo está en el ZIP de código y en `LICENSE`.
- **Tipografía:** Gondens DEMO de Pandeka Studio. Es gratuita **solo para uso personal**; para uso comercial o distribución pública se necesita la licencia comercial de Pandeka Studio. Ver `GondensDEMO-LICENSE.txt` en el ZIP.
- RevSpin no está afiliado a Sam Smyers ni a Verblift.

## Notas

- KEY SAFE está activo por defecto para que el reverse conserve la tonalidad del audio capturado.
- El reverse se construye con el audio posterior al marcador de inicio; para un resultado más tonal usa una nota sostenida o una longitud corta.
- El plugin usa la tipografía Gondens en la interfaz.


