# Riverside Tower · V2

**Pausa en el segundo 12.** Desde la calle, el polvo tapa casi toda la fachada. Desde el aire puedes ver hasta dónde llega la nube. Desde la azotea todavía se distinguen las ventanas de los últimos pisos.

[**Descargar el ZIP · 33 MB**](https://github.com/IngAlejandrodcb/claude-videos/archive/refs/tags/riverside-tower-v2.zip) · [Ver el tráiler · 20 s](https://raw.githubusercontent.com/IngAlejandrodcb/claude-videos/main/riverside-tower/media/riverside-tower.mp4)

![La misma torre ficticia en el segundo 12 de la simulación, vista desde la calle, desde el aire y desde una azotea.](tres-camaras.jpg)

¿Qué toma te parece más real? [Cuéntamelo en X](https://x.com/909286986753695749/status/2137025204542931264).

## Pruébalo

Descomprime el ZIP de la [versión 2](https://github.com/IngAlejandrodcb/claude-videos/releases/tag/riverside-tower-v2) y abre el archivo `riverside-tower/index.html` en tu navegador. El HTML pesa 43,9 MB y contiene todo lo necesario para funcionar sin conexión.

1. Pulsa **Espacio** para pausar y luego **5** para saltar al segundo 12.
2. Pulsa **C** y elige **Street level**, **Aerial** o **Rooftop**. El reloj queda detenido mientras cambias de cámara.
3. Acerca la imagen con la rueda o con dos dedos. Arrastra para encuadrar y pulsa **Espacio** para continuar la caída.

En el móvil, toca la pantalla y usa los botones de planos y cámara. Para llegar al segundo 12, elige el plano **The collapse**.

| Control | Función |
| --- | --- |
| **M** | Activar o silenciar el sonido estéreo |
| **C** | Elegir una cámara 3D o volver al montaje **Director’s cut** |
| **1** a **7** | Saltar al inicio de un plano |
| **,** y **.** | Retroceder o avanzar un fotograma |
| **0** | Restablecer el zoom |
| **R** | Volver al principio |
| **F** | Pantalla completa |
| **G** | Ocultar o mostrar los rótulos |

## Cómo se hizo

Riverside Tower es un edificio ficticio de 38 pisos. Para esta simulación visual trabajé con Codex y Three.js. La torre se fragmenta en 3D y la luz del atardecer atraviesa una nube de polvo volumétrico. Las cámaras comparten el mismo reloj, así que puedes cambiar de posición sin que cambie el instante de la caída.

El montaje de siete planos dura 26 segundos. Se renderizó a partir de la escena de Three.js a 1080p y 24 fotogramas por segundo, con iluminación y reflejos por trazado de rayos híbrido, desenfoque de movimiento y corrección de color. El reproductor selecciona HDR10 cuando la pantalla y el navegador admiten HDR y AV1 de 10 bits. También incluye una versión SDR.

Las vistas interactivas se calculan en el navegador y requieren WebGL 2 con soporte para color de punto flotante. Su fluidez depende del equipo.

Los fondos urbanos y la textura de hormigón se generaron para el proyecto. La mezcla combina sonido ambiente y efectos de síntesis. Los entornos de iluminación son de Greg Zaal (CC0). El archivo incluye los créditos y las licencias de Three.js, fflate, Inter y Barlow Condensed.
