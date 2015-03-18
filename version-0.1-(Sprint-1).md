![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/Icon.png)
# BattleQuiz

## Introducción

BattleQuiz es un proyecto integrador basado en un juego de preguntas y respuestas propuesto a los alumnos de 2º de DAM de la Universidad Europea de Madrid. Nuestra respuesta es este juego de estrategia para 4 jugadores que pone a prueba tus conocimientos y capacidad para tomar decisiones. Para ganar no basta con que seas el mas listo, si no que también has de ser el mejor estratega.


## Requisitos

*    Sistema Operativo: Android
*    SDK Minima: API 16, Android 4.1.x (Jelly Bean)
*    Compilación con JDK 1.7
*    Dispositivos: Smartphones y Tablet


## Permisos

*    Compras integradas
*    Identidad
*    Acceso completo a red
*    Controlar la vibración
*    Ver conexiones de red
*    Impedir que el teléfono entre en suspensión
*    Leer estado del teléfono
*    Escribir/Leer en memoria externa
*    Usar cuentas del dispositivo
*    Crear cuentas y establecer contraseñas


## Virtualización y Pruebas

Para llevar a cabo las pruebas y poder testear el juego vamos a usar varios dispositivos

### Físicos

* Moviles: Samsumg Galaxy S5, HTC One M7
* Tablets: Google Nexus 10

### Virtuales

* Moviles: Google Nexus 5


## Diseño

### Fuente 

Se ha usado la fuente gratuita HVD Comic Serif Pro:
http://www.fontsquirrel.com/fonts/HVD-Comic-Serif-Pro

### Paleta

- Se ha usado la siguiente paleta de colores. Cabe destacar que de dichos colores se usan diferentes tonalidades para representar sombreados.
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/Paleta.png)

### Mock Ups

- Pantalla de carga con ProgressBar para establecer conexion con BBDD y recuperar los datos necesarios
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/0.png)

- Pantalla de Login
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/1a.png)

- Pantalla de Registro
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/1b.png)

- Menu Inicial
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/2.png)

- Solo Mode > Modalidad de Solo Mode
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/3a.png)

- Multiplayer >
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/3b.png)

- Shop >
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/3c.png)

- Achievements >
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/3d.png)

- Solo Mode > Modalidad > Tema de las preguntas
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/4.png)

- Solo Mode > Modalidad > Ingles > Equipamiento
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/5.png)

- Solo Mode > Modalidad > Ingles > Equipamiento > Confirmación
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/6.png)

- Pantalla de Juego
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/7.png)

- Pantalla de Juego > Pregunta (se lanza al intentar colorear una casilla)
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/7a.png)

- Pantalla de Juego > Informacion sobre turno actual
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/7b.png)

- Pantalla de Juego > Boton Ajustes
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/7c.png)

- Pantalla de Juego > Boton Ajustes > Icono Home
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/7d.png)

- Pantalla de Juego > Juego Finalizado > Achievements logrados
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/8a.png)

- Pantalla de Juego > Juego Finalizado > Experiencia ganada y nivel actual
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/8b.png)

- Pantalla de Juego > Juego Finalizado > Dinero ganado
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/8c.png)

- Pantalla de Juego > Juego Finalizado > Posicion
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/8d.png)

- Pantalla de Juego > Juego Finalizado > Reintentar tablero o Menu principal
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/9.png)


### IconSets

- Free Flat Iconset1
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/IconSet1.png)

- Free Flat Iconset2
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/IconSet2.png)

- Free Solid Outlined Iconset
![](https://github.com/Migueleando/QizIt/blob/master/Assets/Screenshots/IconSet3.png)


### Mecánica de juego

La partida empieza con cada jugador en una esquina coloreada de su respectivo color. En el turno de cada jugador este puede moverse a una casilla adyacente (arriba, abajo, izquierda, derecha) siempre y cuando responda una pregunta; si lo hace correctamente entonces se considera un movimiento valido y se mueve a la nueva posición coloreando esta de su color. Acto seguido podrá seguir intentando moverse y así hasta que falle. Cada casilla suma puntos.

En cualquier momento el jugador activo puede usar uno de los objetos equipados (cada objeto tiene solo 1 uso durante la partida actual).

Ningún jugador puede pisar ninguna casilla coloreada, sea del color que sea, ni tan siquiera siendo el suyo propio.

La partida acaba cuando (SOLO MODE):

1. SUDDEN DEATH MODE: Cuando un jugador falla ya no juega mas. Se acaba cuando los 4 ya no pueden hacer movimientos y gana el que ha sumado mas puntos.
2. CLASSIC MODE: Cuando ningún jugador puede moverse se acaba la partida y gana el jugador que haya sumado mas puntos.
