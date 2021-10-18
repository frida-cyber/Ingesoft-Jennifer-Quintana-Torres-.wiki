•	CENTRO DE BATALLAS 
Se define que el centro de batallas contara con dos vistas las cuales será de interacción directa del jugador bien sea con otro jugador o con el mismo sistema operativo, las batallas serán casi automáticas cada dino tendrá su turno para elegir el ataque a utilizar solamente necesitando un clic sobre el botón de ataque.
REQUERIMIENTO CENTRO DE BATALLAS	
función	INGRESAR A BATALLAS
descripción	JUGAR BATALLAS EPICAS Y ALEATORIAS PARA CONSEGUIR RECOMPENSAS
entradas	EPICAS Y ALEATORIAS
fuente	AVATAR DETERMINADO POR SISTEMA Y JUGADOR EXTERNO
salidas	GANAR BATALLAS
destino	GANAR PUNTOS
acción	USUARIO CAPACITADO PARA GENERAR LAS ACCIONES PERTINENTES PARA GANAR O PERDER
pre condición	TENER CUENTA EN EL JUEGO
post condición	GANAR PARA SUBIR DE NIVEL
efectos	NO GANAR BATALLAS Y NO SUBIR PUNTOS
Tabla 1 CENTRO DE BATALLAS





















o	BATALLAS EPICAS
Batallas entre el jugador1 y otro jugador2 que también esté en línea buscando una batalla, sea encontrado aleatoriamente o que el jugador 2 este incluido en su lista de amistades, cada batalla ganada cuenta 10 puntos y son permitidas 10 diarias.
 
Ilustración 1 Caso de uso batallas Épicas




o	BATALLAS ALEATORIAS 
Batalla entre jugador y dinosaurio predeterminado por el sistema; cada batalla ganada cuenta 2 puntos y se permiten 20 diarias 
 
Ilustración 2 Caso de uso de batalla Aleatoria




•	SUBIR DE NIVEL
Métodos para subir de nivel se determina que será gracias a dos cosas según la alimentación para el dinosaurio y las batallas.

o	ALIMENTACION 
Se contarán con paquetes de alimento de diferentes precios, pero se determina que cada frutilla del paquete equivale a 1 pelea épica ósea 10 puntos 
 
Ilustración 3 Caso de uso Subir nivel 1


o	BATALLAS 
Las batallas épicas cuentan 10 puntos y las aleatorias 2 puntos, y como se tiene restricción del número de batallas máximas por día las épicas contaran 50 puntos por día, y las aleatorias 40 puntos diarios en el caso que se jueguen en su totalidad
 
Ilustración 4 Caso de uso Subir nivel 2




o	CANTIDAD DE NIVELES Y CARACTERISTICAS 
La cantidad de niveles determinados son 90 niveles para llegar a ese nivel se necesitará de un total 90 mil puntos, los niveles serán progresivos de tal manera que los primeros niveles sean fáciles de pasar y los niveles más altos tengan mayor de complejidad. El primer nivel necesita 25 puntos para pasar al segundo y el segundo duplicara el valor del primero quiere decir 50 puntos.
REQUERIMIENTO CANTIDAD DE NIVELES	 
función	SUBIR DE NIVEL 1 A 90 PROGRESIVAMENTE
descripción	90 NIVELES EN TOTAL CON UNA NECESIDAD DE 90 MIL PUNTOS PARA ALCANZAR LOS NIVELES 
Entradas	BATALLAS Y ALIMENTO
Fuente	BATALLAS EPICAS, ALEATORIAS, RECOMPENSAS DIARIAS Y SEMANALES Y ALIMENTO A LOS DINOS
Salidas	SUBIR DE NIVEL
Destino	SIGUIENTE NIVEL 
acción 	USUARIO CAPACITADO PARA GENERAR LAS ACCIONES PERTINENTES PARA SUBIR DE NIVEL
pre condición 	TENER CUENTA EN EL JUEGO
post condición 	 
Efectos	NO ABRIR RECOMPENSAS, NO JUGAR BATALLAS, NO ALIMENTAR DINOS
Tabla 2 SUBIR DE NIVEL






•	DINOSAURIOS
Serán los avatares estrellas del juego y se regirán por los elementos se determinarán sus poderes cada elemento tiene 1 dragón representativo inicial
o	TIPOS DE DINOSAURIOS
Los dinosaurios serán en clase de elementos en total serian 7 elementos 
1.	Agua 
2.	Fuego 
3.	Tierra 
4.	Aire 
5.	Luz 
6.	Oscuridad 
7.	Rayo

 
Ilustración 5 Caso de uso Tipo de dinosaurio
o	CARACTERISTICAS
Los dinosaurios contaran con tres características fundamentales fuerza, agilidad y defensa. Esto determina el nivel con el que puede ganar las batallas todas estas características van de 10 a 1000 y suben de 5 en 5 cada una de las características y esto depende de cada comida que se le da al dinosaurio 
Tabla 3 CARACTERISTICAS
REQUERIMIENTO CARACTERISTICAS DEL DINOSAURIO	 
función	DETERMINAR LAS CARACTERITICAS DE LOS DINOSAURIOS
descripción	CADA DINO CUENTA CON TRES CARACTERISTICAS AGILIDAD, FUERZA, DEFENSA
entradas	 
fuente	 
salidas	DINOSAURIOS
destino	CLASIFICAR PARA BATALLAS
acción 	USUARIO CAPACITADO PARA GENERAR LAS ACCIONES PERTINENTES PARAPOTENCIALIZAR PODER 
pre condición 	ATRAPAR DINOSAURIOS
post condición 	PURIFICACION PARA POTENCIALIZAR LOS DINOSAURIOS Y GANAR BATALLAS
efectos	NO POTENCIALIZAR LOS DINOSAURIOS 
o	DEBILIDAD Y FUERZA

 
Ilustración 6 Debilidad y Fuerza







•	RECOMPENSAS 
Se determinan unas recompensas por jugar las cuales serán unos sobres, van a ser 5 y contendrán frutas, vestuario y posiblemente un dinosaurio legendario.
o	DIARIAS
Diariamente se abrirán 5 sobres que contiene cada 1 una recompensa los sobres se abrirán con una diferencia de 1 hora cada uno
 
Ilustración 7 Caso de uso recompensas diarias
o	SEMANALES
Por cada semana que se completen el abrir los 5 sobres diarios; en 1 de los 5 sobres saldrá un legendario dinosaurio que se guardara en la dinastía jurásica con todas sus características.
 
 
Ilustración 8 Caso de uso Recompensas semanales





•	SISTEMA DE GUARDADO
El sistema de guardado se llama Dinastía jurásica y es donde se van a guardar los dinosaurios cada uno en la respectiva vista de su elemento.
o	DINASTIA JURASICA
Sistema de guardado donde se puede alimentar los dinosaurios y visualizar sus características completas además de su elemento base, se podrá buscar por nombres y por elementos
 
Ilustración 9 Caso de uso sistema de guardado

