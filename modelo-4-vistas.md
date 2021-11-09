La arquitectura del software se trata de abstracciones, de descomposición y composición de estilos 
Los diseñadores construyen la arquitectura usando varios elementos arquitectónicos elegidos apropiadamente. Estos elementos satisfacen la mayor parte de los requisitos de funcionalidad y performance del sistema.

 











Vista lógica:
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





Vista de desarrollo:
 La vista de desarrollo ilustra el sistema de la perspectiva del programador y está enfocado en la administración de los artefactos de software. Esta vista también se conoce como vista de implementación. 
Tabla 4 capas del sistema
interfaz	herramientas amigables al usuario 
componentes	sistema operativo, iOS, Android administrador base de datos
frameworks	hosting, dominio.
maquina visual abstracta	administración de recursos, tiempo de guardado, almacenamiento
elementos básicos	servidores, base de datos de guardado 

Vista de proceso: 
Los requerimientos no funcionales presentes en el juego jurassic go app se dividieron en diferentes factores.
•	Eficiencia
•	Seguridad lógica y de datos
•	Usabilidad
•	requerimientos de producto
•	Ejemplos de requerimientos no funcionales organizacionales
•	Ejemplos de requerimientos no funcionales externos

A continuación, se explican de manera sencilla para fácil entendimiento del cliente y de los diseñadores.


•	Eficiencia
o	El sistema debe ser capaz de operar adecuadamente con hasta 10.000 usuarios con sesiones concurrentes.

Tabla 5 Identificador Caso de uso Eficiencia
IDENTIFICADOR CASO DE USO:	VEERSION	NOMBRE:
CU_EFICIENCIA	1	EFICIENCIA
 	 	 
COMPLEJIDAD:	PRIORIDAD:
MEDIA - ALTA	MEDIA
REQUERIMIENTO FUNCIONAL ASOCIADO:
El sistema debe ser capaz de operar adecuadamente con hasta 10.000 usuarios con sesiones concurrentes.
ACTORES:
ACP_1 PROGRAMADOR
CASOS DE USO ASOCIADOS:
CU_EFICIENCIA
EL JUEGO DEBE DE FUNCIONAR  CORRECTAMENTE  Y SIN BLOQUEARSE CON VARIAS PERSONAS UTILIZANDOLA
 
 
 
PROPÓSITO:
EVITAR BLQUEOS EN EL JUEGO Y SATURACION DE LA BASE DE DATOS DE   LA APP
 
DATOS DE ENTRADA:
 
Id.	Nombre	Detalles del dato
Cu_eficiencia	ACP_1 PROGRAMADOR	EVITAR BLQUEOS EN EL JUEGO Y SATURACION DE LA BASE DE DATOS DE   LA APP
DATOS DE SALIDA:
Id.	Nombre	Validaciones
Cu_eficiencia	ACP_1 PROGRAMADOR	JUEGO FUNCIONAL SIN BLOQUEOS
 	 	 
 	 	 
 	 	 
 	 	 
 	 	 	 	 	 	 	 
PRECONDICIÓN:
TENER UNA BASE DE DATOS SOPORTADA






•	Seguridad lógica y de datos
o	El nuevo sistema debe desarrollarse aplicando patrones y recomendaciones de programación que incrementen la seguridad de datos.
o	Todas las comunicaciones externas entre servidores de datos, aplicación y cliente del sistema deben estar encriptadas utilizando el algoritmo RSA.
o	Si se identifican ataques de seguridad o brecha del sistema, el mismo no continuará operando hasta ser desbloqueado por un administrador de seguridad
 
Ilustración 10 Caso de uso seguridad sistema






•	Usabilidad
o	El sistema debe poseer interfaces gráficas bien formadas.
o	El sistema debe proporcionar mensajes de error que sean informativos y orientados a usuario final.
o	El tiempo de aprendizaje del sistema por un usuario no tendrá restricción horaria.

 
Ilustración 11 Caso de uso Usabilidad




•	requerimientos de producto
o	La aplicación debe ser compatible con todas las versiones de Android e IOS desde la versión año 2015
o	La aplicación deberá consumir menos de 500 Mb de memoria RAM.
o	La interfaz de usuario será implementada para un fácil entendimiento
o	La nueva aplicación debe manejar fuentes del alfabeto en inglés, Idiomas latinos (español, Frances, portugués, italiano), Arábico y chino.
IDENTIFICADOR CASO DE USO:	VEERSION	NOMBRE:
CU_PRODUCTO	2	producto
 	 	 
COMPLEJIDAD:	PRIORIDAD:
MEDIA - ALTA	ALTA
REQUERIMIENTO FUNCIONAL ASOCIADO:
El sistema debe ser capaz de operar adecuadamente con hasta 10.000 usuarios con sesiones concurrentes.
ACTORES:
ACP_2 DESARROLLADOR
CASOS DE USO ASOCIADOS:
CU_PRODUCTO
La aplicación debe ser compatible con todas las versiones de Android e IOS desde la versión año 2015
La aplicación deberá consumir menos de 500 Mb de memoria RAM.
La interfaz de usuario será implementada para un fácil entendimiento
La nueva aplicación debe manejar fuentes del alfabeto en inglés, Idiomas latinos (español, Frances, portugués, italiano), Arábico y chino.
PROPÓSITO:
APP SEGURA, DE FACIL DESCARGA Y ENTENDIMIENTO
 
DATOS DE ENTRADA:
 
Id.	Nombre	Detalles del dato
CU_PRODUCTO	ACP_2 DESARROLLADOR	APP SEGURA, DE FACIL DESCARGA Y ENTENDIMIENTO
DATOS DE SALIDA:
Id.	Nombre	Validaciones
CU_PRODUCTO	ACP_2 DESARROLLADOR	IDIOMAS, BAJA OCUPACION DE MEMORIA 
PRECONDICIÓN:
INGENIERIA DE SOFTWARE JUNTO CON BASE DE DATOS SOPORTADA 

Tabla 6 Identificación caso de uso de producto


•	Ejemplos de requerimientos no funcionales organizacionales

o	El proceso de desarrollo se gestionará por medio de una determinada herramienta web para gestionar el proceso de desarrollo de software.
o	Debe especificarse un plan de recuperación ante desastres para el sistema a ser desarrollado.
o	Las pruebas de software se gestionarán con una herramienta de gestión de software testing.



 
Ilustración 12 Caso de Uso organizacional








•	Ejemplos de requerimientos no funcionales externos

o	La app desarrollada debe cumplir con la ley de tratamiento en condiciones de igualdad para personas con discapacidad.
o	El sistema no revelara a sus operadores otros datos personales de los clientes distintos a nombres y números de referencia. Únicamente el nombre que se pongan como apodo en el juego
o	El nuevo sistema y sus procedimientos de mantenimiento de datos deben cumplir con las leyes y reglamentos de protección de datos 

Tabla 7 Identificación caso de uso requerimiento externo
 




Vista física: 
La vista física describe el sistema desde el punto de vista de un ingeniero de sistemas. Está relacionada con la topología de componentes de software en la capa física
 

•	Eficiencia
•	Seguridad lógica y de datos
•	Usabilidad
•	requerimientos de producto
•	Ejemplos de requerimientos no funcionales organizacionales
•	Ejemplos de requerimientos no funcionales externos

Escenarios:
Descripción de los escenarios que se pueden utilizar al momento de las vistas requeridas en prototipado 
