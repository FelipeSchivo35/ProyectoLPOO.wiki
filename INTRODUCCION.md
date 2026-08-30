# Índice

[1.2 Integración de materias](#12-integración-de-materias) ................................ 3

[1.2.1 Programación Orientada a Objetos](#121-programación-orientada-a-objetos) .......... 3

[Bases de datos (SQL)](#bases-de-datos-sql) ............................................... 4

[Modelo Relacional y Cardinalidad](#modelo-relacional-y-cardinalidad) ..................... 4

[Operaciones sobre la base de datos](#operaciones-sobre-la-base-de-datos) ................. 6

[Proyecto Informático](#proyecto-informático) ............................................. 7

[Análisis de Sistemas](#análisis-de-sistemas) .............................................. 8

[Alcance](#alcance) ................................................................... 9

[2.1 Alcance mínimo](#21-alcance-mínimo) .................................................. 9

[Alcance deseable](#alcance-deseable) .................................................... 10

[Descripción de la propuesta](#descripción-de-la-propuesta) .............................. 11

[3.1 Mecánicas](#31-mecánicas) ........................................................... 12

[3.1.1 Funcionamiento de Victoria y Derrota](#311-funcionamiento-de-victoria-y-derrota) .. 14

[Controles](#controles) ................................................................ 15

[Gráficos o bocetos](#gráficos-o-bocetos) ................................................ 15

[Portada](#portada) .................................................................... 15

[Menú principal](#menú-principal) ........................................................ 16

[HUD](#hud) ............................................................................. 16

[Tácticas de trabajo](#tácticas-de-trabajo) .............................................. 17

[Aportes](#aportes) ..................................................................... 18

[Inspiración](#inspiración) ............................................................... 19

[5.1 Cuadro comparativo](#51-cuadro-comparativo) .......................................... 19

[Videos de referencia](#videos-de-referencia) ............................................ 20
> INTRODUCCIÓN

* El juego es un plataformas 2D ambientado en una fábrica automatizada abandonada. El jugador controla a EY-K, un pequeño robot de mantenimiento que debe atravesar distintos sectores de la instalación para llegar al núcleo central y restaurar el sistema principal. Durante el recorrido deberá superar obstáculos, evitar robots defectuosos y completar diversos desafíos. La experiencia está inspirada en juegos de plataformas clásicos como Super Mario Bros. y Mega Man con la adición de una mecánica de batería, a medida que avanzas, se va drenando, lo que te afecta tu velocidad gradualmente hasta que finalmente te quedas sin carga, causando la derrota.

> 1.1 Objetivo

* El objetivo del trabajo final es desarrollar un videojuego de plataformas 2D utilizando el framework LibGDX y el lenguaje de programación Java.

* El programa consistirá en un juego donde el jugador controlará un pequeño robot que deberá escapar de una fábrica abandonada superando diferentes niveles, evitando máquinas defectuosas y obstáculos,llegando al final de cada zona antes de que se acabe su batería.

* Además, el sistema incorporará una base de datos MariaDB para almacenar información de los jugadores, puntajes, progreso y estadísticas de las partidas, permitiendo la persistencia de datos entre distintas ejecuciones del juego.

* El desarrollo permitirá aplicar conceptos de programación orientada a objetos, manejo de gráficos, colisiones, eventos, persistencia de datos y estructuras necesarias para la creación de videojuegos.

* Lenguaje utilizado: Java

* Versión del lenguaje: Java 21.0.6

* Framework utilizado: LibGDX 1.13.5

* Base de datos: MariaDB

* Conector de base de datos: MariaDB Connector/J

> 1.2 Alcance

> 1.2.1 Alcance mínimo

* Menú principal.

* Un nivel funcional dentro de la fábrica.

* Movimiento del robot.

* Sistema de salto.

* Colisiones con plataformas y obstáculos.

* Enemigos con movimiento básico (robots defectuosos).

* Sistema de derrota y reinicio.

* Pantalla de finalización del nivel.

* Integración con una base de datos MariaDB para almacenar la información de los jugadores.

* Registro del nombre del jugador, puntaje obtenido y fecha de cada partida.

* Condición de victoria: Escapar del nivel antes de que se acabe la batería.

* Condición de derrota: Drenaje total de la batería antes de llegar a escapar, o bien si entra en contacto con un robot defectuoso.

* La bateria funciona como limitante de tiempo y velocidad, y como condición de derrota si se agota.

* Posibilidad de acceder a el puntaje mas alto (High Score).

* Tecnologías utilizadas: Java 21.0.6, LibGDX 1.13.5, MariaDB y MariaDB Connector/J.

> 1.2.2 Alcance deseable

* Tres niveles con dificultad progresiva.

* Diferentes tipos de enemigos mecánicos.

* Recolección de baterías como sistema de puntuación.

* Plataformas móviles.

* Animaciones del robot.

* Música y efectos de sonido.

* Pantalla de pausa.

* Jefe final (máquina de seguridad de la fábrica).

* Sistema de perfiles de jugador almacenados en MariaDB.

* Guardado de progreso y nivel alcanzado.

* Registro de estadísticas como baterías recolectadas, partidas jugadas, partidas completadas y tiempo total de juego.

* Ranking global de jugadores obtenido mediante consultas a la base de datos.

* Pantalla de estadísticas con información recuperada desde MariaDB.

* Posibilidad de continuar una partida previamente guardada.

* Gestión de múltiples partidas asociadas a un mismo jugador.

* Super salto al apretar el espacio, a costo de batería.

> Tecnologías utilizadas: Java 21.0.6, LibGDX 1.13.5, MariaDB y MariaDB Connector/J.

> 1.3 Temas a investigar

* Núcleo del Motor y Lenguaje

* Java 21: Lenguaje en el cual va a estar basado el juego.

* LibGDX y su ciclo de vida: Es fundamental comprender los métodos create() (donde se inicializan los recursos), render() (el bucle principal que se ejecuta 60 veces por segundo) y dispose() (para liberar memoria y evitar fugas).

* Manejo de pantallas: Investiga las clases Game y Screen. Esto me permitirá estructurar el juego en diferentes partes, como el Menú Principal, la Pantalla de Juego de la fábrica y la Pantalla de Game Over o Batería Agotada.

* Gráficos y Diseño de Niveles

* SpriteSheets: Aprender a manejar grillas de imágenes que contienen todos los cuadros de animación de EY-K (correr, saltar, estar inactivo) y cómo cortarlas dinámicamente en el código.

* Tilesets y Tiled: Investiga cómo usar el software Tiled para crear mapas usando baldosas estáticas de entorno industrial. Debes diferenciar entre las capas decorativas y las capas de colisión.

* Importación de mapas: Estudia la clase TmxMapLoader de LibGDX para cargar tus archivos de Tiled en el juego y renderizarlos correctamente.

* Físicas y Jugabilidad

* Colisiones con plataformas: Investigar cómo leer los objetos o celdas del mapa de Tiled para detectar cuándo EY-K toca el suelo o las paredes, evitando que atraviese las plataformas.

* Movimiento lateral y salto (Doble salto): investigar la aplicación de vectores de velocidad y gravedad. Para el doble salto, necesito una variable que cuente cuántas veces el jugador ha saltado antes de tocar tierra nuevamente.

* Sistema de batería/tiempo: Esta es la mecánica central de tu juego. Debo investigar cómo implementar un temporizador en el método render que reste valor a una variable de energía y cómo usar ese valor para modificar la velocidad de movimiento de EY-K hasta detenerlo por completo (apagado).

* Movimiento básico de enemigos: Investiga patrones de patrulla simple (moverse de un punto A a un punto B) para los robots defectuosos indestructibles.

* Interfaz y Sonido

* HUD de batería y puntaje: Investigar el uso de Stage y Table (Scene2D) para crear una interfaz que permanezca fija en la pantalla mientras el personaje se mueve, mostrando la carga restante y los puntos.

* Audio en LibGDX: aprender a diferenciar entre Music (archivos largos para ambiente industrial) y Sound (archivos cortos para saltos o recolección de energía).

* Base de Datos y Persistencia

* MariaDB y Connector/J: Investiga cómo configurar el driver JAR en tu proyecto para conectar Java con el servidor de base de datos.

* Consultas SQL (INSERT, SELECT, UPDATE): investigar cómo ejecutar estas sentencias desde Java para registrar nuevas partidas, consultar el ranking de puntajes y actualizar el perfil del jugador con sus estadísticas acumuladas.

* Gestión y Colaboración

* Git/GitHub: los comandos básicos (commit, push, pull) para mantener un respaldo de tu código en la nube y un historial de versiones claro.

* Herramientas de organización (GitHub Projects): Investigar cómo crear tableros de tareas para dividir el desarrollo en etapas y realizar un seguimiento diario del progreso.

> 2 DESCRIPCIÓN DE LA PROPUESTA

> 2.1 Tácticas de trabajo

Para el desarrollo de EY-K, se aplicará una metodología de trabajo modular e iterativa. Esto permite asegurar que las mecánicas fundamentales sean estables antes de avanzar hacia la creación de contenido estético o niveles complejos. El progreso del código se gestionará mediante GitHub, permitiendo mantener un control de versiones constante y un respaldo en la nube de cada avance. Además, se utilizará GitHub Projects para el seguimiento de las siguientes etapas de desarrollo:

* Etapa 1: Configuración inicial: Preparación del entorno de desarrollo utilizando Java 21 y el framework libGDX 1.13.5, estableciendo la arquitectura base del proyecto.

* Etapa 2: Mecánica de movimiento: Implementación del movimiento lateral básico del robot EY-K en un entorno de pruebas.

* Etapa 3: Físicas avanzadas: Desarrollo del sistema de salto y detección de colisiones con el entorno para garantizar un control fluido del personaje.

* Etapa 4: Diseño de niveles: Creación del primer sector de la fábrica utilizando el software Tiled e integración del mapa (.tmx) dentro del motor del juego.

* Etapa 5: Inteligencia artificial básica: Programación de las rutinas de patrulla de los robots enemigos, asegurando su comportamiento como obstáculos indestructibles.

* Etapa 6: Mecánica central de energía: Implementación del sistema de batería y la lógica de degradación, donde la falta de carga ralentiza el movimiento de EY-K.

* Etapa 7: Ciclo de juego: Definición de las condiciones de victoria (llegar al núcleo) y derrota (apagado por falta de batería o colisión crítica).

* Etapa 8: Persistencia de datos: Integración de MariaDB en el proyecto mediante el conector MariaDB Connector/J.

* Etapa 9: Gestión de registros: Programación de las consultas SQL para el guardado de nombre, puntaje y fecha de cada partida.

* Etapa 10: Control de calidad: Fase de pruebas intensivas, corrección de errores de código y balance de la dificultad del nivel.

* Etapa 11: Finalización y extras: Implementación del alcance deseado, incluyendo animaciones de Pixel Art, efectos de sonido, niveles adicionales, mecánicas adicionales y el sistema de ranking global.

> 2.2 Game Design (Diseño del juego)

* Concepto: El juego es un side-scroller inspirado en clásicos como Super Mario Bros. y Mega Man. La trama gira en torno a EY-K, un robot que debe restaurar el sistema de una fábrica abandonada.

* Vista y aspecto gráfico: Se utiliza una perspectiva lateral 2D con una estética de Pixel Art detallada para representar la atmósfera de la fábrica.

> Controles:

* A / Tecla a la izq.: movimiento a la izquierda.

* D / Tecla a la der.: movimiento a la derecha.

* W / Tecla hacia arriba: salto.

* También en el alcance esperado, habra un super salto con el espacio a costo de mas bateria.

> La jugabilidad se basa en la evasión de robots defectuosos y peligrosos del terreno.

* El jugador debe explorar las entrañas de la fábrica abandonada, coordinando el plataformeo y la evasión del peligro.

* Por último, el robot no puede derrotar a los enemigos, y posee tiempo limitado para llegar al final, ya que la batería se va acabando gradualmente, ralentizando y finalmente apagándolo.

> Diseño de niveles y mapas

* Los niveles se estructuran en sectores industriales que presentan una dificultad creciente en la disposición de plataformas y obstáculos, utilizando mapas creados en Tiled que se importan al motor de juego.

> Personajes

* Personajes: EY-K (protagonista) y robots enemigos (NPC) con rutinas automáticas de patrulla.

> 2.3 Gráficos o bocetos ilustrativos

> Se realizarán bocetos previos de:

* Diseño del robot protagonista.

* Diseño de robots enemigos.

* Diseño de la fábrica abandonada.

* Interfaz del menú principal y pantalla de juego.

> A continuación, se presentan bocetos iniciales del protagonista, los enemigos y la ambientación. Los tres diseños están sujetos a cambios Cabe aclarar que estos bocetos son temporales (placeholders) hechos en su totalidad con IA, aptos (con algunos retoques) para el alcance mínimo, pero para el alcance deseado se intentará crear tanto protagonista como enemigos de forma manual.

Boceto del protagonista EY-K



Boceto de robots enemigos



Boceto de la fábrica abandonada



Nota para GitHub Wiki: las tres imágenes anteriores deben subirse al repositorio de la Wiki dentro de una carpeta images/ con esos nombres, o reemplazar las rutas por las rutas reales de los archivos. Un enlace a un álbum de Imgur (https://imgur.com/a/13hzudt) no es una URL directa de imagen y GitHub no lo renderiza mediante ![]().

> 3 APORTES

> En esta sección se enumeran las contribuciones y mejoras innovadoras que diferencian a EY-K de los plataformas clásicos:

* Evasión Crítica (Enemigos Indestructibles): A diferencia de Super Mario Bros., donde el jugador puede derrotar enemigos saltando sobre ellos, en EY-K los robots defectuosos son invulnerables. El aporte innovador es eliminar el combate para centrar toda la dificultad en el diseño de rutas de escape y la precisión del salto, cambiando la dinámica de vencer por la de sobrevivir.

* Mecánica de Degradación por Batería: Se introduce una variable de supervivencia que no existe en referentes tradicionales.

* Ralentización Progresiva: La energía no es solo una barra de vida; su disminución afecta directamente la física del juego. A menor carga, el robot pierde velocidad de desplazamiento y potencia de salto, aumentando la dificultad de los obstáculos de forma dinámica.

* Estado de Apagado (Game Over Técnico): El agotamiento total de la batería conlleva al apagado del sistema de EY-K.

* Mecánica de persistencia de datos: Mediante la conexión con una base de datos de MariaDB, se permite registrar jugadores, partidas, puntajes e historial, y recuperar esa información desde el juego mediante consultas SQL.