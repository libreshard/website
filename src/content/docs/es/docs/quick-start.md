---
title: Primeros pasos
description: Vincula una tablet con LibreShard y empieza a usar shards.
---

1. [Descarga](/es/download/) e instala LibreShard en tu PC, y ábrelo. La pestaña **Conectar**
   muestra un código QR para la dirección fija de la PC, `libreshard.local`, y debajo uno por cada
   red a la que está conectada la PC.
2. Escanea el de la dirección fija con la cámara de la tablet. Si no se abre (las tablets antiguas
   no abren direcciones `.local`), escanea uno de los otros: el que se abra es el correcto. O abre la
   dirección en la tablet y escribe el código de 6 dígitos.
3. Elige un shard del menú: se abre en pantalla completa. El botón flotante de la esquina superior
   izquierda cambia de shard y quita o pone la pantalla completa.

Cada código sirve una vez y durante 10 minutos. Los dispositivos vinculados aparecen en la pestaña
**Dispositivos**, donde puedes renombrarlos o desvincularlos.

## En la tablet

Con 5 shards o más, el menú muestra los últimos que abriste; con 9 o más, añade un buscador y
categorías. El engranaje del menú abre **Este dispositivo**, con ajustes que se guardan solo en esa
tablet:

- **Cambiar de shard según la app del PC:** al pasar a otra app en la PC, la tablet abre el shard
  hecho para ella (uno cuyas apps la incluyen). Desactivado de entrada.
- **Al abrir la página, mostrar:** el menú, o un shard que elijas, para una tablet que siempre se usa
  para lo mismo.
- **Botón flotante:** ponlo en cualquier esquina, hazlo más grande o deja que se atenúe cuando no se
  usa.
- **Abrir los shards en pantalla completa** y **Vibrar al pulsar**, los dos activados de entrada.

Una tablet que se vinculó con un QR por la IP de la PC recibe un aviso en su menú, y una fila
**Dirección** en **Este dispositivo**, para pasar a la dirección fija. Primero comprueba que la
tablet llega a `libreshard.local` y después la pasa allí como el mismo dispositivo, con sus ajustes,
así que sigue funcionando cuando el router le da a la PC otra IP. Un acceso directo en la pantalla de
inicio a la dirección anterior deja de funcionar: vuelve a crearlo desde la nueva.

## Una pantalla táctil en la propia PC

Si tu PC tiene pantalla táctil, no necesitas tablet: la tarjeta **Esta PC** de la pestaña
**Conectar** abre los shards en una ventana de la PC. Tocarla nunca le quita el foco a la app que
está delante, así que las teclas siguen llegando a esa app. Coloca la ventana en la pantalla táctil;
recuerda dónde la dejas.

- Mientras la propia ventana de LibreShard está delante, el panel no pulsa nada y te lo avisa:
  cambia primero a la app que quieres controlar.
- En Windows y macOS, **Ajustes → Panel de esta PC siempre visible** lo mantiene encima de las demás ventanas.
- **Ajustes → Panel de esta PC: cambiar de shard según la app** abre el shard hecho para la app a la
  que pasas, como la opción de la tablet.
- En Linux el panel tiene su propia barra: arrástrala para mover la ventana, arrastra la esquina
  para cambiar su tamaño y usa × para cerrarla. Allí siempre queda encima.

## Crea tu propio shard

Un shard es una carpeta con un `manifest.json` y un `index.html`: si sabes hacer una página web,
sabes hacer uno. [Crea un shard](/es/docs/create-a-shard/) te explica cómo.
