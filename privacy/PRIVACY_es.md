# The Rig Buddy – Política de Privacidad

Versión 1.0 · en vigor desde el 18 de diciembre de 2026 · [English](../PRIVACY.md) · [Türkçe](PRIVACY_tr.md)

The Rig Buddy lo desarrolla Orhan Kökbudak ("nosotros"). Esta política explica qué hacen con los datos la aplicación The Rig Buddy para Windows y la aplicación móvil. El texto turco es el original; este y los demás son traducciones.

## En resumen

- No hay cuentas, analítica, publicidad ni seguimiento.
- **No recibimos datos personales de las aplicaciones.** No se nos envía nada sobre usted, su ordenador o sus juegos.
- Sus datos se quedan en su propio ordenador y en los dispositivos móviles que empareja con él en su propia red.
- La aplicación para Windows solo se conecta a internet para dos cosas: sus actualizaciones (desde GitHub) y, mientras escucha una radio por internet en el juego, el título de la canción de esa emisora.

## Lo que se queda en su ordenador

La aplicación para Windows guarda en su PC, en `%APPDATA%\The Rig Buddy`:

- **Ajustes:** las carpetas de los juegos, la carpeta de los mapas, el idioma, el tema, el inicio con Windows, los botones del volante que eligió.
- **Dispositivos emparejados:** un identificador aleatorio de cada dispositivo móvil emparejado y cuándo se emparejó y se vio por última vez. Sin nombre de dispositivo, número de teléfono ni identificador de hardware.
- **Aceptación de la licencia:** la versión del contrato de licencia que aceptó y cuándo.
- **Registro:** lo que hizo la aplicación, con los errores; incluye la dirección de red local (como 192.168.1.20) de un dispositivo que pidió emparejarse.
- **Mapas y cachés** creados a partir de su juego instalado.

Para mostrar sus datos en la tableta, la aplicación **lee** los archivos del juego y sus partidas guardadas (nombre del perfil, empresa, dinero, camión, remolques, trabajos y similares). Nunca los modifica ni los envía a ningún sitio salvo a los dispositivos que usted emparejó.

## Lo que se queda en su dispositivo móvil

La aplicación móvil guarda la dirección del PC, su identificador aleatorio de dispositivo, sus ajustes (idioma, tema, unidades, preferencia de ruta, orden del menú), la versión de la licencia que aceptó y cuándo, y los mapas que descargó de su PC. La propia aplicación no se conecta a internet: sus mapas y datos vienen de su PC. Solo pide los permisos de red que necesita para llegar a su PC en la red local.

## Su red local

Mientras está en funcionamiento, la aplicación para Windows responde en su red local: en los puertos TCP 62840 y 62843 y en el puerto UDP 62846, donde indica el nombre del PC a una aplicación móvil que lo busque. Un nuevo dispositivo móvil solo puede usarla después de que usted lo permita en la aplicación para Windows. Los datos entre su PC y sus dispositivos emparejados viajan **solo por su red local y no están cifrados**; por eso, use The Rig Buddy solo en redes de su confianza, como la de su casa, y no redirija estos puertos a internet. Puede eliminar todos los emparejamientos en la aplicación para Windows en cualquier momento.

## Lo que va a internet y quién lo ve

- **Actualizaciones.** La aplicación para Windows consulta en GitHub si hay una versión nueva y la descarga de allí. GitHub, Inc. ve su dirección IP y datos técnicos de la solicitud (como el user agent de la aplicación), conforme a la [Declaración de Privacidad de GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). Lo mismo ocurre cuando abre la página de descarga.
- **Títulos de canciones de la radio.** Cuando escucha una radio por internet en el juego, la aplicación para Windows se conecta a la emisión de esa emisora para leer la canción que suena. La emisora (que usted eligió en el juego) ve su dirección IP, según su propia política.

Nosotros no vemos ni recibimos nada de esto.

## Base jurídica y sus derechos

Como no recibimos datos personales de las aplicaciones, cuando las usa no tratamos sus datos personales como responsables del tratamiento conforme a la Ley turca n.º 6698 de Protección de Datos Personales (KVKK) ni al Reglamento General de Protección de Datos (RGPD); los datos anteriores se tratan en sus propios dispositivos, bajo su control. GitHub y las emisoras de radio tratan los datos que ven como responsables independientes.

Si se pone en contacto con nosotros (por ejemplo, mediante una issue en la página de descarga), vemos lo que escribe y su cuenta de GitHub, y lo usamos solo para responderle. No publique datos personales en una issue pública. Puede preguntarnos qué tenemos sobre usted, pedir que se rectifique o se suprima y presentar una reclamación ante su autoridad de protección de datos.

## Borrar sus datos

- **Windows:** desinstale The Rig Buddy y después borre la carpeta `%APPDATA%\The Rig Buddy`. En la aplicación, "Olvidar emparejamientos" elimina todos los dispositivos emparejados.
- **Móvil:** desinstale la aplicación o borre su almacenamiento en los ajustes de Android.

## Menores

The Rig Buddy es una herramienta para juegos de simulación de camiones y no está dirigida a menores. No recoge datos de nadie.

## Cambios

Si esta política cambia, su versión y su fecha cambian aquí y el cambio se describe en la página de descarga.

## Contacto

A través de la página de descarga: <https://github.com/okokbudak/the-rig-buddy-releases> (Issues).
