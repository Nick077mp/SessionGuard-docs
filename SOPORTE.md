# Soporte — SessionGuard MV3 v0.1.0

**Editor:** SessionGuard  
**Contacto de soporte:** mn777aragorn@gmail.com

## Alcance

SessionGuard ofrece un análisis heurístico, local y solicitado por la persona usuaria sobre la pestaña activa. No tiene backend ni telemetría. No intercepta red, no realiza una auditoría continua universal y no confirma robo de cookies, replay, secuestro de sesión ni infección del dispositivo.

## Antes de pedir ayuda

Reproduce el comportamiento en un perfil de prueba con fixtures sintéticos locales y sin credenciales reales. Usa páginas HTTP/HTTPS de prueba, formularios e iframes sintéticos y cambios controlados del atributo `action` o `src`. No uses contraseñas, OTP, tokens, cookies, datos personales ni URLs reales.

Anota, sin incluir secretos:

- versión de SessionGuard: 0.1.0;
- navegador y versión;
- pasos para reproducir el comportamiento;
- si ocurrió al pulsar **Analizar seguridad**, al cambiar el modo de diagnóstico o al cargar una fixture;
- modo de diagnóstico activo: `off`, `summary` o `verbose`;
- mensaje visible del popup;
- si el problema está relacionado con una página HTTP/HTTPS, un formulario o un iframe sintético.

## Diagnóstico y logs

El modo predeterminado es `summary`. `verbose` requiere confirmación en el popup y puede mostrar la URL completa y un extracto HTML parcial en la consola del Service Worker. Esa información puede contener datos sensibles incidentales. Revisa los logs antes de compartirlos y no envíes credenciales, valores de entrada, OTP, tokens, cookies ni información privada.

SessionGuard no guarda logs, snapshots, resultados ni un historial propio. La única preferencia persistida es `diagnosticMode`. DevTools puede conservar o exportar logs según su comportamiento; cerrar el inspector no implica que se borren automáticamente.

## Limitaciones conocidas

- El análisis se ejecuta bajo una acción explícita y solo acepta páginas HTTP o HTTPS.
- La ventana nominal de observación de mutaciones es de 60 segundos por armado y se rearma cuando se solicita otro análisis.
- El buffer de eventos y el snapshot son acotados; una página compleja puede superar esos límites y perder eventos antiguos.
- Listeners de envío y navegación (`submit`, `popstate` y `hashchange`) pueden permanecer ligados al documento mientras ese documento esté cargado. Esto no equivale a monitoreo universal continuo de toda la navegación.
- No se inspeccionan cookies, tokens ni valores de formularios, y no se inspecciona el contenido interno de iframes de otro origen.
- Una señal o la ausencia de una señal no confirma ni descarta un secuestro de sesión.

## Contacto

Para solicitar soporte o realizar preguntas de privacidad: **mn777aragorn@gmail.com**.
