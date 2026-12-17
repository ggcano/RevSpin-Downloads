# RevSpin 1.3.1 — Galvino Sound

Reverse reverb VST3 for Windows x64. Capture a vocal or sound, generate a reverse reverb swell, and drag it into your DAW.

![RevSpin](revspin-ui.png)

## Descargar

[**RevSpin-1.3.1-Setup-Fixed.exe**](https://github.com/ggcano/RevSpin-Downloads/releases/download/v1.3.1/RevSpin-1.3.1-Setup-Fixed.exe)

- Tamaño: 4.92 MB
- SHA-256: `543EAD0F2E1C2B727B145FE8F96F919998F889794F35E9E50D1E2AC03C40B8C0`
- Instalador recomendado: usa una carpeta temporal propia en `C:\ProgramData` para evitar el error de acceso a `%TEMP%`.
- Muestra el mismo asistente y crea el mismo desinstalador.
- Requiere Windows 10/11 x64.

También está el [instalador Inno Setup estándar](https://github.com/ggcano/RevSpin-Downloads/releases/download/v1.3.1/RevSpin-1.3.1-Setup.exe) (SHA-256 `2FE9D015039614F23AC7582C6125C04ED5AE596C0A6183A3AE81B26F50237C1C`). Si ese muestra el error de carpeta temporal, usa el **Fixed**.

### Instalación

1. Cierra Ableton Live (o tu DAW) antes de empezar.
2. Ejecuta `RevSpin-1.3.1-Setup-Fixed.exe` y acepta el aviso de administrador.
3. El instalador copia el plugin a:

   ```text
   C:\Program Files\Common Files\VST3\RevSpin.vst3
   ```

4. Crea la entrada de desinstalación en **Aplicaciones instaladas**.
5. El desinstalador, la documentación y el icono se guardan en `C:\Program Files\Galvino Sound\RevSpin` para no ensuciar la carpeta compartida de VST3.
6. Abre Ableton y ve a **Preferences → Plug-Ins → VST3 → Rescan**.
7. Busca **Galvino Sound → RevSpin**.

El instalador no está firmado digitalmente. Windows puede mostrar SmartScreen; usa **Más información → Ejecutar de todas formas** solo si lo has descargado de este enlace oficial.

### ¿Dónde se guardan los WAV que arrastro a Ableton?

Desde **1.3.1**, los WAV que arrastras desde **REVERSE REVERB** se guardan en `C:\Users\<usuario>\Documents\Galvino Sound\RevSpin\Exports` (no en `%TEMP%`). El menú del plugin incluye **Open export folder**. Para que el proyecto siga funcionando en otro equipo, usa **File → Collect All and Save** en Ableton.

Los proyectos creados antes de 1.3.1 pueden apuntar al archivo temporal que Windows ya borró. Vuelve a generar el reverse y arrástralo con 1.3.1.

### Si el instalador muestra un error de carpeta temporal (Error 5)

El instalador recomendado (**Fixed**) ya evita ese error usando `C:\ProgramData` en lugar de `%TEMP%`. Si aun así aparece el mensaje “no pudo crear la carpeta …Temp\is-….tmp” o “Error 5: Acceso denegado”:

1. Descarga el archivo de nuevo y ejecútalo con **clic derecho → Ejecutar como administrador**.
2. Desbloquéalo en PowerShell: `Unblock-File "$env:USERPROFILE\Downloads\RevSpin-1.3.1-Setup-Fixed.exe"`.
3. Desactiva temporalmente el antivirus o añade una exclusión para el instalador.
4. Si sigue, usa la instalación manual del ZIP.

### Instalación manual con el ZIP (si nada de lo anterior funciona)

[**RevSpin-1.3.1-win64.zip**](https://github.com/ggcano/RevSpin-Downloads/releases/download/v1.3.1/RevSpin-1.3.1-win64.zip)

1. Descomprime el ZIP.
2. Copia la carpeta `RevSpin.vst3` a `C:\Program Files\Common Files\VST3\`.
3. Si quieres el standalone, copia `RevSpin.exe` a la carpeta que prefieras.
4. Abre Ableton y haz **Preferences → Plug-Ins → VST3 → Rescan**.

- SHA-256: `7B125E63EB5CC0ECBE9FFD46F636B729157481946D4F43FE03B94DF306B2A846`

## Código fuente

El repositorio de desarrollo es privado. El código fuente correspondiente a este release se publica aquí:

[**RevSpin-1.3.1-Source.zip**](https://github.com/ggcano/RevSpin-Downloads/releases/download/v1.3.1/RevSpin-1.3.1-Source.zip)

- SHA-256: `2C9336406B16A8BBD4246652E8E515753A9779814B2C32AAB3BB56B5C2DC3FAA`
- Licencia del código: GNU GPLv3.
- El ZIP incluye el proyecto completo, la licencia GPLv3 y las licencias OFL de las tipografías.

## Licencias

- **Código:** GPLv3. El texto completo está en el ZIP de código y en `LICENSE`.
- **Tipografía:** Bebas Neue y Barlow Condensed, bajo **SIL Open Font License 1.1**. Los textos completos están en `OFL-BebasNeue.txt` y `OFL-BarlowCondensed.txt` dentro del ZIP.
- RevSpin no está afiliado a Sam Smyers ni a Verblift.

## Notas

- KEY SAFE está activo por defecto para que el reverse conserve la tonalidad del audio capturado.
- El reverse se construye con el audio posterior al marcador de inicio; para un resultado más tonal usa una nota sostenida o una longitud corta.
- El plugin usa Bebas Neue y Barlow Condensed en la interfaz.




