[English](README.md) | [Українська](README.uk.md) | [Español](README.es.md) | [Français](README.fr.md)

# SunshineOS Starmap

La Starmap de Calamares permite al instalador elegir un Sun y, para Betelgeuse, cualquier combinación de sus siete lunas (moons). Cada Sun publicado sigue siendo un flavor seleccionable de la ISO compartida de SunshineOS; Sirius, Priorus y Eirwen no son ISO de publicación separadas. Priorus es el Sun de Arch solo en línea que mantiene la base del sistema bajo pacman y añade el flujo de paquetes independiente `sunshine-portage`. Midra se muestra como un futuro Sun basado en Gentoo y permanece deshabilitado hasta que su instalador nativo esté listo.

Sirius y Eirwen solo se habilitan mientras el instalador en vivo pueda llegar a la caché binaria de Nix. Sus estrellas aparecen grises y deshabilitadas sin conexión. Ambos ofrecen dos ajustes opcionales, desmarcados por defecto: permitir software no libre y la interfaz de línea de comandos experimental de Nix (`nix-command`). Los flakes permanecen deshabilitados. Eirwen sigue siendo una instalación NixOS con un `configuration.nix` simple.

El JSON de `flavors/` es la fuente de verdad compartida de la Starmap para descripciones, paleta, posición, grafo explícito `connected_to`, opciones, lunas, estabilidad y paquetes de escritorio predeterminados. Los métodos de instalación se declaran por separado en `install-methods.json`; la Starmap carga ese archivo para determinar qué Suns admiten instalación sin conexión y en línea. Eirwen está conectado a Sirius; los demás soles actuales se conectan a Sol.

Después de Usuarios, el instalador muestra la Starmap, el escritorio principal, los paquetes de escritorios/gestores de ventanas adicionales y luego Apps. En los Suns basados en Arch, los usuarios eligen un DE/WM principal y pueden instalar varios paquetes adicionales. Los valores predeterminados vienen del Sun y las Moons seleccionados; las opciones se pueden quitar, y las dependencias necesarias de las aplicaciones permanecen seleccionadas. La etapa Apps añade los paquetes de escritorio seleccionados al plan de paquetes. Polaris empieza con XFCE, el kit de pentesting y la configuración del repositorio BlackArch seleccionados. Eirwen y Midra usan sus propios backends de sistema nativos en lugar de los paquetes de escritorio de Arch; Priorus comparte el flujo de paquetes y escritorios de Arch.

El filtro de publicación de la Starmap se ordena Stable → Beta → Alpha → Preview; cada nivel incluye los Suns de ese nivel y de todos los niveles más estables. El interruptor del método de instalación filtra los Suns que también se instalan sin conexión o los que solo se instalan en línea. Todos los ID de Sun deben aparecer en `install-methods.json`.

## Comandos

```text
sunshine-flavor list
sunshine-flavor current [--root DIR]
sunshine-flavor moons [ID] [--root DIR]
sunshine-flavor estimate ID [--moons a,b,c]
sunshine-flavor apply ID [--root DIR] [--online | --offline] [--moons a,b,c] [--options allow-unfree,experimental-features] [--apps id,id]
sunshine-flavor finish [--root DIR]
```

Calamares escribe `/run/sunshine-flavor` en tres líneas: el id del Sun, los ids de las lunas seleccionadas y luego los ids de las opciones seleccionadas. Las selecciones de la etapa de escritorio se guardan como JSON propiedad de root y se fusionan en el plan de paquetes de Apps. El instalador pasa a `sunshine-flavor` solo los ID de las aplicaciones seleccionadas; las instalaciones manuales sin página de Apps conservan los valores predeterminados del Sun y las Moons.

Antes de que una instalación nueva cambie las particiones del disco, `estimate` resuelve los paquetes seleccionados y presupuesta tanto los archivos de descarga como los archivos instalados con un 25 % de margen. Incluye las dependencias y los paquetes seleccionados por las aplicaciones del catálogo. Las instalaciones sin conexión aplazan los paquetes de la edición hasta la primera actualización, así que no añaden espacio de paquetes a la estimación previa.

## Pruebas

Ejecuta `tests/run.sh` para las pruebas unitarias del paquete. El repositorio de SunshineOS también prueba la configuración de Calamares, el manejo de opciones de Nix, todas las combinaciones de Sun y luna, y el flujo del instalador.


Eirwen obtiene su arte fijado desde sunshineos-wallpapers durante la comprobación previa en línea del instalador; no instala un paquete de arte de Arch en el destino temporal.

Priorus es un Sun Beta y solo se puede seleccionar cuando el instalador tiene acceso a internet. Su configuración de Portage se ejecuta en un paso de Calamares aparte que se detiene al primer fallo, tras la configuración compartida del flavor, de modo que una sincronización fallida del árbol de Gentoo o una comprobación de propiedad fallida no pueda notificarse como una instalación correcta.

Midra es una entrada de la hoja de ruta para un sistema Gentoo Stage 3 con un intérprete de comandos al estilo pacman respaldado por Portage. Se marca intencionadamente como no disponible en el mapa y el instalador no puede seleccionarla. Su paleta amarillo azufre tóxico, el eclipse de centro negro y el arte de la llama del frenesí se están desarrollando antes de una versión posterior.
