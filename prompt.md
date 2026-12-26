# El prompt

Cópialo completo, cambia lo que está entre `[corchetes]` y pégalo en Claude Code, abierto en una carpeta vacía.

**Necesitas:** [Node.js](https://nodejs.org) 20 o superior, Google Chrome y [ffmpeg](https://ffmpeg.org/download.html). Si te falta algo, el prompt le pide a la IA que te ayude a instalarlo. **Sale:** un storyboard, tres variantes para escoger y, con tu aprobación, un video MP4 vertical sin audio.

```text
Haz un video vertical con un personaje 3D propio que vive un problema, pide ayuda y termina con el problema resuelto. Parece una figura de vinilo en un set de colores vivos, con la luz de una ventana sobre la pared. Todo se modela y se anima con código. El video juega con su propio tema: empieza mal hecho y termina bien hecho.

MIS DATOS
- Marca: [nombre]. Logo: [logo.png con fondo transparente]. Cuenta: [@micuenta]
- El personaje: [oficio, peinado, ropa, un accesorio] y su objeto: [un cactus en una maceta]
- El problema: [se le va la tarde repitiendo tomas y no sale ningún video]
- La solución y cómo se pide: [«Edita mi video. Las tomas están en esta carpeta.»]
- Lo que hace la solución, en 5 pasos verdaderos: [revisa las tomas, elige la buena, corta los silencios, pone subtítulos, arma las escenas]
- Una frase corta y cierta que diga el personaje: [Este cactus casi no pide agua]
- Cierre: [Tú grabas. La IA edita.] Palabra para comentar: [EDITA]
- Duración: [28 segundos]. 1080x1920, 30 cuadros por segundo.
Si mi producto no hace alguno de esos pasos, no lo muestres.

ANTES DE EMPEZAR
- Revisa si tengo Node.js 20 o superior, Google Chrome o Chromium, y ffmpeg con libx264. Si falta algo, muéstrame una sola lista: qué es, para qué sirve, cuánto pesa y si cuesta. Instálalo solo cuando te diga que sí (winget en Windows, Homebrew en Mac, el gestor de paquetes en Linux).
- Con mi permiso, instala en esta carpeta puppeteer-core y three y guarda en fuentes/ las letras en woff2, con licencia abierta. El video no debe depender de internet.
- Todo tiene que correr igual en Windows, Mac y Linux: arma las rutas con path.join y busca Chrome donde lo pone cada sistema.
- Si falta un dato de MIS DATOS, pregúntamelo en un solo mensaje. No inventes cifras, clientes, testimonios, funciones ni resultados. Lo que sea de ejemplo, dímelo.

LAS CATORCE ESCENAS
Es nuestro guion; adapta el mío con la misma estructura. Los cortes son secos.
1. 0,0-2,3 · «Este video está sin editar». El propio video sale mal: cámara torcida unos 5 grados y el personaje cortado por el borde. A los 0,4 s se suelta un clavo y el rótulo queda colgando del otro.
2. 2,3-3,8 · «Toma 4 · ¡Ay!». Acerca el dedo al cactus con curiosidad, se pincha y salta hacia atrás. «¡Ay!» entra de golpe a 350 px.
3. 3,8-5,1 · «Toma 8 · Este… eh…». Se le olvida la frase: mira arriba, se toca la cabeza; el texto se escribe a tropezones.
4. 5,1-6,9 · «Toma 12 · Se te fue la tarde». Cae rendido sobre el mostrador; con el golpe saltan el cactus y la cámara. Se hace de noche.
5. 6,9-8,7 · «12 tomas. Ningún video.» La cámara sube y aparecen las 12 fotos de la tarde, del amarillo al azul: el color cuenta las horas.
6. 8,7-11,9 · LA AYUDA. Amanece en 0,6 s. Cae una carpeta con las tomas y se abre un chat vacío; el pedido se escribe letra por letra. El personaje se asoma por debajo, lee, estira el brazo y oprime enviar.
7. 11,9-13,7 · «La IA revisa todas las tomas». Las fotos vuelan y entran en mi logo, enorme y en relieve, que se va encendiendo por dentro.
8. 13,7-15,4 · «Elige la buena». Las repetidas se caen y quedan amontonadas y oscuras; la buena crece al frente y recibe una estrella.
9. 15,4-17,6 · «Corta los silencios». La imagen está partida en tres franjas, separadas por dos tiras que dicen «silencio». Las tiras salen volando y las franjas se juntan: el personaje queda entero.
10. 17,6-19,3 · «Pone subtítulos». Habla y el subtítulo entra palabra por palabra, con la más importante el doble de grande.
11. 19,3-21,0 · «Arma las escenas». Cae una pared de otro color; el cactus salta al centro, recibe una sola gota y su flor se abre.
12. 21,0-22,7 · «Y revisa todo». El video aparece en un teléfono; se dibuja la zona segura y cae un sello verde.
13. 22,7-24,5 · «Este video ya está editado». Vuelve el plano de la escena 1 y se arregla solo: la cámara se endereza, el rótulo gira y dice lo contrario, el personaje se centra y saluda.
14. 24,5-28,0 · EL CIERRE. El rótulo cae, el personaje lo atrapa y lo sostiene en alto: es la palabra para comentar. Arriba, logo, cuenta, frase y «Comenta». Todo el texto está puesto a los 0,8 s y no se mueve más; el personaje respira y parpadea.

EL PERSONAJE
- Cabeza grande, casi esférica: con los hombros, ocupa más de medio cuadro. Cuerpo torneado, brazos de tubo que se doblan por el codo, manos con cuatro gestos (puño, señala, abierta, agarra). El pelo, unas 200 esferas pequeñas.
- La cara se maneja con números: ojos (abiertos, felices, cerrados, apretados, cansados), mirada, cejas y boca (abrir, ancho, curva, onda). Cada escena tiene una emoción que se reconoce sin leer.
- Se mueve como alguien vivo: se prepara antes de cada gesto y se pasa un poco al llegar. La cabeza empieza un cuadro antes que el cuerpo; las manos llegan un cuadro después; aretes y moño se arrastran. Siempre respira, y parpadea en momentos elegidos, no al azar.
- Las manos tocan lo que tocan: el dedo llega al botón y a la espina, los dedos rodean el rótulo. Revísalo de cerca.
- Es un diseño propio. No lo parezcas a un personaje conocido.

LUZ Y COLOR
- Un color de pared que manda y uno opuesto para rótulos y ropa. Usamos amarillo (#FFB800 en la pared) y azul cobalto (#0A2AF0), con fucsia y verde solo en la maceta y el cactus. Letra casi negra #17110A sobre lo claro, blanca sobre lo oscuro.
- La luz principal es un sol que entra por una ventana desde arriba a la izquierda: proyecta el marco, borroso, sobre la pared. La ayudan un cielo suave que rodea la escena y el rebote de la pared.
- La tarde pasa por la luz, no por un filtro: el sol baja y va de blanco cálido a naranja y a rojo, la pared se tiñe de naranja, rosado y morado, y queda azul de noche con una lámpara cálida. El brillo suave aparece solo de noche.
- Vinilo mate con un barniz leve. Sombras de contacto en todo lo que se apoya.

LETRA Y MOVIMIENTO
- Outfit 800, en relieve corto, separada de la pared: la sombra la despega del fondo. De frente y sin inclinar, salvo en la escena 1. Títulos de 132 a 186 px; rótulo, 200; palabra final, 225; frase final, 94; el pedido en el chat, de 108 a 116; etiquetas, 80 o más.
- Los textos entran en 0,2 a 0,26 s, creciendo y pasándose un poco, uno tras otro. Las cosas pesadas caen acelerando, rebotan una vez y tiemblan menos cada vez.
- Al biselar letras, los huecos finos de la «e» o la «v» se pueden tapar: revísalas y baja el bisel donde pase.
- Mide el contraste de cada texto con las sombras de la ventana encima, no sobre el color plano.

QUE SE LEA, POR ENCIMA DE CUALQUIER EFECTO
- Tamaños mínimos en 1080 de ancho: frase 72 px, palabra suelta 150 px, texto de apoyo 56 px, llamada a comentar 66 px; peso 600 o más.
- Contraste mínimo con el fondo, medido en el peor cuadro: 4,5:1 en frases grandes y 7:1 en texto de apoyo.
- Cada frase queda entera y quieta 0,3 s por palabra, y nunca menos de 1 s. Mídelo con código, desde que termina de entrar hasta que empieza a salir. La escena se puede mover; la frase, no.
- En vertical, todo lo importante va entre los 270 y los 1440 px de alto y entre los 64 y los 940 px de ancho: el resto lo tapan los botones de la aplicación. Nada cruza por encima de un texto mientras se lee.
- Deja aire alrededor de cada letra en máscaras y recortes: las tildes, la ñ, la «g» y el «¿» son lo primero que se corta.
- El cierre queda completo y quieto al menos 2,5 s: logo, «Comenta», la palabra y mi cuenta.

CÓMO SE DIBUJA
- Una página con un solo lienzo <canvas> del tamaño final y una función dibuja(t) que pinta el segundo t completo, sin depender del cuadro anterior. El mismo t da siempre la misma imagen, en cualquier orden.
- Prohibido Math.random, Date, setTimeout y las animaciones de CSS. Para el azar, una función con semilla.
- Tres archivos: datos.js (textos, colores, logo y tiempos), efectos.js (piezas que se repiten) y escenas.js. Cambiar una frase no debe tocar el dibujo.
- Espera a que carguen letras e imágenes antes del primer cuadro. Lo que no cambia se dibuja una vez y se reutiliza.
- La escena vive en three.js, en unidades reales: el alto del cuadro mide 4,2 a la altura del personaje y la cámara está a 11, para que casi no deforme. Una función convierte píxeles del cuadro en posiciones 3D; así cada letra cae donde la pediste.
- Cada cuadro es el promedio de 40 pasadas sumadas en una textura flotante. En cada una se mueven un poco la luz principal, la luz del cielo y la cámara, siempre con la misma secuencia (Halton). De ahí salen las sombras suaves y los bordes limpios. Para revisar bastan 16.
- Desenfoque de movimiento: esas 40 pasadas se reparten en 8 instantes dentro de medio cuadro.

CÓMO SE EXPORTA
- Un servidor local de Node en 127.0.0.1 y puppeteer-core abren Chrome sin ventana. No captures la pantalla: es lo más lento.
- La página pide dibuja(i/30) y codifica cada cuadro ahí mismo con VideoEncoder (WebCodecs): avc1.640029, 40 Mb/s variables, por procesador, formato annexb y un cuadro clave al empezar cada parte. Espera cuando haya más de 2 cuadros en cola y manda los trozos a Node en orden, con fetch.
- Trabaja por partes de 60 cuadros, cada una en su archivo. Si Chrome se cierra, ábrelo y sigue en la parte que falta.
- ffmpeg une las partes en orden (con -r 30 antes de la entrada, porque el H.264 suelto no trae tiempos) y deja el MP4: H.264 yuv420p, -crf 18, etiquetas bt709, 30 cuadros por segundo, faststart, sin audio.
- Compara un cuadro del MP4 con el mismo cuadro del lienzo. Si un color plano cambia más de 3 niveles de 255, o si Chrome no trae H.264, manda cada cuadro como PNG a ffmpeg con scale=out_color_matrix=bt709:out_range=tv.

TRES PASOS, SIN SALTAR NINGUNO
Primero escribe en una frase el propósito: quién mira, qué se lleva y qué hace después. Una escena que no le sirva a esa frase, sobra.
1. STORYBOARD. Dibuja con el mismo código del video un cuadro final por escena, a tamaño real, y júntalos en una hoja con el segundo, el texto y qué pasa. Muéstramela y detente hasta que la apruebe.
2. VARIANTES. Con el storyboard aprobado, dibuja las escenas 1, 9 y 14 en tres versiones que se distingan de verdad: A, la pared amarilla y la luz de ventana de aquí; B y C, con otra pareja de colores, otra luz y otra letra. Ponlas lado a lado, con letra (A, B, C…). Puedes recomendar una; elijo yo, o te pido combinar.
3. VIDEO. Solo con el storyboard y la variante aprobados. Antes del final, saca un borrador a la mitad del tamaño para revisar el movimiento. Cada versión lleva número nuevo (video_v1.mp4, video_v2.mp4); nunca reemplaces una anterior.
El video va mudo. Pon sonido solo si te lo pido. Si pido que aparezca una persona, déjala como avatar en una capa aparte, con sus tiempos, para cambiarla después por mi grabación.

ANTES DE MOSTRARME ALGO
Mira tus propias imágenes; no respondas de memoria. Con un solo «no», corrige y vuelve a mirar.
1. A 200 px de ancho, ¿leo todas las frases sin esfuerzo? ¿Ninguna está tapada, cortada o montada sobre otra?
2. ¿Cada frase cumple tamaño, contraste, tiempo y zona segura, medidos?
3. ¿Hay un color que manda y puedo señalar de dónde viene la luz? ¿Las sombras le hacen caso?
4. ¿Alguien que no conoce la marca entiende sin sonido qué es y qué hacer?
5. ¿Ningún cuadro parece plantilla, diapositiva o calcomanía?
Con el video hecho, además:
6. Saca 6 cuadros por segundo y míralos todos. Mira de a uno los 6 anteriores y los 6 posteriores a cada corte: busca saltos, bordes sin pintar y destellos que no pusiste.
7. Dibuja el mismo segundo dos veces, con otros en medio: deben salir idénticos.
8. Comprueba con ffprobe tamaño, duración, 30 cuadros por segundo y que no haya audio.
Al entregar, dime qué revisaste y qué quedó sin resolver.

LÍMITES
Usa solo mis imágenes y lo que dibujes con código. Nada de generadores de video, plantillas, logos ni pantallas de otras empresas, ni cuadros de videos ajenos.
```
