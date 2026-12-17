# PEC3 — Manovich Reloaded

### Dos ejemplos contemporáneos de hibridación de medios: Meshtastic y WLED

**Asignatura:** Cultura Digital · Universitat Oberta de Catalunya (UOC)  
**Autor:** Cristian Rodríguez Castro  
**Formato:** ensayo abierto en Markdown · **Fecha:** Diciembre de 2026

---

## Introducción

En *El software toma el mando*, Lev Manovich analiza cómo el software permite que técnicas procedentes de medios distintos se mezclen y generen experiencias que no podrían explicarse como una simple suma de sus partes. Esa es la idea de **hibridación de medios** que utilizo en estos dos casos: Meshtastic, relacionado con las comunicaciones descentralizadas, y WLED, centrado en la relación entre sonido e iluminación.

Ambos ejemplos demuestran que la programación de microcontroladores no se limita al control de dispositivos electrónicos, sino que también permite desarrollar nuevas formas de comunicación y representación de la información.

## 1. Meshtastic: la radio que se convierte en mensajería digital

![Esquema de hibridació de Meshtastic: móvil, Bluetooth, nodos LoRa y geolocalización](img/meshtastic_hibridacion.svg)

*Figura 1. Esquema conceptual original de las tecnologías que combina Meshtastic.*

![Dispositivo T-Beam ejecutando Meshtastic](https://upload.wikimedia.org/wikipedia/commons/thumb/3/3d/Meshtastic_T-Beam.jpg/960px-Meshtastic_T-Beam.jpg)

*Figura 2. Nodo T-Beam con Meshtastic. Fotografía: [Chiffre01, Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Meshtastic_T-Beam.jpg), [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).*

### Una forma diferente de comunicarse

Meshtastic es un proyecto abierto que aprovecha radios **LoRa** y firmware comunitario para intercambiar mensajes sin depender directamente de una red de telefonía móvil o de Internet. Su particularidad es la organización en **red mallada**: un dispositivo puede retransmitir paquetes destinados a otro, ampliando la zona de comunicación sin utilizar un servidor central. Un teléfono puede funcionar como interfaz mediante Bluetooth, aunque no todos los nodos necesitan permanecer conectados a un móvil para participar en la red. Algunos equipos también disponen de posicionamiento GNSS, cuya información puede representarse sobre un mapa cuando se configura su difusión (Meshtastic, s. f.).

Podríamos pensar que es simplemente un walkie-talkie moderno. Sin embargo, la experiencia es distinta: en lugar de hablar y escuchar en tiempo real, el usuario escribe mensajes en una interfaz, parecida a una aplicación de mensajería, mientras que los datos viajan por una infraestructura de radio de baja velocidad. La comunicación se convierte en paquetes, saltos entre nodos, identificadores y opcionalmente, posiciones geográficas. El dispositivo físico deja de ser el único centro de la experiencia, su funcionamiento también depende de protocolos, firmware y aplicaciones.

### ¿Por qué es una hibridación?

Desde la perspectiva de Manovich (2013), el valor del proyecto está en que **recombina técnicas de medios diferentes**. De la radio hereda la transmisión inalámbrica a larga distancia; de aplicaciones de mensajería instantenea y las aplicaciones móviles toma la organización de mensajes, los contactos y las interfaces gráficas; de la cartografía digital incorpora (cuando procede) la representación espacial. Estas partes no se presentan por separado: el software las coordina para crear una forma específica de comunicación localizada y descentralizada.

El resultado no es solo "radio y chat". La red mallada cambia la relación entre emisor y receptor: un usuario también puede actuar como intermediario de otros mensajes. Es una idea especialmente interesante desde la cultura digital, porque reduce la dependencia de algunas infraestructuras centralizadas al apoyarse en la cooperación entre dispositivos y personas. Aquí encuentro un paralelo con el modelo abierto del propio proyecto: su desarrollo también depende de contribuciones distribuidas.

Esta integración no se limita a reunir varias tecnologías en un mismo dispositivo. El software permite que la información transmitida por radio se interprete como conversaciones, identificadores de usuarios o posiciones representadas en un mapa. De este modo, una infraestructura de comunicación por radio termina ofreciendo funciones que tradicionalmente asociamos a servicios digitales de mensajería.

### Mi valoración

Meshtastic es un ejemplo de cómo una tecnología consolidada, como la radiocomunicación, puede adquirir nuevas funcionalidades cuando se integra con aplicaciones y protocolos digitales. Es relevante para actividades de campo, aprendizaje de redes y situaciones sin cobertura convencional. A pesar de todo esto, **no sustituye a Internet ni a las redes móviles**: LoRa dispone de una capacidad limitada y la comunicación depende de distancia, obstáculos, configuración y disponibilidad de nodos. Precisamente esas limitaciones ayudan a entender la hibridación: el nuevo medio no conserva todas las propiedades de los anteriores, sino que selecciona algunas y construye una experiencia diferente.

**Recursos:** [Sitio oficial](https://meshtastic.org/) · [Documentación de introducción](https://meshtastic.org/docs/introduction/) · [Algoritmo de difusión en malla](https://meshtastic.org/docs/overview/mesh-algo/)

---

## 2. WLED: cuando la música se convierte en luz programable

![Esquema de hibridación de WLED: audio, procesamiento ESP32 e iluminación](img/wled_hibridacion.svg)

*Figura 3. Esquema conceptual original de la integración de sonido, software e iluminación LED.*

![Ejemplo de tira de iluminación LED](https://upload.wikimedia.org/wikipedia/commons/thumb/7/70/LED_light_strip.jpg/960px-LED_light_strip.jpg)

*Figura 4. Tira LED ilustrativa; no representa necesariamente una instalación con WLED. Fotografía: [Maksym Kozlenko, Wikimedia Commons](https://commons.wikimedia.org/wiki/File:LED_light_strip.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).*

### De la luz controlada a la luz expresiva

WLED es un firmware de código abierto para controlar tiras y matrices LED direccionables mediante microcontroladores como el ESP32. Permite utilizar efectos, paletas de color, escenas, interfaces web y mecanismos de sincronización. Una de sus funciones más interesantes es **Audio Reactive**, que adapta efectos luminosos al sonido que recibe a través de un micrófono, una entrada de audio o datos procedentes de otros dispositivos, según el montaje (WLED Project, s. f.).

La iluminación eléctrica tradicional tiene la función práctica de hacer visible un espacio. Incluso cuando se introdujeron reguladores y luces de colores, el usuario solía decidir directamente qué luz encender o qué color mostrar. En WLED, por el contrario, el comportamiento visual puede depender de una señal que cambia continuamente. Intensidad, ritmo o determinadas características de la música se transforman en animaciones luminosas calculadas por software. El usuario ya no controla únicamente una lámpara, configura las reglas que producen una composición audiovisual.

### ¿Dónde aparece la hibridación?

Este caso combina al menos tres lenguajes: el **sonido**, la **imagen en movimiento** y la **iluminación física**. La señal sonora entra en el sistema y se convierte en datos que permiten modificar colores, patrones, intensidades o transiciones. Los algoritmos generan una representación visual que cambia con el tiempo, mientras los LED trasladan esa representación al espacio real. Las interfaces web y los protocolos de red permiten guardar efectos, ajustar parámetros y sincronizar instalaciones.

Siguiendo las ideas de Manovich, no estamos simplemente ante música acompañada de luces. La hibridación aparece cuando propiedades de un medio condicionan el comportamiento de otro: el audio se vuelve un parámetro de la imagen luminosa y esta responde con reglas programadas. **La relación entre ambos es operativa**, no solo decorativa. El mismo conjunto de componentes puede generar experiencias distintas modificando los algoritmos, algo que no se conseguiría con una iluminación fija sin control programable.

### Mi valoración

WLED representa el modo en que el software convierte hardware económico en una herramienta creativa. El usuario puede experimentar con colores, sensores, redes y audio sin diseñar desde cero un sistema completo de control. Esto facilita la participación de aficionados, artistas y desarrolladores, y explica la importancia de los repositorios abiertos y las comunidades de intercambio.

La integración no es automática, para que las luces reaccionen a la música se necesita configurar una fuente de audio y disponer de un montaje compatible. La calidad de la experiencia depende de la latencia, del procesamiento y de las características físicas de los LED. Por eso veo WLED como un ejemplo convincente de hibridación: **el software amplía el medio físico**, pero no elimina sus condicionantes materiales.

Por ejemplo, cuando el sistema recibe una señal musical, puede analizar características como la intensidad o determinadas frecuencias para convertirlas en cambios de color, brillo y movimiento. La información sonora deja de utilizarse únicamente para producir audio y pasa a intervenir directamente en la creación de una representación visual. Esta transformación es posible gracias al procesamiento que realiza el software.

**Recursos:** [Proyecto y código fuente](https://github.com/wled/WLED) · [Documentación oficial](https://kno.wled.ge/) · [Audio Reactive](https://kno.wled.ge/advanced/audio-reactive/)

---

## Conclusión

Meshtastic y WLED operan en ámbitos diferentes, pero comparten un rasgo, el software combina técnicas que anteriormente estaban distribuidas entre dispositivos o medios distintos. En Meshtastic, la radio se integra con formas de mensajería y cartografía digital; en WLED, el sonido condiciona la generación de luz y movimiento visual. En ninguno de los dos casos basta con enumerar componentes. Lo interesante, siguiendo a Manovich, es comprender la **nueva experiencia que surge de su interacción** y también sus límites técnicos, sociales y culturales.

## Bibliografía y enlaces de consulta

1. Manovich, L. (2013). *Software Takes Command*. Bloomsbury Academic. [Presentación oficial del autor](https://manovich.net/index.php/projects/software-takes-command).
2. Manovich, L. (2007). *Understanding Hybrid Media*. [Texto del autor](https://manovich.net/index.php/projects/understanding-hybrid-media).
3. Meshtastic. (s. f.). *Introduction*. [Documentación oficial](https://meshtastic.org/docs/introduction/).
4. Meshtastic. (s. f.). *Mesh Broadcast Algorithm*. [Documentación oficial](https://meshtastic.org/docs/overview/mesh-algo/).
5. WLED Project. (s. f.). *WLED*. [Repositorio oficial](https://github.com/wled/WLED).
6. WLED Project. (s. f.). *Audio Reactive WLED*. [Documentación oficial](https://kno.wled.ge/advanced/audio-reactive/).

## Créditos de imágenes

Consulta también [créditos y licencias de las imágenes](CREDITOS_IMAGENES.md).

- **Figura 1:** esquema explicativo original para esta PEC, elaborado con IA.
- **Figura 2:** Chiffre01, *Meshtastic T-Beam.jpg*, Wikimedia Commons. [Fuente](https://commons.wikimedia.org/wiki/File:Meshtastic_T-Beam.jpg), licencia [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
- **Figura 3:** esquema explicativo original para esta PEC, elaborado con asistencia digital.
- **Figura 4:** Maksym Kozlenko, *LED light strip.jpg*, Wikimedia Commons. [Fuente](https://commons.wikimedia.org/wiki/File:LED_light_strip.jpg), licencia [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Imagen ilustrativa de una tira LED, no de WLED en funcionamiento. No se han realizado modificaciones de las fotografías enlazadas.

## Licencia y reutilización

El texto del ensayo y los esquemas creados para esta PEC se publican bajo [Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)](LICENSE.md). Esta licencia no se aplica a los materiales de terceros [créditos y licencias de imágenes](CREDITOS_IMAGENES.md), ni al software de Meshtastic y WLED, que mantiene sus propias licencias.

## Declaración de uso de inteligencia artificial

Se ha utilizado ChatGPT (OpenAI) como apoyo en la búsqueda y contraste inicial de fuentes, la planificación de la estructura, la preparación de una versión redactada del ensayo, la revisión del MD y la elaboración de los esquemas gráficos.
