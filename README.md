# Política de privacidad de SessionGuard

**Producto:** SessionGuard MV3 v0.1.0  
**Editor:** SessionGuard  
**Contacto de soporte:** mn777aragorn@gmail.com  
**Última actualización:** 30 de noviembre de 2026  
**Ámbito:** extensión para Chrome/Chromium orientada a desarrolladores y auditorías autorizadas

## Resumen

SessionGuard realiza, únicamente cuando la persona usuaria lo solicita desde el popup, un análisis heurístico y defensivo de la pestaña activa. Busca señales observables como páginas HTTP, formularios de contraseña con destinos inseguros o de otro origen, iframes relacionados y cambios dinámicos en formularios o iframes.

El procesamiento se realiza localmente en el navegador. SessionGuard no tiene backend, no envía telemetría y no transmite estos datos a un servidor propio. El análisis no confirma robo de cookies, secuestro de sesión, infección del dispositivo ni ninguna otra intrusión.

## Propósito único

El único propósito de SessionGuard es ayudar a la persona usuaria a revisar señales heurísticas de seguridad de la página activa, después de una acción explícita de análisis. No es un auditor universal continuo, un bloqueador de navegación, un gestor de contraseñas ni una herramienta que impida todos los ataques de la web.

## Datos que puede tratar

Aunque el procesamiento es local, URL, contenido y recursos de un sitio web cuentan como datos tratados. SessionGuard puede construir temporalmente un snapshot acotado de la página activa con estas categorías:

- **URL y actividad de navegación observada:** URL completa de la página activa, incluido lo que forme parte de ella, además del origen y el título de la página. También puede registrar orígenes observados en eventos de navegación del documento.
- **Contenido del sitio y estructura del DOM:** un extracto parcial del HTML de la página, de hasta 4.000 caracteres, junto con metadatos estructurales de formularios e iframes. El análisis identifica, entre otras cosas, el método del formulario, el tipo de resolución de su acción, su origen de destino, si existe un campo `password`, el origen de un iframe y si se superpone geométricamente a un campo de contraseña.
- **Eventos dinámicos acotados:** eventos locales sobre formularios e iframes, como alta, eliminación, cambio de acción, cambio de un campo de contraseña, intento de envío, alta o cambio de `src` de un iframe y navegación observada. Estos eventos pueden incluir marcas de tiempo, orígenes, identificadores internos acotados y una indicación booleana de presencia de campo de contraseña.
- **Preferencia de diagnóstico:** la única preferencia que SessionGuard persiste es `diagnosticMode`, con los valores `off`, `summary` o `verbose`, en el almacenamiento local de la extensión. Esta preferencia controla la salida de consola; no es un historial de páginas.

### Datos que no busca leer deliberadamente

SessionGuard no usa la API de cookies y no lee deliberadamente cookies, contraseñas, valores de campos de entrada, OTP, tokens ni credenciales. El código elimina los atributos de valor de `input`, `textarea` y `select` antes de formar el extracto del DOM, y no utiliza esos valores para sus reglas.

Esta limitación no equivale a sanitización total. Una URL completa, un título, texto visible, atributos HTML, nombres o destinos de formularios, recursos incrustados o cualquier otra parte del DOM pueden contener datos sensibles de manera incidental. En particular, el modo `verbose` conserva y muestra la URL completa y un extracto HTML parcial. No debe asumirse que el extracto o los logs están completamente anonimizados.

## Cómo funciona el tratamiento local

1. La persona usuaria pulsa **Analizar seguridad** en el popup.
2. La extensión consulta la pestaña activa y solo permite este flujo para páginas HTTP o HTTPS.
3. Con `scripting`, recoge un snapshot limitado en el contexto de la pestaña y lo valida localmente.
4. El Service Worker aplica reglas heurísticas y devuelve al popup un resultado de riesgo y señales.
5. El snapshot y el resultado se manejan en memoria para ese análisis. La extensión no guarda snapshots, resultados, eventos ni un historial propio.

La observación dinámica de mutaciones usa una ventana nominal de **60 segundos por armado** y se rearma cuando la persona usuaria inicia otro análisis. Se limita el volumen: como máximo se consideran 50 formularios y 50 iframes en el snapshot, se conservan como máximo 100 eventos dinámicos en el buffer y se limita el extracto DOM a 4.000 caracteres. Si el buffer se llena, se descartan eventos antiguos y el resultado informa el conteo descartado.

El alcance real del monitor es acotado: observa mutaciones del DOM relevantes para `action` y `src`, además de ciertos cambios de formularios e iframes. También existen listeners de `submit`, `popstate` y `hashchange` ligados al documento mientras ese documento permanezca cargado; por ello, no debe interpretarse que toda captura cesa automáticamente al terminar cada ventana de 60 segundos. Esto no convierte a SessionGuard en un monitor continuo universal: no usa una auditoría global de todas las pestañas, no intercepta red, no usa una API de navegación universal y no inspecciona el contenido interno de iframes de otro origen.

## Diagnóstico y consola

El modo predeterminado es `summary`. Los tres modos disponibles son:

- **Off:** no emite logs de diagnóstico.
- **Summary:** muestra en la consola del Service Worker un resumen del evento, incluidos el protocolo, origen, título, conteos de formularios e iframes, señales, estado del monitor y riesgo.
- **Verbose:** además muestra la URL completa, el extracto DOM parcial, auditorías de formularios e iframes, información del monitor, eventos dinámicos y señales.

El popup pide confirmación antes de activar `verbose` y advierte que sus logs pueden contener información sensible. El cambio afecta al siguiente análisis y no cambia las reglas de detección.

Los logs se muestran solo en la consola del Service Worker. SessionGuard no guarda logs ni un historial propio. Las herramientas de desarrollo pueden conservar o exportar lo que se muestre en su consola según su propio comportamiento; cerrar el inspector no implica que SessionGuard borre automáticamente esos logs. Antes de compartir una captura o exportación, la persona usuaria debe revisar su contenido.

## Almacenamiento, conservación y eliminación

- La extensión no persiste snapshots, URL, HTML, resultados, eventos ni logs propios.
- `diagnosticMode` se guarda en el almacenamiento local del navegador para conservar la preferencia hasta que se cambie, se limpie o se desinstale la extensión.
- Los snapshots, eventos y resultados temporales se mantienen solo en memoria durante el flujo de análisis y están acotados por los límites descritos arriba. Su disponibilidad también depende del ciclo de vida de la pestaña, del documento y del Service Worker.
- La consola de DevTools es administrada por el navegador. SessionGuard no puede prometer su borrado automático ni controla si una persona la preserva o exporta.

Para dejar de generar logs, selecciona **Off** en **Diagnóstico avanzado**. Para eliminar la preferencia persistida, la persona usuaria puede limpiar los datos de la extensión desde las herramientas de administración del navegador o desinstalarla. Estas acciones no deben describirse como borrado retroactivo de una consola de DevTools que ya haya sido preservada o exportada.

## Acceso, uso y divulgación

El Service Worker y el popup usan los datos únicamente para ejecutar el análisis solicitado, mostrar el resultado y producir el modo de diagnóstico elegido. No hay una cuenta de SessionGuard ni un backend propio que reciba estos datos. No se venden, alquilan ni comparten con terceros por parte de SessionGuard.

El uso de datos se limita al propósito descrito y cumple las restricciones de uso limitado de la política de datos de Chrome Web Store. SessionGuard no utiliza datos para publicidad, perfiles comerciales, venta o intermediación de información. El editor no recibe ni tiene acceso remoto a los análisis o logs del usuario. Si una persona contacta voluntariamente al soporte, debe enviar solo información revisada y sin secretos; ese material se utiliza únicamente para atender su solicitud.

Chrome/Chromium controla la ejecución de la extensión, sus permisos, su almacenamiento local y las herramientas de desarrollo. La revisión de la Chrome Web Store es independiente de SessionGuard y su aprobación no se garantiza.

## Permisos solicitados

- **`activeTab`:** permite actuar sobre la pestaña activa después de la acción de la persona usuaria, en lugar de solicitar acceso permanente a todos los sitios. Se usa para identificar la pestaña analizada y habilitar el análisis solicitado.
- **`scripting`:** permite ejecutar localmente la función acotada que recoge el snapshot de la página activa. No se usa para inyección universal, lectura deliberada de secretos ni interceptación de red.
- **`storage`:** permite guardar únicamente la preferencia `diagnosticMode`. No se usa para guardar logs, historial, snapshots ni resultados.

No se incorpora código ejecutable remoto. Los recursos ejecutables de la extensión se empaquetan localmente y la política de seguridad de contenido de las páginas de la extensión permite scripts propios (`'self'`).

## Limitaciones importantes

Un resultado es heurístico y describe señales observadas dentro de las reglas actuales; no es una confirmación de secuestro de sesión ni una garantía de que una página sea segura. No se inspeccionan cookies, tokens ni valores de formularios. No se inspecciona el contenido de un iframe de otro origen. Una ausencia de señal no demuestra ausencia de riesgo.

La información de esta política refleja la versión 0.1.0 y el comportamiento revisado del producto. Si cambia el tratamiento de datos, los permisos o el propósito, esta política debe actualizarse antes de publicar una nueva versión.

## Contacto

Para preguntas de privacidad o soporte, utiliza: **mn777aragorn@gmail.com**.
