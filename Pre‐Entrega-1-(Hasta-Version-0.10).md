## Decisiones de diseño:
**Control de usuario:** Se optó por un sistema de control totalmente basado en point and click, descartando el uso de atajos de teclado. Esta decisión se fundamenta en la intención de ofrecer una experiencia más intuitiva para el usuario, facilitando la selección y el arrastre de cartas sobre el campo de batalla, así como su invocación en la ranura deseada.

**Estilo visual:** Se definió una estética gráfica de tipo Rubberhose para todo el juego. Esta elección responde tanto a una preferencia personal como a una decisión narrativa: el estilo cobrará sentido dentro del universo del juego (lore), el cual será desarrollado en versiones futuras.

**Sistema de elección inicial:** Cada partida comienza con una fase de selección de cartas tanto tipo tropa como efecto. Esta mecánica no solo permite diferenciar el juego de otros títulos del género, como Yu-Gi-Oh!, sino que también introduce variedad estratégica al ofrecer mazos aleatorios en cada enfrentamiento.

**Cartas de tipo efecto:** Se estableció que solo habrá una ranura disponible para cartas de tipo efecto. Esto busca otorgar mayor peso estratégico a dichas cartas. Además, se implementó una limitación temporal: estas cartas solo permanecerán activas durante el turno en el que son invocadas.

**Eliminación de cartas de tipo campo: **Se decidió remover temporalmente las cartas de tipo campo, ya que su inclusión podría interferir con la ambientación de un futuro modo campaña. Este modo incluirá escenarios contextuales que podrían verse afectados por la implementación de un campo genérico. No obstante, esta decisión no es definitiva.


## Explicación de las mecánicas implementadas:

**Mecánicas de Juego**
- Sistema de selección de cartas, tanto para tropas como para efectos.
- Interacción mediante selección y arrastre de cartas sobre el campo de batalla.
- Invocación de tropas en una de las cinco ranuras disponibles.

**Mecánicas del Menú**
- Configuración de opciones implementada con:
- Selector de modo ventana o pantalla completa.
- Control deslizante (slider) para ajuste de volumen.
- Selector de cursor: opción entre cursor clásico o cursor estilizado en forma de mano Rubberhose.


## Informe de Desafíos:
**- Errores de Resoluciones:** Decidi arreglarlo sacando la opcion de configuracion de Eleccion de Resolucion. Directamente con el modo ventana (Que cuando lo tocas, se pone en una ventana de 1024x768) Esa ventana vos podes editarla a la resolucion que desees, La imagen del juego es re-escalable al igual que los botones gracias a la libreria view-port.

**- Errores con imagenes de las cartas:** Cuando entraba a PantallaBatalla las imagenes de las cartas aparecian todas negras, aun asi cambiando de un array a clases hijas las mismas, El error no era de imagen, Era en las clases anteriores (PantallaSeleccionTropa y PantallaSeleccionEfecto) Una vez que seleccionabas las cartas se ponia el dispose() para ahorrar memoria, Pero esto lo que hacia era limpiar la imagen de la carta, Se quito el dispose() y las imagenes de las cartas se ven sin problemas.

**- Error de Botones: **Arreglo con ayuda del Visor de Coordenadas.