# RevSpin 1.2.1 — Galvino Sound

Reverse reverb VST3 for Windows x64. Capture a vocal or sound, generate a reverse reverb swell, and drag it into your DAW.

![RevSpin](revspin-ui.png)

## Descargar

[**RevSpin-1.2.1-Setup.exe**](https://github.com/ggcano/RevSpin-Downloads/releases/download/v1.2.1/RevSpin-1.2.1-Setup.exe)

- Tamaño: 4.80 MB
- SHA-256: `6234496C8A210602283EC1EFBAF5FF8DFCB8D88B28A927B6609634577CC3D2FA`
- Instalador creado con Inno Setup 6.
- Requiere Windows 10/11 x64.

### Instalación

1. Cierra Ableton Live (o tu DAW) antes de empezar.
2. Ejecuta `RevSpin-1.2.1-Setup.exe` y acepta el aviso de administrador.
3. El instalador copia el plugin a:

   ```text
   C:\Program Files\Common Files\VST3\RevSpin.vst3
   ```

4. Crea la entrada de desinstalación en **Aplicaciones instaladas**.
5. El desinstalador, la documentación y el icono se guardan en `C:\Program Files\Galvino Sound\RevSpin` para no ensuciar la carpeta compartida de VST3.
6. Abre Ableton y ve a **Preferences → Plug-Ins → VST3 → Rescan**.
6. Busca **Galvino Sound → RevSpin**.

El instalador no está firmado digitalmente. Windows puede mostrar SmartScreen; usa **Más información → Ejecutar de todas formas** solo si lo has descargado de este enlace oficial.

## Código fuente

El repositorio de desarrollo es privado. El código fuente correspondiente a este release se publica aquí:

[**RevSpin-1.2.1-Source.zip**](https://github.com/ggcano/RevSpin-Downloads/releases/download/v1.2.1/RevSpin-1.2.1-Source.zip)

- SHA-256: `387B7B55FA67ABD8E77ECB6B331698015445EFDFDDE754D213F091B839D4F5B3`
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
