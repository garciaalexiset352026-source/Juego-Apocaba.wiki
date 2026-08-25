# **PROYECTO FINAL – APOCABA**
## **1. INTRODUCCIÓN**
**1.1 Objetivo**
—---------------------------------------------------------------------------------------------------------------------------------------------------
El objetivo del trabajo es desarrollar un videojuego de supervivencia en 2D ambientado en un mundo post apocalíptico, inspirado en la jugabilidad de Zombotron. El juego será desarrollado utilizando Java
El jugador va a ser un militar retirado que está en un mundo post-apocalíptico que se entera que hay una cura en el obelisco para acabar con los zombies y su misión es llegar hacia ese mismo lugar para esparcirla desde la cima del obelisco y así propagar la cura. En el transcurso del viaje se irá encontrando con dificultades y deberá avanzar enfrentando zombies, superando obstáculos y derrotando a un jefe final para completar la historia. El proyecto aplicará conceptos de programación orientada a objetos, manejo de físicas, detección de colisiones y administración de recursos gráficos y sonoros.

**1.2 Alcance**
El juego estará compuesto por seis niveles ambientados en diferentes lugares representativos de la Ciudad Autónoma de Buenos Aires y sus alrededores. En cada nivel el jugador deberá llegar hasta la salida mientras derrota enemigos y supera distintos desafíos.
Durante el recorrido existirán diversas mecánicas de juego, como:
Caminar y correr.
Saltar.
Agacharse.
Trepar.
Nadar en sectores inundados.
Disparar diferentes armas.
Enfrentar enemigos comunes y jefes finales.
**Niveles**
**Nivel 1 – La Casa**
El juego comienza dentro de una vivienda común. El jugador deberá escapar atravesando habitaciones infestadas de zombis, evitando obstáculos como muebles caídos y tendrá que encontrar la llave del patio de la casa para poder salir a la calle y escapar.

**Nivel 2 – La Calle**
El personaje recorrerá calles destruidas mientras es perseguido por distintos zombis. El objetivo será sobrevivir hasta encontrar un refugio seguro. En una parte del nivel va a explotar un auto frente a nosotros y tenemos que aguantar oleadas de zombies hasta que se apague el fuego.

**Nivel 3 – El Subte**
El recorrido continúa dentro de una estación de subte parcialmente inundada. El jugador deberá atravesar túneles y vagones mientras combate enemigos vistos previamente y  tendrá que ir saltando sobre las cosas que flotan en el agua.

**Nivel 4 – Escape del Subte**
En este nivel, el agua va a inundar la estación de subte, obligando al jugador a tener que nadar para poder pasar por zonas atascadas e inundadas y tendremos que llegar a la superficie.

**Nivel 5 – Avenida 9 de Julio**
El jugador avanzará por la Avenida 9 de Julio enfrentando la mayor cantidad de enemigos vista hasta el momento hasta  llegar al Obelisco donde nos perseguirán los zombies rápidos detrás nuestro mientras vamos matando a los lentos que estarán en el frente.

**Nivel 6 – El Obelisco**
En el último nivel, llegando al obelisco hay un silencio aterrador, ningún zombie cerca hasta que el personaje llega al destino. El jugador deberá derrotar al jefe final para ingresar al Obelisco y liberar la cura desde su cima, poniendo fin a la epidemia.

## **2. DESCRIPCIÓN DE LA PROPUESTA**
—---------------------------------------------------------------------------------------------------------------------------------------------------
El proyecto se desarrollará utilizando Java 17 junto con el framework Unit, que permitirá administrar gráficos, físicas, animaciones, sonidos y entradas del usuario.
La propuesta toma como inspiración principal el juego Zombotron, incorporando una ambientación propia basada en escenarios emblemáticos de Buenos Aires y agregando nuevas mecánicas de exploración y progresión.


**Imagen del juego del que nos inspiramos:**

Se investigarán e implementarán distintos módulos del juego, entre ellos:
Sistema de movimiento del personaje.
Sistema de combate.
Inteligencia artificial para los enemigos.
Sistema de inventario.
Sistema de monedas y mejoras.
Gestión de niveles.
Efectos de sonido y música.

**Tipos de enemigos**
**Zombie Fisura**
Es un enemigo de poca resistencia pero muy veloz. Puede realizar un desplazamiento rápido (dash) para sorprender al jugador cuando se encuentra cerca.

**Zombie Turro**
Es uno de los enemigos más comunes del juego. Posee poca vida y representa la mayor parte de los zombis presentes en los primeros niveles.

**El Gran Bostero (Jefe Final)**
Es el enemigo más poderoso del juego. Inspirado de forma humorística en un barra brava convertido en zombi, aparecerá en el nivel final ubicado en el Obelisco. Poseerá mayor tamaño, fuerza, resistencia y ataques especiales, representando el desafío final antes de completar la historia. Este contará con un ataque en el que pega en el suelo con su arma y crea una onda expansiva y después otro ataque que tire las piedras grandes de la calle destruida.   

**Idea de Interfaz.**

##**3. APORTES**
—---------------------------------------------------------------------------------------------------------------------------------------------------
El proyecto aportará una propuesta original al trasladar un videojuego de supervivencia a escenarios inspirados en la Ciudad Autónoma de Buenos Aires, incorporando una ambientación reconocible para el jugador.
Además, el juego contará con una interfaz (HUD) donde se visualizarán:
Barra de vida.
Inventario.
Armas equipadas.
Cantidad de munición.
Monedas obtenidas.

**Sistema de mejoras**
Al derrotar enemigos, estos podrán soltar monedas. La cantidad obtenida dependerá del tipo y dificultad del enemigo.
Las monedas podrán utilizarse en distintos "kioscos” distribuidos a lo largo del mapa para:
Comprar nuevas armas
Adquirir munición.
Comprar botiquines y objetos de curación.
Este sistema permitirá que el jugador mejore progresivamente sus capacidades a medida que avance en la historia.

**Tipo de Armas**
Existirán distintos tipos de armas, con las que será más fácil eliminar a los enemigos. Algunas básicas se conseguirán a lo largo de la historia y las más especiales se tendrán que comprar en los “Kioscos”.
Chumbo: Arma básica con la que “arranca” el personaje con poco daño, buena
 cadencia y pocas balas.
Trabuco: Arma básica con más potencia que el “Chumbo” pero con menos balas.
Rifle: Arma Especial con Mucha potencia y buen alcance pero de balas escasas.
Revolver: Arma Básica pero Potente con alcance medio y con poca cadencia de disparo
SKAR: Arma ESPECIAL con MUCHA potencia y MUCHO alcance. 

**Logros**
Habrá un sistema de logros el cual el usuario deberá realizar para completar el juego al completo. 

**Tipo de Logros**
Logro Matar: matar 10, 20, 50 zombies 
Logro Boss: matar al Jefe Final		
Logro Vida: Pasar el juego sin recibir daño	

**Boceto de gameplay:**



