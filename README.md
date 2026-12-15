# Cuaderno de entreno

**Cuaderno de entreno** es una app web para el móvil que sustituye a la libreta del gimnasio. Con ella creas tus entrenamientos y anotas peso, repeticiones y descansos de cada serie mientras entrenas. Además, guarda tu historial para que veas lo que hiciste la última vez.

Se usa con una mano y entre series. Casi todo se hace con pocos toques y sin teclear: los números se cambian manteniendo pulsado y arrastrando, se desliza para pasar de ejercicio y el descanso arranca solo al marcar una serie.

La app se desarrolla mientras se usa de verdad en el gimnasio. Lo que molesta o falta se anota desde la propia app con las notas de desarrollador, y cada versión nueva resuelve esas notas. Abajo está el historial completo de versiones.

**Ábrela aquí:** https://suku60.github.io/cuaderno-entreno/

En el iPhone, ábrela en Safari y usa *Compartir › Añadir a pantalla de inicio* para tenerla como una app más, con su icono.

---

## Índice

- [Qué puedes hacer](#qué-puedes-hacer)
- [Funciones de desarrollador](#funciones-de-desarrollador)
- [Tus datos](#tus-datos)
- [Cómo está hecha](#cómo-está-hecha)
- [Historial de versiones](#historial-de-versiones)

---

## Qué puedes hacer

### Entrenamientos y biblioteca
- **Crea tus entrenamientos.** Les pones nombre, color e icono (mancuerna, grupos musculares, calentamiento o cardio). Después añades ejercicios de tu lista o creas otros nuevos.
- **Ajusta cada ejercicio.** Eliges el número de series y escribes un objetivo libre, por ejemplo «3 × 8–10». Hay tres tipos: peso y repeticiones, solo repeticiones o tiempo. También se puede marcar como unilateral (izquierda y derecha) o como calentamiento.
- **Reordena** arrastrando las tarjetas. Para quitar un ejercicio, deslízalo hacia un lado o toca la papelera.
- **Biblioteca** con tus entrenamientos y ejercicios, favoritos (★) y un catálogo de **Sugeridos**: entrenamientos tipo y ejercicios por grupo muscular, basados en guías de entrenamiento de fuerza.
- **Técnica y nota fija** por ejercicio: un recordatorio con título y texto que aparece siempre al hacerlo.

### Durante el entreno
- **Marca cada serie con ✓.** Debajo ves «Antes», con lo que hiciste la última vez. «Marcar todas» rellena las series de golpe.
- **Números sin teclear:** mantén pulsado un número y arrastra arriba o abajo; cuanto más arrastras, más rápido cambia. Si prefieres el teclado, toca una vez.
- **Descanso automático** al marcar una serie, con −15 s, +15 s y saltar. Una barra muestra lo que queda y el tiempo parpadea al final.
- **Pasar de ejercicio:** desliza la tarjeta, toca los nombres de arriba, usa las flechas de abajo, toca dos veces el borde de la pantalla o arrastra hacia arriba al final de la página.
- **Estados claros:** cada ejercicio está *pendiente*, *en curso*, *completado* (verde) o *hoy no* (naranja).
  - Los completados y saltados quedan bloqueados bajo un velo para evitar toques por error.
  - Se desbloquean con su botón o desmarcando una serie.
  - El color siempre va acompañado de icono y texto.
- **Calentamiento** en rojo claro, con llamas animadas.
- **Nota de hoy** por ejercicio, y **Deshacer** al borrar series o notas.
- **Celebración** con animación y sonido al completar un ejercicio. El sonido se puede quitar.
- Si sales del entreno, una **barra fija** te permite volver a él con el descanso en marcha.

### Historial y exportar
- **Historial** de todos tus entrenos.
- **Exportar** el día, los últimos 7 días o todo, en formato de texto para copiar o guardar como .txt.

### Personalización
- **Modo claro, oscuro o automático.**
- **Dos estilos visuales**, que solo cambian el aspecto: todo funciona igual con los dos.
  - **Recto · Tech**: esquinas rectas, bordes marcados y colores vivos.
  - **Material**: Material Design 3 de Google, con letra Roboto e iconos Material Symbols.
- **Iconos propios** en toda la app, que se adaptan al color de cada botón y al tema.
- **Animaciones al estilo Material:** transiciones entre pantallas, onda al tocar y listas escalonadas. Se desactivan si el móvil pide reducir el movimiento.
- **Guía rápida** paso a paso dentro de la app.

---

## Funciones de desarrollador

La app incluye herramientas para mejorarla mientras se usa. Se activan en **Ajustes › Modo desarrollador**. Sin ese modo, la app no muestra notas ni herramientas.

### Notas de mejora
- Un **lápiz flotante** abre las notas desde cualquier pantalla.
- Cada nota tiene un tipo: **Fallo**, **Incomodidad**, **Idea** o **Gesto**.
- Cada nota guarda sola la **pantalla**, el **ejercicio** en el que estabas, la **fecha** y la **versión** de la app.
- Mantén pulsada una nota tuya para **editar** su texto.
- Cada nota está **abierta** o **hecha**. Las resueltas indican en qué versión se resolvieron.

### El ciclo de mejora
1. Durante el entreno, anota con el lápiz lo que quieras cambiar.
2. Cuando quieras una versión nueva, abre las notas y toca **«Copiar notas pendientes»**. Se copian todas las notas abiertas con su código, tipo, versión, contexto y fecha.
3. Pega ese texto en el chat con Claude, que implementa los cambios y publica la versión nueva en este repositorio.
4. Al abrir la versión nueva, **las notas resueltas se marcan solas como hechas**, con «resuelta en» y la versión.

### Otras herramientas
Si mantienes pulsado el lápiz, se abre el menú de herramientas:
- **Registrar gesto.** Graba lo que haces con el dedo (toques, movimientos, scroll y las decisiones del deslizar) y lo guarda con una nota. Así se pueden corregir los gestos que fallan con datos reales.
- **Tipos de letra.** En Ajustes, eliges la letra de tres grupos: títulos, texto y botones. Hay 17 opciones: 16 letras de Google Fonts y la del sistema.
- **Guía de desarrollador** dentro de la app.

### Uso en equipo (versión dentro de Claude)
Cuando la app se abre como artefacto de Claude:
- Cada persona entra con su cuenta.
- Quien no es el propietario pide el acceso de desarrollador y el propietario lo aprueba.
- El propietario revisa una a una las notas de los demás en **«Notas del equipo»**: las aprueba o las descarta. Solo se aplican las aprobadas.
- Nadie puede borrar las notas de otra persona.

---

## Tus datos

- En esta versión de GitHub Pages **todo se guarda en tu propio dispositivo**, en el almacenamiento del navegador: entrenos, rutinas, ejercicios, notas y ajustes. Nada se envía a ningún servidor.
- En **Ajustes › Copia de seguridad** puedes:
  - Copiar todos tus datos en un texto.
  - Restaurarlos desde un archivo de copia o pegando el texto, por ejemplo para pasar a otro navegador o a otro teléfono.
- Si borras los datos de Safari para este sitio, se borran también los de la app. Haz una copia de vez en cuando.

---

## Cómo está hecha

- **Una sola página HTML** con su CSS y su JavaScript, sin dependencias ni paso de compilación. `index.html` es la app entera.
- Los iconos de la app están en `iconos-1.css` e `iconos-2.css`, como máscaras WebP que toman el color del texto.
- `apple-touch-icon.png`, `icon-512.png` y `manifest.webmanifest` sirven para instalarla en la pantalla de inicio.
- **El mismo código** funciona como artefacto de Claude, con nube, cuentas y notas compartidas, y como página independiente, con todo guardado en el dispositivo. La app detecta dónde se está ejecutando.
- Se ha diseñado siguiendo pautas de usabilidad móvil:
  - Botones de 44–48 px.
  - Acciones frecuentes al alcance del pulgar.
  - Estados que no dependen solo del color.
  - Respeto a «reducir movimiento».

---

## Historial de versiones

Cada versión recoge los cambios pedidos en las notas de la versión anterior.


### Versión 0.28 · 15 dic 2026

- Versión independiente: la app funciona también fuera de Claude (en GitHub Pages), para poder usarla en iPhones con iOS 18 que ya no abren artefactos. Allí todo se guarda en el propio teléfono y tú eres el propietario.
- Notas de desarrollador: nuevo botón «Copiar notas pendientes» que copia todas las notas abiertas, con su código, tipo, versión, contexto y fecha, listas para pegarlas en el chat con Claude.
- Al abrir una versión nueva, las notas que se resolvieron en ella se marcan solas como hechas, con «resuelta en» y su versión.
- Ajustes › «Copia de seguridad»: copia todos tus datos de este dispositivo en un texto y restáuralos pegándolo, por ejemplo para pasar de un navegador a otro.

### Versión 0.27 · 11 dic 2026

- Un ejercicio completado también se desbloquea desmarcando una sola serie: toca el ✓ de cualquier serie y el ejercicio vuelve a «En curso». «Desmarcar todas» sigue funcionando igual.
- Ajustes › «Estilo»: puedes cambiar el aspecto de la app. El de siempre se llama «Recto · Tech». El nuevo, «Material», sigue Material Design 3 de Google: botones en píldora (relleno, tonal y con contorno), tarjetas con contorno fino, chips, interruptor, hojas y avisos de Material, letra Roboto, colores de Material en modo claro y oscuro, e iconos Material Symbols.
- Cambiar de estilo solo cambia el aspecto: entrenos, historial, notas, gestos, bloqueos y todo lo demás funcionan igual con los dos.

### Versión 0.26 · 9 dic 2026

- Pantalla de carga: aparece lo primero, con la mancuerna y una barra, y se va cuando la app ya tiene sus estilos y letras, así no se ve la app sin estilo. Respeta el modo claro u oscuro elegido.
- Animaciones al estilo de Google (Material 3): al entrar en una pantalla más profunda (editar, añadir) llega desde la derecha y al volver desde la izquierda; entre pantallas del mismo nivel hay un fundido suave. Las listas entran escalonadas.
- Al tocar un botón sale una onda desde el punto exacto del dedo.
- Deslizar entre ejercicios es más natural: la tarjeta sigue al dedo, resiste como una goma si no hay más ejercicios, y basta con un gesto rápido para cambiar aunque no recorras mucha distancia. Si no llegas, vuelve a su sitio con suavidad.
- Las hojas de notas y herramientas se cierran arrastrándolas hacia abajo, igual que en Android. La del registro de gestos no, para no perder la grabación.
- Si el móvil tiene activado reducir movimiento, estas animaciones no se muestran.
- Esquinas más cuadradas en toda la app (radio de 8 a 4 px).
- Modo desarrollador: nuevo apartado «Tipos de letra» en Ajustes para elegir la letra de títulos, texto y botones.

### Versión 0.25 · 4 dic 2026

- El botón redondo de añadir ejercicio de la lista de arriba solo aparece cuando «+ Ejercicio» no se ve en absoluto; si «+ Ejercicio» asoma, ya no salen los dos.
- Modo oscuro en negros suaves en lugar de morados: fondo, tarjetas, bordes, barras y textos secundarios pasan a grises casi negros. Los colores vivos no cambian.
- Botones a la medida de su texto: cada botón ocupa lo que necesita su texto y este no se corta ni se parte en dos líneas. Si en una fila no caben, pasan a la línea siguiente. En la biblioteca, «Entrenamientos» ya no se corta.
- Textos de botón más cortos donde no cabían: «Marcar todas» (antes «Marcar todas las series hechas») y «Entreno en curso» en los botones de empezar mientras hay uno abierto.

### Versión 0.24 · 4 dic 2026

- Nombre de ejercicio recortado: aparece un botón «…» en un rectángulo junto al nombre. Mantenerlo pulsado (o tocarlo) enseña el nombre completo sin abrir la edición; mantener pulsado el nombre sigue abriendo «Editar ejercicio».
- En el entreno, mantener pulsada la técnica o la nota fija la abre para editarla, igual que su botón «Editar».
- Revisión del ancho: ninguna pantalla se desplaza ya hacia los lados aunque algo se salga al arrastrar.
- «Ajustes» está siempre al final de todas las pantallas, también en el entreno y en los editores. Desde Ajustes, «Volver» te devuelve a donde estabas, sin perder lo que estuvieras editando.
- Cada entrenamiento puede llevar un icono (mancuerna, grupos musculares, calentamiento o cardio) sobre su color; se elige en «Editar entrenamiento» y se ve en Inicio, la biblioteca y el historial.
- Menos texto donde el icono basta: abajo, «Anterior» y «Siguiente» son solo icono (Siguiente sigue mostrando el próximo ejercicio), «Descanso» muestra el icono y el tiempo, y en el descanso «Saltar» y «Cerrar» son solo icono y −15 s / +15 s muestran «15 s» con su icono. «Inicio» de la barra de arriba es solo la casa.
- Calentamiento en rojo claro: la etiqueta, el botón, el borde de la tarjeta, la banda de arriba y su nombre en la lista. Mientras no está completado, unas llamas suben despacio por detrás de la tarjeta.
- Descartar, eliminar y terminar usan un rojo algo más oscuro con texto e iconos negros, con buen contraste.

### Versión 0.23 · 4 dic 2026

- Iconos nuevos en toda la app (tandas 01 a 05 y 51 a 71): navegación, guardar, editar, eliminar (papelera), deshacer, inicio, entreno en curso, descanso, estados del ejercicio, biblioteca, tipos de ejercicio, grupos musculares, ajustes y herramientas de desarrollador.
- Los iconos toman el color de cada botón y se adaptan al modo claro y oscuro.
- Sustituyen a los símbolos de texto que había (‹, ›, +, ×, ✕, ↑, ↓, ★, ⚙, C🔥) y a los dibujos anteriores de serie hecha, «Hoy no», nota de hoy y lápiz de notas. Los botones hacen exactamente lo mismo que antes.
- La etiqueta de estado lleva su icono y un candado: «Completado» o «Hoy no», bloqueado hasta desbloquearlo.
- Los avisos llevan un icono de confirmación o de error, y la línea de sincronización de Inicio uno de nube pendiente o de todo correcto.
- La mancuerna es el icono de la app en la pestaña del navegador y en el título de Inicio.

### Versión 0.22 · 4 dic 2026

- Revisión de estados: cada ejercicio tiene un único estado (pendiente, en curso, completado u «Hoy no») que se deduce de las series y se aplica igual en la tarjeta, la banda de arriba, la lista de ejercicios y la pantalla de terminar.
- El estado ya no se indica solo con color: la tarjeta muestra una etiqueta «✓ Completado» o «⏭ Hoy no» bajo el nombre; en la lista de arriba, un ejercicio completado lleva borde verde y uno saltado borde naranja discontinuo y nombre tachado; en «Terminar entrenamiento» cada ejercicio lleva su icono.
- El bloqueo de un ejercicio completado o saltado no depende solo del velo: la app tampoco deja cambiar sus series, añadir o quitar series ni saltarlo, ni siquiera con el teclado o un lector de pantalla. «Desmarcar todas» y «Recuperar ejercicio» siguen desbloqueándolo.
- Los cambios de estado (completado, saltado, recuperado) se anuncian a los lectores de pantalla.
- Botones más fáciles de acertar con el pulgar: la barra de abajo (Anterior, Descanso, Siguiente) pasa a 48 px de alto; «Terminar», volver y «Guardar» de arriba a 44 px; los nombres de ejercicio de arriba y los botones pequeños a 40 px; la ✕ roja de series y notas mantiene su tamaño pero acepta el toque en un área de unos 40 × 44 px.
- «Siguiente ›» muestra debajo el nombre del próximo ejercicio.
- En el entreno, el lápiz de notas es más pequeño y se pega al borde para no tapar el botón ✓ de las series.
- El consejo «Mantén pulsado un número…» aparece debajo de las series en lugar de encima, para que las series queden más arriba.

### Versión 0.21 · 4 dic 2026

- Editar ejercicio: el botón «Guardar» (con un icono de visto) está ahora arriba a la derecha, en la barra fija, en lugar de abajo.
- En el entreno, la banda de arriba con el nombre y el número del ejercicio tiene un borde verde cuando el ejercicio está completado y naranja cuando lo has saltado con «Hoy no».
- Un ejercicio completado o saltado queda cubierto por un velo transparente verde o naranja que impide tocar series, notas y botones por error. Se desbloquea con el botón que cambió su estado: «Desmarcar todas» o «Recuperar ejercicio». Puedes seguir deslizando para cambiar de ejercicio.
- Notas de desarrollador: mantén pulsada una nota de tu lista para editar su texto («Guardar cambios» o «Cancelar»). Solo se pueden editar las tuyas.

### Versión 0.20 · 3 dic 2026

- Añadir ejercicios: ya no se cierra al tocar uno. Ahora marcas varios con «Elegir» y los añades de golpe con el botón de abajo («Añadir N ejercicios»), tanto en el entreno como en el editor de entrenamiento.
- Editor de entrenamiento: mantén pulsada una tarjeta de ejercicio (fuera de los campos) y arrástrala hacia arriba o abajo para reordenar. Como en la barra superior del entreno: la tarjeta sigue al dedo, las demás se apartan, no se sale de la lista y la pantalla se desplaza sola cerca de los bordes. Deslizar de lado para quitar sigue igual.
- Nuevo botón «C🔥» debajo de «Hoy no»: marca el ejercicio como calentamiento y pone la etiqueta resaltada «Calentamiento» junto al nombre. Se guarda en el entrenamiento para la próxima vez y en el historial.
- El mensaje de ejercicio saltado es naranja, igual que el botón, y la tarjeta de un ejercicio saltado tiene borde naranja. La tarjeta de un ejercicio completado tiene borde verde.
- Las notas fijas son notas como las demás: tienen título (por defecto «Nota fija»), se editan con «Editar» y se eliminan con su ✕ (con «Deshacer»). Para volver a escribir una, usa Editar ejercicio › Nota fija.
- Al eliminar una serie, el botón «Deshacer» aparece en el hueco donde estaba la serie, durante 10 segundos.
- Mantén pulsado el nombre de un ejercicio en el entreno para editarlo. Si el nombre ocupa más de dos líneas se corta con «…»; al pulsarlo se ve entero en una ventanita encima que se desvanece al soltar (para editarlo hay que mantener algo más).
- Mantén pulsado un entrenamiento en Inicio para editarlo directamente.
- Animación al marcar un favorito: rebote de la estrella con chispas, en las listas y en los editores.
- Las notas nuevas salen como «Idea» por defecto.
- El modo desarrollador está activo por defecto para el propietario (si lo apagas en Ajustes se respeta tu elección en ese dispositivo).

### Versión 0.19 · 3 dic 2026

- Barra superior fija: sin esquinas redondeadas arriba, sin el doble borde (el borde de la cabecera sin fijar sobresalía por debajo) y ya no se «reconstruye» al cambiar de ejercicio: antes se volvía a dibujar fijada, se encogía y se desvanecía a la vez que se animaba la tarjeta. Ahora vuelve arriba antes de cambiar y la animación de progreso se mantiene. Al marcar series la barra de ejercicios ya no salta a su posición inicial.
- Un pequeño margen entre la cabecera y la tarjeta principal del ejercicio.
- Botones de la parte inferior del ejercicio: «+» amarillo y cuadrado para añadir serie, lo más a la derecha de la fila; la nota pasa a un cuadrado verde con el icono del lápiz (mismo tamaño), a su izquierda.
- «Quitar serie» ya no está abajo: cada serie tiene una ✕ roja pequeña justo debajo de su número, sin confirmación. Al borrar sale «Deshacer» durante 10 segundos. Siempre queda al menos una serie.
- «Hoy no» sube a la cabecera de la tarjeta, justo a la derecha del título del ejercicio, como cuadrado naranja con un icono de saltar.
- La técnica ahora es una nota con título y descripción: se puede cambiar el título (por defecto «Técnica»), se edita con «Editar» y se elimina con su ✕ (con «Deshacer»). Si la eliminas y quieres volver a tenerla, escribe una nueva en Editar ejercicio › Técnica. La nota de hoy también admite título opcional, que sale en el historial y en la exportación.
- Nuevo gesto: arrastrar hacia arriba con el dedo cuando la pantalla ya está al final lleva al ejercicio siguiente. Hace falta un arrastre largo (más de 200 px), casi vertical y terminado abajo del todo; mientras tanto sale un aviso amarillo «Suelta para ir a…».

### Versión 0.18 · 3 dic 2026

- Arreglado el deslizar de lado entre ejercicios (registro de gestos): el móvil cancelaba el gesto a los pocos milisegundos cuando el dedo se movía un poco en diagonal, porque la tarjeta también se desplaza en vertical. Ahora, si el primer movimiento es más horizontal que vertical, el navegador no desplaza y el gesto llega hasta el final.
- Nuevo: doble toque en el borde izquierdo o derecho de la pantalla para ir al ejercicio anterior o al siguiente. Solo funciona fuera de botones y campos, y no en el borde de la tarjeta que ocupan las series.
- Al completar todas las series de un ejercicio sale una animación (✓ verde con confeti y un pulso en la tarjeta) y suena un acorde corto. Se puede quitar el sonido en Ajustes › Sonido; con «reducir movimiento» activado en el móvil no hay animación.
- Arreglado el parpadeo de colores de la barra superior fija al marcar series o un ejercicio completo: la cabecera se volvía a dibujar sin el modo fijo y recuperaba el color después. Ahora conserva el estado.
- «+ Ejercicio» destaca en amarillo (en la barra del entreno y en la del editor). Para que no se confundan, «Guardar entrenamiento» y «Guardar ejercicio» pasan a verde.
- Esquinas con radio estándar de 8 px en todos los cuadrados, manteniendo el diseño (prueba; los anillos y puntos siguen redondos).
- Menos relleno en todos los botones de acción y letra algo más pequeña en la barra de acciones inferior.

### Versión 0.17 · 3 dic 2026

- El morado del modo oscuro es ahora casi negro: fondo, tarjetas, bordes y barras pasan a tonos morados muy oscuros. Los colores vibrantes y el texto no cambian.
- Nuevo «Aspecto» en Ajustes para cambiar entre modo claro, modo oscuro o automático (sigue el ajuste del móvil). Se guarda en cada dispositivo y se aplica al instante.
- Guía rápida actualizada con dónde cambiar el aspecto.

### Versión 0.16 · 3 dic 2026

- Nuevo estilo visual siguiendo la imagen de referencia: formas planas con esquinas rectas, bordes de 2 px, bloques de color y tipografía Space Grotesk para títulos y Inter para el texto. Ninguna función cambia: todo se maneja igual que antes.
- Modo claro: fondo azul muy claro, tarjetas blancas con borde azul, botones principales azules y cabecera del entreno en azul al quedarse fija. Modo oscuro: paleta de morados y azul marino (#5F3D94, #3B357D, #282366, #181D54, #0A1D49).
- Colores vibrantes en ambos modos: amarillo #FFD849, verde #3CD169, lila #9EA7FF, rojo #FF4C49 y azul #49B9FF. Los del modo claro se podrán cambiar más adelante.
- El nombre del ejercicio va sobre un bloque amarillo; el ejercicio actual de la barra superior lleva una sombra amarilla; los favoritos destacan con sombra amarilla; «Terminar» y las acciones de quitar usan el rojo vibrante.
- Barra superior fija en azul (morado en oscuro) y barra inferior clara con bordes y el botón principal en amarillo, como la navegación de la imagen.

### Versión 0.15 · 3 dic 2026

- Arreglado el fallo del deslizar entre ejercicios que mostró el registro de gestos: si el dedo empezaba sobre un recuadro de la tarjeta (nota fija, técnica, texto), el deslizar se cancelaba solo a los pocos milisegundos y a veces no cambiaba de ejercicio. Ahora funciona empieces donde empieces. El mismo arreglo vale para quitar ejercicios arrastrando en el editor y para la guía rápida.
- El modo desarrollador queda ligado a un tipo de usuario: Juanma lo tiene siempre; las demás personas lo piden en Ajustes («Pedir acceso») y lo aprueba él. Hasta entonces no ven el interruptor, ni el lápiz, ni las herramientas.
- En «Notas del equipo», Juanma ve una sección «Acceso de desarrollador» con quién lo ha pedido y puede aprobar, rechazar o quitar el acceso. Las solicitudes pendientes se cuentan en el aviso de Inicio, aunque tengas el modo desarrollador apagado.
- Nueva «Guía de desarrollador», dentro de Ajustes y del menú del lápiz, con los pasos de cada herramienta (modo desarrollador, notas y registrar gesto). Se amplía cada vez que se añade una herramienta nueva.

### Versión 0.14 · 3 dic 2026

- Nueva pantalla «Ajustes», abajo en Inicio, con el «Modo desarrollador». Sin él no salen el lápiz de notas, las herramientas ni «Notas del equipo»; la elección se guarda en cada dispositivo.
- El lápiz tiene ahora dos usos: un toque abre las notas y, si lo mantienes pulsado, se abre el menú de herramientas de desarrollo (por ahora, notas y registro de gestos).
- Nueva herramienta «Registrar gesto»: graba con su hora todo lo que haces con el dedo (toques, movimientos, scroll) y lo que decide la app (si empieza a deslizar, si lo cancela y por qué). Abajo tiene el botón «Guardar», y al guardar escribes una nota con lo que intentabas y lo que pasó. El registro queda enlazado a la nota.
- Cuando el nombre del ejercicio pasa a la barra superior al hacer scroll, va sobre un fondo amarillo para que resalte.
- La barra de ejercicios se desvanece por el lado izquierdo o derecho cuando hay nombres recortados.
- Barra inferior más fina: letra más pequeña y botones más bajos. «‹ Anterior» y «Siguiente ›» ya no se parten en dos líneas.
- El gesto de deslizar entre ejercicios deja constancia de sus decisiones internas en el registro de gestos, para poder pulirlo con datos reales.
- Guía rápida actualizada con Ajustes, el modo desarrollador y las herramientas del lápiz.

### Versión 0.13 · 3 dic 2026

- Al arrastrar un ejercicio en la barra superior, ya no se puede ir más allá del primero ni del último: el nombre se queda dentro de la barra y solo se mueve a sitios donde luego se ve bien.
- Deslizar entre ejercicios es más fiable: arranca antes, se recupera solo si un toque se queda a medias (por ejemplo con dos dedos) y se cancela si empieza un scroll vertical.
- Si «+ Ejercicio» no se ve en la barra superior, aparece un botón amarillo «+» fijo a la derecha para añadir un ejercicio sin tener que desplazar la barra.
- Al hacer scroll hacia abajo, si el nombre del ejercicio ya no se ve, pasa a la barra superior para que sepas dónde estás.
- El nombre del ejercicio, en la vista del ejercicio, está en amarillo.
- Al crear o editar un entrenamiento puedes elegir cualquier color: hay una paleta más amplia y un selector para el color que quieras.
- En la edición de entrenamiento, el botón ✕ para quitar un ejercicio es rojo.
- En la edición de entrenamiento, también puedes quitar un ejercicio arrastrándolo hacia un lado: aparece un fondo rojo con «Suelta para quitar» y, si no llegas al final, vuelve a su sitio.
- Guía rápida actualizada con el color libre, el botón «+» amarillo y la forma de quitar ejercicios arrastrando.

### Versión 0.12 · 3 dic 2026

- Animaciones en toda la app: las listas entran escalonadas al cambiar de pantalla, pestaña o filtro; las hojas (notas, guía, nombre) suben y bajan al abrir y cerrar; las barras superior e inferior entran deslizando; los avisos aparecen y se van con suavidad.
- Descanso más claro: barra de progreso bajo el contador y aviso en amarillo durante los últimos 10 segundos; «Descanso terminado» entra con un pequeño salto.
- Las series hechas se tiñen de verde suave, el anillo de un ejercicio da un salto al completarlo y lo que reordenas (ejercicios, entrenamientos) se resalta un momento.
- Pantalla de terminar: duración, series y kg cuentan hasta su valor.
- El lápiz flotante se aparta al bajar por la pantalla y vuelve al subir o al parar, así no tapa botones; su contador salta cuando hay una nota nueva.
- Los avisos se colocan siempre por encima de la barra inferior, y en las páginas queda espacio al final para que el lápiz no tape el último botón.
- Pulido general: sin destello gris al tocar en el móvil, sin zoom por doble toque en los botones, foco visible en los campos de texto, la franja de la zona superior del móvil toma el color de la cabecera fija y el texto de ayuda del editor nombra bien «+ Ejercicio».
- Código: el historial se calcula una sola vez por cambio en lugar de en cada toque, y el gesto de deslizar ya no acumula escuchas al cambiar de ejercicio.
- Guía rápida actualizada con la barra de descanso y el lápiz que se aparta.

### Versión 0.11 · 3 dic 2026

- Varios usuarios: cada persona tiene sus propios entrenos, biblioteca, favoritos y técnicas, que nadie más puede ver. Al entrar por primera vez se pide el nombre. Los datos de Juanma se han copiado a su cuenta.
- Las notas guardan quién las escribió. Nadie puede borrar las notas de otra persona.
- Las notas de otras personas esperan a que Juanma las apruebe o descarte, una a una, antes de aplicarlas.
- Nueva pantalla «Notas del equipo», solo para Juanma: historial de todas las notas con quién las añadió, filtros por persona y estado, y botones Aprobar, Descartar y Marcar hecha.
- Los usuarios nuevos empiezan con la biblioteca vacía y los Sugeridos, sin los entrenamientos de Juanma.
- Guía rápida al día: nuevos pasos sobre tu cuenta y exportar, y los cambios de las últimas versiones. Todos los pasos miden lo mismo (el del paso más largo) y se pasa de uno a otro deslizando con el dedo, con el mismo aviso en el borde que en los ejercicios.
- Deslizar entre ejercicios es más fiable: el gesto ya no se queda enganchado si el dedo sale de la tarjeta, ignora los movimientos de scroll y el aviso desaparece siempre al soltar.

### Versión 0.10 · 3 dic 2026

- La cabecera del entreno, al quedarse fija al hacer scroll, invierte los colores con una transición suave.
- Los ejercicios de la barra se numeran con guion («1 – Dominadas») para que el número no se pegue al nombre.
- Al volver arriba, el progreso aparece con una animación de opacidad y la barra se rellena con lo hecho.
- Nuevo botón «Marcar todas las series hechas» en cada ejercicio, con el que se rellenan con lo de la última vez o con el objetivo. Si ya están todas, pasa a «Desmarcar todas».
- El indicador de cada ejercicio es ahora un anillo con un segmento por serie: amarillo las hechas y todo en verde al completar el ejercicio.

### Versión 0.9 · 3 dic 2026

- Quitar un ejercicio del entreno: mantén pulsado su nombre en la barra superior y arrástralo hasta abajo del todo; aparece una ✕ roja y, al soltar, se quita.
- Las barras fijas invierten los colores del tema: oscuras con el tema claro y claras con el tema oscuro.
- El botón «Terminar» ahora es rojo.
- Hay que deslizar bastante más la tarjeta para pasar al siguiente ejercicio, así no cambia sin querer.

### Versión 0.8 · 2 dic 2026

- En Sugeridos, lo que ya está en tu biblioteca muestra el botón «Ir ›»: te lleva a la Biblioteca, a ese entrenamiento o ejercicio, y lo resalta.
- Las barras superior e inferior ahora son oscuras y elevadas, con sombra, para que destaquen sobre el color de la app.
- Reordena los ejercicios desde la barra superior: mantén pulsado un nombre y arrástralo a izquierda o derecha.
- Pequeñas animaciones: cambio de pantalla, ✓ de serie, estrella de favorito y resaltado al ir a la Biblioteca (se desactivan si tu móvil pide menos movimiento).
- Todos los números se ajustan arrastrando arriba o abajo tras mantener pulsado: kg, repeticiones, series, descanso y contadores. Las futuras funciones con números usarán el mismo gesto.

### Versión 0.7 · 2 dic 2026

- Exportar con el formato de tus notas: día y fecha, objetivo, cada ejercicio con su objetivo y técnica, series como 80x8 y fallo como 59xf(10).
- Se puede exportar hoy, los últimos 7 días o todo el historial, incluido el entreno en curso, y copiar el texto o guardarlo como .txt.
- La fecha sale sola: cada entreno lleva el día en que lo hiciste y la exportación de hoy usa el día actual.
- En el historial, cada entreno se puede copiar como notas.

### Versión 0.6 · 2 dic 2026

- Barra superior fija con el botón de volver en Historial, Biblioteca y editores, preparada para más acciones rápidas.
- Barra inferior fija en el editor de entrenamientos con «+ Ejercicio» y «Guardar entrenamiento», y en el de ejercicios con «Guardar ejercicio».
- Durante el entreno, la tira de ejercicios queda fija arriba y ocupa menos. Al hacer scroll se compacta aún más.
- Al deslizar para cambiar de ejercicio, la tarjeta sigue el dedo y un aviso en el borde indica a cuál vas y cuándo se confirma el cambio.
- Si hay un entreno en curso y estás en otra pantalla, una barra fija arriba permite volver y controlar el descanso.
- Transiciones de opacidad al aparecer y desaparecer series, ejercicios, entrenamientos y notas.
- Guía rápida de 7 pasos (botón «Guía rápida» en Inicio), con una zona para practicar mantener y arrastrar los números.

### Versión 0.5 · 2 dic 2026

- Favoritos (★) en ejercicios y entrenamientos. Salen los primeros y destacados en Inicio, Biblioteca y al añadir ejercicios.
- Catálogo sugerido en la Biblioteca: 36 ejercicios y 11 entrenamientos tipo (cuerpo completo, torso y pierna, empuje, tirón, pierna, fuerza, core, cardio), basados en guías de entrenamiento de fuerza.
- Un entrenamiento sugerido se añade con un toque, incluidos los ejercicios que le falten, y después se edita como cualquier otro.

### Versión 0.4 · 2 dic 2026

- Biblioteca para crear, editar, duplicar, ordenar y eliminar entrenamientos y ejercicios, sin tocar el código.
- Tres tipos de ejercicio: peso y repeticiones, solo repeticiones (peso corporal) y tiempo, con opción de contar cada lado.
- Cada entrenamiento define las series y el objetivo de cada ejercicio, y un mismo ejercicio se reutiliza en varios entrenamientos.
- Se pueden añadir ejercicios durante un entrenamiento en curso.
- Lo eliminado va a una papelera y se puede restaurar. El historial conserva los nombres de lo que ya hiciste.
- Editar el catálogo no cambia los entrenamientos ya guardados ni el que tienes en curso.

### Versión 0.3 · 2 dic 2026

- Los kg y las repeticiones se ajustan manteniendo pulsado y arrastrando arriba o abajo. Tocar sigue permitiendo escribir.
- Una serie marcada como hecha queda bloqueada hasta que se desmarca.
- Se cambia de ejercicio deslizando la tarjeta a izquierda o derecha.
- La técnica de cada ejercicio se puede añadir, editar y restaurar.

### Versión 0.2 · 2 dic 2026

- Botón flotante para anotar cambios de la app, con tipo, contexto y versión.

### Versión 0.1 · 2 dic 2026

- Primera versión: rutinas desde tus notas, series con la marca anterior, descanso, recuperación de sesión e historial.

---

Hecho con Claude a partir de notas tomadas en el gimnasio.
