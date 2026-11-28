---
title: Política de privacidad
lang: es
permalink: /es/privacy
---

*Esta traducción se ofrece solo para tu comodidad. Si hay alguna diferencia entre esta versión y la versión en inglés, prevalece la versión en inglés. Consulta la [versión en inglés](/privacy).*

# Política de privacidad de Freshpedia

**Última actualización: 27 de noviembre de 2026**

Freshpedia ("la app", "nosotros") es una guía que te enseña a escoger alimentos frescos en la tienda.
Esta política explica lo que la app hace y lo que no hace con tu información.

En resumen: **la app no tiene cuentas, nunca pregunta quién eres y no vende tu información.**
Casi todo funciona en tu dispositivo.
Hay tres cosas que pueden salir de él, y cada una se explica en detalle más abajo.
La función de cámara "Revísalo", que solo se ejecuta cuando tú la inicias.
Una verificación de compra que consulta si esta instalación ha pagado.
Y un código de acceso, pero solo si te dan uno y decides ingresarlo.

## Información que recopilamos

**No recopilamos ninguna información personal.**

La app no tiene cuentas, ni registro, ni inicio de sesión.
Nunca te pedimos tu nombre, número de teléfono, ubicación, contactos ni datos de pago, y nunca pedimos acceso a tu galería de fotos.

**Una función envía algo, y solo cuando la usas.** "Revísalo" te permite fotografiar un producto para que la app te diga qué es y qué tan maduro se ve.
Leer la madurez, y nombrar el producto cuando tu teléfono no puede, requiere un servidor, así que esa foto se envía para ser leída y luego se descarta de inmediato.
La siguiente sección describe exactamente lo que sucede.

**La app también verifica si has pagado.** Cuando se inicia, y cuando compras o restauras, consulta a nuestro servicio de compras si esta instalación tiene un desbloqueo pagado.
Esa verificación lleva un identificador aleatorio creado con este fin, no tu nombre, tu correo electrónico ni tu cuenta de la tienda.
La sección "Compras" más abajo describe exactamente qué se envía y por qué.

Nada más en la app envía nada.

Lo otro que puede salir de tu teléfono solo sale si **tú** lo envías: el enlace "Reportar un problema" en Ajustes abre tu propia app de correo electrónico con un mensaje dirigido a nosotros.
Consulta "Contactar al soporte" más abajo para saber exactamente qué contiene ese mensaje.

La app no incluye servicios de analítica, publicidad, rastreo ni informes de fallos, y no crea un perfil sobre ti ni sobre tu actividad.

## La cámara y "Revísalo"

"Revísalo" te permite apuntar la cámara a un producto para que la app te diga qué es y qué tan maduro se ve.

**Pedimos acceso a la cámara la primera vez que usas la función**, en el momento en que la usas, y la app te explica por qué antes de que tu teléfono te lo pregunte.
Puedes decir que no.
Todo lo demás en la app sigue funcionando sin ella (las guías nunca necesitan la cámara) y puedes volver a desactivar el permiso en cualquier momento en la configuración de tu teléfono.

La app usa la cámara **solo mientras estás en la pantalla de Revísalo**.
No tiene acceso a tu galería de fotos, nunca lee las fotos que ya tienes y nunca guarda en tu galería la foto que toma.
La foto se conserva en el almacenamiento privado de la propia app mientras miras el resultado (para que puedas cambiar de qué producto se trataba sin tomar otra) y se elimina en el momento en que sales de esa pantalla.

### Qué pasa con la foto

**Averiguar qué es el producto empieza en tu teléfono.**
Cuando tu teléfono puede reconocerlo por sí solo, ese paso nunca envía la foto a ningún lado.
Cuando no puede saberlo, la foto se envía una vez para que se nombre, como se describe más abajo.

**Juzgar qué tan maduro se ve requiere un servidor.**
Para ese paso, y para nombrar un producto que tu teléfono no pudo reconocer, la foto se envía mediante una conexión cifrada (HTTPS) a nuestro propio servicio, alojado por Cloudflare, que la pasa a la **API Gemini de Google** para que sea leída.
La respuesta regresa y **la foto se descarta de inmediato.**

No la almacenamos, no guardamos una copia, no la usamos para entrenar nada y nunca se vincula contigo ni con nada más que hayas hecho en la app.
Google la procesa por cuenta nuestra conforme a sus términos de la API y no la usa para entrenar sus modelos.

Si usas la app en vietnamita o en español, una lectura de madurez también indica en cuál de esos idiomas debe redactarse la respuesta.
Eso es una configuración de la app, no información sobre ti, y no se almacena.

La carne y el pescado nunca se envían para una lectura de frescura.
La app con gusto te dirá qué corte de carne es (y si tu teléfono no puede reconocerlo, esa foto puede enviarse para que se nombre, como cualquier otro producto), pero no juzgará la frescura a partir de una fotografía, porque tu nariz y tus manos son mucho mejores para eso.

### El identificador que acompaña cada verificación

Cada verificación lleva **un identificador aleatorio que tu dispositivo crea la primera vez que usas la función**.
No es tu nombre, tu correo electrónico, el ID de tu teléfono ni nada que pueda rastrearse hasta ti.

Nuestro servidor lo usa para tres cosas, y nada más:

- **Contar verificaciones.** Cuántas verificaciones ha hecho ese identificador esta semana, para que la función se mantenga dentro de su límite. Ese conteo vence por sí solo.
- **Recordar una respuesta de pago.** Si la verificación de compra descrita más abajo indica que esta instalación ha pagado, ese "sí" se guarda asociado a este identificador (consulta el siguiente párrafo).
- **Códigos de acceso.** Si canjeas uno, el registro de que este identificador está desbloqueado se guarda asociado a él (consulta "Códigos de acceso").

Ninguno de estos registros tiene asociado tu nombre, tu correo electrónico ni ninguna otra información sobre ti.
El identificador también se usa, sin almacenarse, para limitar cuántas solicitudes puede hacer una instalación en un minuto.

Como cualquier servidor web, nuestro servicio ve la dirección IP de la que proviene cada solicitud.
La usa solo para limitar cuántas solicitudes puede hacer una red en un minuto, y no la almacena.

Los usuarios que pagan tienen un límite semanal mayor, así que cada verificación también lleva el identificador aleatorio que RevenueCat creó para tu instalación (consulta "Compras" más abajo).
Nuestro servidor se lo pasa a RevenueCat para hacerle una sola pregunta: si esta instalación ha pagado.
Cuando la respuesta es sí, nuestro servidor la guarda para no tener que preguntar en cada verificación, y para que no se rechace a un usuario que pagó mientras no se pueda contactar a RevenueCat.
Se almacena asociada al identificador aleatorio de las verificaciones, junto con el identificador de RevenueCat sobre el que se preguntó.
Se vuelve a verificar con RevenueCat cada pocas horas, se elimina en cuanto RevenueCat indica que la respuesta ahora es no y se elimina automáticamente 30 días después de su última confirmación.
Un no no se guarda en absoluto.
Es el mismo identificador aleatorio que RevenueCat ya tiene, no tu nombre, tu correo electrónico ni tu cuenta de la tienda.

### Códigos de acceso

A veces entregamos códigos de acceso que desbloquean la app gratis: a revisores de las tiendas de apps, a evaluadores o para corregir un problema.
Nunca se venden.

Si ingresas uno, la app envía el código y el identificador aleatorio de las verificaciones descrito arriba a nuestro servidor, que verifica el código y registra que este identificador lo ha canjeado.
Ese registro se conserva indefinidamente (un código de acceso no vence) para que la cámara siga sabiendo que esta instalación está desbloqueada.
El registro del propio código enumera los identificadores aleatorios que lo han usado, junto a una nota breve que escribimos sobre por qué se emitió el código.
Mantenemos esas notas sin datos personales (algo como "App Review", el nombre del proceso de revisión de apps de Apple) y nunca escribimos ahí el nombre de nadie.
No se envía ni se guarda nada más sobre ti.

### Cuando no tienes señal

La lectura de madurez, y nombrar un producto que tu teléfono no puede reconocer, son las únicas partes de la app que necesitan conexión.
Sin ella, la app te lo dice claramente y aun así te muestra las verificaciones manuales: las cosas que una cámara nunca podría juzgar de todos modos, como el peso, el olor y la firmeza al presionar.

## Información almacenada en tu dispositivo

La app guarda una pequeña cantidad de información localmente en tu dispositivo para poder recordar tus elecciones entre sesiones:

- **Productos guardados.** Las guías que marcas como favoritas.
- **Estado de compra.** Si el contenido premium se ha desbloqueado en este dispositivo.
- **Tu lista de compras.** Los productos que agregas a la lista de la app, incluidos los nombres de productos que escribas tú mismo, las cantidades, de qué recetas proviene un producto, si lo has marcado y cuándo se agregó.
- **Posición del muestrario.** Qué guía está abierta actualmente como la "Fruta de la semana" gratuita, y cuándo cambió por última vez.
- **Un identificador aleatorio para "Revísalo".** Se crea en tu dispositivo la primera vez que usas la función de cámara y se usa solo para las tres cosas descritas arriba: contar verificaciones, recordar una respuesta de pago y los códigos de acceso.

Aparte de ese identificador (que se envía con cada verificación y con un código de acceso que ingreses, y con nada más), esta información se almacena solo en el almacenamiento privado de la app en tu dispositivo.
Nunca se nos transmite y no podemos verla.
Al eliminar la app, se elimina de tu dispositivo.

**Algo que conviene saber sobre las copias de seguridad.** Si tienes activada la copia de seguridad de Android, tu teléfono puede copiar los datos guardados de esta app en **tu propio Google Drive**, igual que lo hace con tus otras apps.
Por eso tus favoritos y tu lista de compras pueden reaparecer cuando reinstalas la app o configuras un teléfono nuevo.
Esa copia de seguridad pertenece a tu cuenta de Google, no a nosotros: no tenemos acceso a ella y no podemos leerla.
Si también quieres eliminarla, borra la copia de seguridad de la app desde la configuración de copias de seguridad de tu cuenta de Google.

## Contenido y uso sin conexión

Todas las guías, fotografías y materiales de referencia vienen incluidos dentro de la propia app.
Explorar las guías no requiere conexión a internet, y abrir una guía no nos envía ninguna solicitud.
La app sí verifica tu estado de compra cuando se inicia (consulta "Compras"), pero esa verificación no lleva nada sobre lo que lees, y las guías funcionan sin conexión de todas formas.

La única excepción es "Revísalo": la lectura de madurez, y nombrar un producto que tu teléfono no puede reconocer, necesitan conexión porque esa lectura se hace en un servidor.
Todas las verificaciones manuales que enseña la app funcionan sin conexión.

## Contactar al soporte

Ajustes tiene un enlace "Reportar un problema".
Al tocarlo se abre **tu propia app de correo electrónico** con un mensaje ya dirigido a nosotros, rellenado previamente con tres datos técnicos para que podamos reproducir el problema: el **fabricante y modelo de tu dispositivo**, la **versión de tu sistema operativo** y la **versión de la app**.

No se envía nada a menos que presiones enviar en tu propia app de correo, y puedes borrar cualquier parte antes.
Si lo envías, recibimos esos datos y (como es un correo electrónico normal) la dirección desde la que lo enviaste.
Los usamos solo para responderte y corregir el problema.

La app nunca nos envía correos electrónicos por su cuenta.

## Compras

La app ofrece contenido de pago opcional.

Cuando haces una compra, la transacción la gestiona por completo **Google Play** (o la **Apple App Store** en iOS).
Esos servicios procesan tu pago y comparten solo una confirmación de que existe una compra válida para que la app pueda desbloquear tu contenido.

**Nunca recibimos, vemos ni almacenamos el número de tu tarjeta, tu dirección de facturación ni otros datos de pago.**

### Cómo llevamos el control de lo que has pagado

Usamos **RevenueCat**, un servicio de gestión de compras, para indicarle a la app si esta instalación tiene un desbloqueo pagado.

Cuando la app se inicia, y cuando compras o restauras una compra, envía a RevenueCat un **identificador aleatorio** que RevenueCat genera para esta instalación, el **recibo de compra** emitido por la tienda y datos técnicos básicos como tu plataforma y la versión de la app.
RevenueCat verifica el recibo con Google o Apple y responde sí o no.
Almacena ese historial de compras asociado al identificador aleatorio, que es lo que te permite restaurar una compra después de reinstalar la app o en un dispositivo nuevo.

**A RevenueCat no se le da tu nombre, tu correo electrónico ni tu cuenta de la tienda**, porque la app no tiene ninguno de ellos y nunca se los pide a la tienda.

Esta verificación también es lo que hace que los reembolsos y las cancelaciones funcionen de manera honesta: sin ella, una compra reembolsada o cancelada seguiría desbloqueada en el dispositivo indefinidamente.

RevenueCat actúa como nuestro encargado del tratamiento y maneja estos datos solo para proporcionar esta función: https://www.revenuecat.com/privacy

Los pagos se rigen por la política de privacidad de la propia tienda:

- Google Play: https://policies.google.com/privacy
- Apple: https://www.apple.com/legal/privacy/

## Actualizaciones de la app y datos técnicos

Cuando la app busca o descarga una actualización, esa solicitud va a nuestro proveedor de actualizaciones (Expo) o a la tienda de apps.
Como cualquier solicitud por internet, esto puede implicar información técnica estándar, como tu dirección IP y el tipo de dispositivo, que esos proveedores manejan conforme a sus propias políticas de privacidad.
No usamos esta información para identificarte y no recibimos un registro de tu actividad individual.

## Privacidad de los niños

La app es una guía de compras para el público general y no está dirigida a niños menores de 13 años.
No le pide información personal a nadie, así que tampoco se la pide a los niños.
Una foto tomada con "Revísalo" se lee y se descarta sin almacenarse, así que no se conserva nada de ella sobre nadie.
Si crees que un niño nos ha proporcionado información personal, contáctanos, aunque en la práctica la app no ofrece ninguna forma de que esto ocurra.

## Compartir datos

No vendemos, alquilamos ni intercambiamos tu información, y nunca transferimos nada a anunciantes, corredores de datos ni empresas de analítica.

Tres empresas manejan datos por cuenta nuestra, cada una para una sola función y nada más:

- **Cloudflare** aloja el servicio al que se envía tu foto de "Revísalo", durante el tiempo que dure la verificación. También almacena el conteo semanal descrito arriba.
- **Google** lee esa foto mediante su API Gemini, para nombrar el producto o juzgar qué tan maduro se ve, y devuelve la respuesta.
- **RevenueCat** confirma si esta instalación tiene un desbloqueo pagado y almacena el historial de compras asociado a un identificador aleatorio. Consulta "Compras" arriba.

Las tres actúan como nuestros encargados del tratamiento: manejan estos datos para proporcionar la función y para nada más.
No reciben tu nombre, tu correo electrónico ni ninguna cuenta tuya, porque la app no tiene ninguna.

## Tus derechos y opciones

Como ninguna información personal nos llega, no hay nada que podamos recuperar, corregir o eliminar en tu nombre.
Las fotos de "Revísalo" no se almacenan, así que no hay ninguna foto tuya que podamos conservar o devolverte; el conteo semanal se guarda asociado a un identificador aleatorio que no significa nada sin tu dispositivo, y vence por sí solo.
Una respuesta de pago recordada vence después de 30 días; un registro de código de acceso se conserva indefinidamente, asociado a ese mismo identificador aleatorio.

Tú mantienes el control total:

- **Para que la app deje de usar la cámara**, desactiva el permiso de cámara en la configuración de tu teléfono, o simplemente no uses "Revísalo". Nada más en la app depende de ella.
- **Para eliminar todos los datos de la app**, desinstálala. Eso elimina los identificadores aleatorios de tu dispositivo. El historial de compras que tienen RevenueCat y la tienda sigue existiendo a propósito: es lo que lee "Restaurar compras".
- **Para gestionar o cancelar una suscripción**, usa la configuración de tu cuenta de Google Play o de Apple App Store.
- **Para restaurar una compra anterior**, usa "Restaurar compras" en la pantalla de Ajustes de la app.

## Seguridad

La app almacena información solo en su propio almacenamiento privado en tu dispositivo, así que tus datos están protegidos por la seguridad de tu propio dispositivo, como el bloqueo de pantalla y el aislamiento de apps (sandboxing) del sistema operativo.

Todo lo que envía la app (una foto de "Revísalo" y la verificación de compra) viaja mediante una conexión HTTPS cifrada.
La foto se descarta en cuanto se ha leído.

## Cambios a esta política

Podemos actualizar esta política a medida que la app cambie.
Si alguna vez agregamos una función que recopile información personal (por ejemplo, cuentas, analítica o publicidad), actualizaremos esta política y la declaración de Seguridad de los datos de la app en Google Play antes de que esa función se active.

La fecha de "Última actualización" al principio de esta página siempre refleja la versión vigente.

## Contacto

Preguntas sobre esta política o sobre la privacidad en la app:

**Correo electrónico:** freshpediallc@gmail.com

**App:** Freshpedia
