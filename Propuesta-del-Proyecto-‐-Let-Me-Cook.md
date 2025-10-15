# Propuesta del Juego - Let Me Cook
# **1. Introducción**

## _**1.1 Objetivo**_
El objetivo del trabajo es diseñar y desarrollar un videojuego en red de cocina cooperativa en 2D, inspirado en las mecánicas del juego Overcooked, el cual es un juego casual de cocina cooperativo en el que los jugadores deben preparar, cocinar y servir platos en un restaurante antes que los clientes se vayan del local. Nuestro juego será programado en Java con la integración y uso del software Intellij IDEA con la inclusión de la biblioteca libGDX.

El propósito del proyecto es lograr poner en práctica los conocimientos adquiridos en la materia, expresado en el diseño y desarrollo de un videojuego completo funcional en red, además de mejorar y perfeccionar los dichos conocimientos por medio del trabajo en el juego.

## _**1.2. Alcance**_

El alcance involucra la creación del juego con las tecnologías mencionadas anteriormente, la versión de multijugador local y la versión en red. Con respecto al contenido del juego, se puede definir en:

### _**1.2.1 Alcance deseable**_

La creación de 7 escenarios distintos, el desarrollo de todas las mecánicas del juego, el desarrollo de todos los elementos y todos los diseños del juego en buena calidad.

### _**1.2.2 Alcance mínimo**_

La creación de 4 escenarios distintos, el desarrollo de, al menos: las mecánicas de movimiento; turnos de trabajo; funcionamiento de máquinas; tiempo límite por nivel; tiempo límite de cocción de los productos; modo de multijugador en LAN; desarrollo de todos los elementos; interacción con los clientes; desarrollo de las reglas y objetivos; diseño del apartado visual correspondiente a cada característica que entra en el alcance mínimo.

# **2. Temas a investigar**

**Implementación de sonidos:** Buscar cómo implementar sonidos de manera correcta en java.

**Gráficos y sprites:** Buscar un estilo adecuado para la temática y el diseño de los sprites.

**Indicadores:** Investigar cómo hacer los iconos que indican cuando, por ejemplo, un ingrediente se está quemando en el horno y la máquina no esté en la cámara de ese jugador.

**Multijugador:** Investigar cómo realizar una conexión entre 2 copias del juego para el modo multijugador.

# **3. Descripción de la propuesta**

## _**3.1. Interfaz del juego**_

Un ejemplo a modo de boceto de cómo se vería una partida de Let Me Cook es de la siguiente manera:
_Las imágenes están a modo de ejemplo, no son indicadores del producto final._
![Boceto de la distribución del mapa del juego](https://github.com/user-attachments/assets/5d5c13c7-a757-433d-a132-44eae0ad5d01)
![Boceto de la cocina en el mapa del juego](https://github.com/user-attachments/assets/5bb2c8d5-a80b-49ba-b754-ba104e7fcc64)
![Boceto del calendario de actividades en la interfaz del juego](https://github.com/user-attachments/assets/ac6c76ce-b639-4b1c-8d44-d6e965fe6dbb)

**Pedidos activos:** Se podrán ver durante toda la partida en la interfaz gráfica todos los pedidos activos de los clientes. Cada vez que se complete un pedido, éste desaparecerá de la lista emitiendo un sonido de aviso de recompensa y se sumarán los puntos correspondientes al tipo de comida y el tiempo que haya tardado (especificado más adelante en el documento).

**Temporizadores de cocción:** Los temporizadores de cocción estarán por encima de las máquinas indicando si el producto está listo o no. Cuando el jugador no está cerca de las máquinas, podrá saber si el producto se está quemando y se emitirá un sonido y símbolo de alerta en la interfaz gráfica, indicando dónde está.

**Tolerancia de clientes:** Aparecerá un símbolo a modo de cara feliz, neutral y enojado según el tiempo transcurrido desde haber solicitado el pedido (Cara feliz: Hasta 30s; Cara neutral: Hasta 45s; Cara enojada: Desde 45s hasta que el cliente se retire). Cuando el cliente se retira, se emite un sonido de queja y se descarta el pedido del mismo. El cliente virtual funciona exactamente igual que el cliente que va a la sucursal, pero el pedido se debe entregar por una parte específica (retiro de delivery) y se debe atender a ese cliente por otra pantalla distinta. El indicador de tolerancia aparecerá en la misma pantalla.

**Indicadores de carrera:** En la interfaz aparecerá siempre tanto el tiempo restante para completar el nivel en minutos y segundos, como el puntaje en Pts. que se lleva hasta el momento en la partida.

## _**3.2. Concepto y trama del juego**_

El jugador es empleado pasante de una cadena de comida rápida, la cual cuenta con múltiples sucursales y distintos turnos de trabajo. Está en la etapa de prueba, la cual será de 7 días y según su desempeño entrará o no al trabajo. Le asignan una carga de trabajo muy pesada, ya que tiene que atender a los clientes y, por falta de personal, también debe preparar, cocinar y entregar los pedidos (En el caso del modo multijugador, ambos jugadores son los contratados con el mismo fin).
![Referencia de elaboración de una hamburguesa](https://github.com/user-attachments/assets/607f10be-1fff-475c-92a4-b7fd7632c937)
![Referencia de area de atención al cliente](https://github.com/user-attachments/assets/ce5d95b0-730e-4109-b701-210caeeea687)

_Referencias: Papa's Burgueria_

## _**3.3. Vista y Aspecto gráfico**_

“Let Me Cook” se presentará con una vista desde arriba (top view) similar a la del juego “Hotline Miami”. El jugador podrá ver tanto los ingredientes a utilizar, los pedidos de los clientes, el nivel de tolerancia de los mismos, y el progreso de cocina de cada plato que se esté elaborando en ese momento.
![Referencia 1 de la vista y aspecto gráfico del juego](https://github.com/user-attachments/assets/4be99a63-b7a8-4287-b094-292da1467b3b)
_Referencia: Hotline Miami_
![Referencia 2 de vista y aspecto grafico del juego](https://github.com/user-attachments/assets/3d7e890a-5fe0-41e9-97b4-ee59df9aa0f1)
_Referencia: Overcooked_
## _**3.4. Controles del Juego**_

**Movimiento:** Las teclas de flechas (↑, ↓, ←, →) o las teclas W, A, S, D para mover al personaje en las cuatro direcciones. El mismo cuenta con una velocidad de una tile por segundo (cada tile mide 128x128 píxeles en una resolución de 1920x1080). En caso de que el piso esté mojado la velocidad del jugador será de 2 tiles por segundo y el mismo no frenara instantáneamente al dejar de pulsar la tecla. 

**Correr:** La tecla Left shift permite al jugador correr a una velocidad de una tile y media por segundo. En caso de que el piso esté mojado la velocidad será de 2,5 tiles por segundo.

**Interacción:** Se utiliza el teclado para interactuar con las diversas estaciones de trabajo y clientes en el juego. Con esta interacción se puede comenzar a utilizar las diversas estaciones de trabajo para realizar las tareas establecidas. La interacción con los PNJs se hace desde las máquinas correspondientes a la acción (Ej. Máquina registradora: Registra el pedido del cliente).

**Menú de pausa:** Con la tecla Esc se abre el menú de pausa, el cual, permite acceder a diversas configuraciones de controles y sonido, además del botón de abandonar partida.

## _**3.5. Mecánicas del Juego**_

**Multijugador:** Los jugadores deben de organizarse con el fin de cumplir con los pedidos, ambos pueden colisionar entre sí, lo que genera una mayor necesidad de organización. Cuando colisionan se emitirá un sonido de golpe/colisión.

**Atención al cliente:** El jugador deberá de atender a los clientes para obtener sus pedidos, ya sean clientes presenciales o clientes virtuales por medio de la pantalla (solo puede haber un cliente virtual a la vez por pantalla).

**Preparación de pedidos:** El jugador deberá de ir a las diversas estaciones de trabajo para cumplir con las peticiones del cliente, con el fin de entregarle el pedido que solicitó. A medida que avanza el tiempo la puntuación que obtendrá al entregar un pedido será menor, teniendo un máximo de 150 puntos obtenibles (si lo entrega en un lapso menor o igual a 30 segundos) y un mínimo de -200 puntos aproximadamente, esto último en caso de no entregar a tiempo o entregar mal el pedido u ambas. Por cada 5 segundos que pasen luego de los 30 segundos iniciales la puntuación obtenible disminuirá en 50 puntos hasta llegar a -200, momento en el cual el cliente se retira restando 200 puntos a la puntuación del jugador.

**Sucursales y horarios:** Cada vez que el jugador inicia o finaliza una ronda verá un calendario que le indicará los horarios y sucursales en las que trabaja cada día de la semana. En base a las sucursales y horarios, la cantidad de gente y los pedidos serán distintos. Por ejemplo si viene a la mañana los pedidos serán mayoritariamente de desayuno. 

Cada turno durará 10 minutos y el mismo sólo será interrumpido en caso de que el jugador no atienda a ningún cliente en un lapso de 2 minutos.

![Boceto de calendario de Actividades](https://github.com/user-attachments/assets/c956f3b1-2c18-4b0c-8244-4dcc4e691b87)

**Tiempos de cocción:** Cada comida tiene un tiempo de cocción distinto, si el tiempo de cocción máximo es superado, la misma deberá de ser desechada. El tiempo de cocción mínimo es de 5 segundos y el máximo es de 15. Mientras se cocina la comida, se emitirá un sonido de temporizador (tic tac).

![Boceto de tiempo de cocción](https://github.com/user-attachments/assets/f83985e7-cfef-4ca6-b3e4-1c53f68ab899)

**Cambios en la sucursal:** En ocasiones una máquina estará fuera de servicio y/o el piso se encontrará mojado lo que ocasionará que el jugador se resbale. Si la máquina está fuera de servicio, cuando el jugador quiera interactuar con la máquina se emitirá un sonido de error.

![Boceto de maquina fuera de servicio](https://github.com/user-attachments/assets/7707e195-f3bb-4280-81f7-fb275e525962)

## _**3.6. Reglas y Objetivos**_
 
**Atender a los clientes:** El jugador se verá obligado a atender a los clientes con el fin de obtener sus pedidos. La cantidad mínima de clientes que debe atender será determinada en base al tamaño de la sucursal en la que se encuentre, siendo el mínimo 10 para la sucursal más pequeña y 20 para la sucursal más grande.

**Cumplimiento de Pedidos:** El jugador deberá de cumplir con lo solicitado por los clientes, en caso contrario el mismo será penalizado resultando en una disminución máxima de 200 puntos aproximadamente.

**Despido:** En caso de no atender a la suficiente gente de manera correcta o directamente no atender a nadie, el jugador será despedido lo que resultará en la pérdida de la partida. También si su puntuación al finalizar un nivel es inferior a 600 puntos el mismo será despedido.

## _**3.7. Diseño de Niveles y Mapas**_

El jugador tendrá durante la semana que concurrir a distintas sucursales en distintos horarios, en los cuales la posición de las máquinas irá cambiando según la sucursal y el horario también.

## _**3.8. Personajes**_

**Personajes Jugables:** Jugador 1 y Jugador 2.

**Personajes No Jugables (PNJs):** Los PNJs son los clientes, con los cuales se interactúa a través de la caja registradora para obtener sus pedidos.

![Referencia de interacción con cliente](https://github.com/user-attachments/assets/b55f9ba2-fece-434f-a6ef-e1c40c61cb52)

## _**3.9. Elementos**_

**Estaciones de Trabajo:**

Los jugadores pueden acceder a las estaciones de trabajo para realizar diversas tareas con el fin de cumplir con el pedido del cliente.

**Freidora:** En la freidora el jugador podrá introducir papas fritas, nuggets de pollo, rabas y anillos de cebolla con el fin de freírlos.

**Horno:** En el horno el jugador debe de colocar las diversas carnes, como por ejemplo hamburguesas, milanesas, pollo, entre otros.

**Heladera:** En la heladera el jugador deberá de seleccionar el objeto que desea llevar.

**Máquina de Bebidas:** En la máquina de bebidas el jugador seleccionará un vaso de 3 tamaños posibles y luego lo llenará con la bebida que desee.

**Tostadora:** En esta máquina el usuario introducirá el pan y una vez pasado el tiempo se puede retirar la tostada, en caso de pasarse el tiempo de tostado se quemara el pan.

**Máquina de café:** En la máquina de Café el jugador seleccionará un vaso de 3 tamaños posibles y luego lo llenará con el tipo de café que desee.

**Mesa de ensamblaje:** El jugador brindará todos los elementos a la mesa de ensamblaje para el armado final del pedido y la posterior entrega al cliente.

![Referencia de mesas de ensamblaje](https://github.com/user-attachments/assets/bfad9523-a724-47cf-b87c-e7e2f49bb81c)

**Recetas y comidas:**

**Carnes:** Hamburguesa de carne, Hamburguesa de pollo, Milanesa de carne, Pollo.

**Frituras:** Papas fritas, Nuggets de pollo, Aros de cebolla y Rabas.

**Bebidas:** Tanto las gaseosas como los diversos tipos de café cuentan con 3 tamaños de vasos, Chico, Mediano y Grande. La máquina de gaseosas cuenta con 4 tipos de gaseosa, mientras que la máquina de café cuenta con 5.

# _**4. Aportes**_

El juego “Let Me Cook” aportará distintas características y mejoras con respecto al “Overcooked”. Las principales son:

**Mecánicas del juego:** Las mecánicas presentadas en nuestro juego se diferencian con las del Overcooked y mejoran algunos aspectos del juego, como lo puede ser la interacción con los clientes. 

**Interacción con PNJ’s:** En Overcooked el jugador no tiene interacción directa con los clientes, en cambio en Let Me Cook, si bien es a través de la máquina registradora, el jugador tiene que atender a los clientes que se presentan en la sucursal como también debe atender los pedidos que se presentan de forma virtual. 

**Interacción con los escenarios:** En Overcooked los jugadores están separados en la mayoría de los niveles, mientras que en Let Me Cook los jugadores siempre pueden interactuar con las mismas máquinas y clientes, lo que puede generar una ventaja por el buen trabajo en equipo, o una dificultad extra.

**Estilo visual:** Let Me Cook tiene un estilo retro, a diferencia de Overcooked que tiene un estilo 3D más similar a una caricatura.

**Reglas y Objetivos:** El Overcooked tiene distintas reglas relacionadas a las mecánicas del juego en cuestión, se basa principalmente en avanzar en la trama del juego como objetivo principal. En Let Me Cook el enfoque es diferente, ya que cuenta con una historia sencilla para que cualquier persona pueda seguirla, pero que su avance en los objetivos del juego sea completar cada escenario sin enfocarse en la historia del juego en general.

**Personajes:** Ambos juegos tienen la característica de ser cooperativos, pero se diferencian en el aspecto ya mencionado de la atención al cliente y la posibilidad de trabajar en un mismo espacio. Con respecto a la atención al cliente, los mismos clientes van a tener un diseño único, lo que es innovador con respecto al Overcooked.

**Elementos:** En Let Me Cook se cuenta con gran variedad de elementos y de características relacionados a estos, lo que ofrece una mayor calidad en la experiencia de juego, llevando al jugador a enfrentarse a cada una de estas distintas dificultades que se generan con las estaciones de trabajo, recetas y las mecánicas asociadas a estos elementos.

# _**5. Evolución del juego**_

## Decisiones de Diseño

- **Descripción general:**  

Con respecto a la propuesta inicial, actualmente no enfrentamos decisiones de diseño muy diversas a las ya planteadas.
  
## Mecánicas Implementadas

- **Mecánica de movimiento del jugador:**  El jugador actualmente, una vez iniciado el juego, puede moverse utilizando las teclas W (Subir), A (Ir a la izquierda), S (Bajar), D (Ir a la derecha) para desplazarse por el mapa.

- **Mecánica de Sistema de recetas:**  El jugador puede elegir entre diversos ingredientes accediendo a la Heladera. Los ingredientes (solo puede llevar uno a la vez) los puede llevar hacia el Horno, en donde cambiará su estado de cocción en caso de ser posible cocinarlos. El ingrediente cocinado o bien los ingredientes necesarios para llevar a cabo una receta el jugador los debe llevar hacia la Mesa, en la cual podrá juntarlos y, si los ingredientes forman parte de una receta, conseguirá un producto y podrá llevárselo.

## Informe de Desafíos
- **Desafío Implementación de Tiled:**  

  **Descripción:** No conocíamos Tiled, lo que supuso un problema en la implementación del mismo para la creación de mapas.

  **Impacto:** frenó un avance importante en el proyecto durante un tiempo hasta que pudimos solucionarlo.

  **Solución aplicada:** Luego de investigar la herramienta en profundidad y entender su funcionamiento pudimos implementarlo al proyecto.

- **Desafío Controles del Modo Multijugador (Local):**

  **Descripción:** Los controles que habíamos establecido para los jugadores tenían conflictos para el disfrute del juego.

  **Impacto:** Al utilizar el mouse el Jugador 1, el Jugador 2, jugando desde la misma PC, no podría utilizar el mouse para su partida.

  **Solución aplicada:** Cambiamos los controles para que los del Jugador 1 se encuentren en la parte izquierda del teclado y los del Jugador 2 se encuentren en la parte derecha, evitando el uso del mouse y que la disposición de los controles sea cómoda al jugar de a 2 personas en una misma PC.

