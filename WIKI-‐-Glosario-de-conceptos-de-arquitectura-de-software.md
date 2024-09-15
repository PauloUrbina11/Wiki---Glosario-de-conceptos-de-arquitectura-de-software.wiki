# WIKI - Glosario de conceptos de arquitectura de software

## 1. Modelo Vista Controlador (MVC - Model View Controller) 

Descripción: El patrón MVC divide una aplicación en las tres componentes principales: el Modelo, la Vista y el Controlador. El Modelo se ocupa de los datos y la lógica de la aplicación. La Vista se encarga de la interfaz de usuario. El Controlador responde de las interacciones entre la Vista y el Modelo. 

Características:
* Presenta una clara separación entre la lógica de la aplicación y la presentación.
* Las vistas están separadas de los datos subyacentes.

Ventajas:
* Fácil mantenimiento y escalabilidad.
* Permite tener múltiples vistas para el mismo modelo.

Desventajas:
* Puede añadir complejidad innecesaria a aplicaciones pequeñas.
* El código del Controlador puede ser complicado (al manejar muchas interacciones).

Ejemplo:
Frameworks web como Ruby on Rails, Django y ASP.NET MVC implementan este patrón.

Ejemplo practico:
El modelo gestiona los datos, la vista muestra la información, y el controlador coordina la interacción entre el modelo y la vista.

![image](https://github.com/user-attachments/assets/080c809d-39be-41e3-8cf9-a5f8ffbe8eb6)

Referencia:
Fowler, M. (2003). Patterns of Enterprise Application Architecture. Addison-Wesley.

## 2. Arquitectura en Capas (Layered Architecture)

Descripción: Con este patrón se organiza el sistema como distintas capas, donde cada capa tiene una clara responsabilidad y únicamente se puede comunicar con las capas adyacentes. Es muy habitual en aplicaciones empresariales donde se separa claramente la presentación de la lógica de negocio y del acceso a datos.

Características:
* Se organiza en capas bien definidas que permiten separar la presentación, la lógica de negocio, la persistencia y la base de datos.
* Las capas superiores dependen de las capas inferiores.

Ventajas:
* Permite un fácil mantenimiento, ya que los cambios de una capa no impactan en el resto.
* Mejor organización del código proporcionando una estructura lógica.

Desventajas:
* El paso de datos entre las capas hace que el sistema sea más lento.
* Dificultades a la hora de adaptar nuevas tecnologías.

Ejemplo:
Un sistema de gestión empresarial en el que se distribuyen las responsabilidades por capas de presentación, lógica de negocio y acceso a datos.

Ejemplo practico: Las capas (datos, negocio y presentación) están bien definidas y cada una tiene una responsabilidad específica.

![image](https://github.com/user-attachments/assets/3d560190-3763-45d1-8af4-0f6152184ce5)

Referencia: 
Bass, L., Clements, P., & Kazman, R. (2012). Software Architecture in Practice (3rd ed.). Addison-Wesley.

## 3. Arquitectura de Tubería y Filtros (Pipes and Filters Architecture)

Descripción: El patrón en cuestión propone que los datos se desplacen a través de una serie de filtros interconectados por tubos, donde cada filtro de este modelo aplica su propia transformación a los datos para pasarlos al siguiente filtro de la cadena (tubería). Este patrón se encuentra con frecuencia en sistemas de procesamiento de datos.

Características:
* Los datos se desplazan en secuencia a través de componentes múltiples.
* Cada componente (filtro) es independiente y aplica su propia transformación.

Ventajas:
* Ofrece alta modularidad, ya que permite la reutilización auténtica y el cambio de orden de los filtros.
* Ofrece buena escalabilidad, ya que permite la creación de filtros sin complicaciones.

Desventajas:
* El rendimiento puede verse afectado si se añaden demasiados filtros.
* La gestión de errores puede complicarse.

Ejemplo:
Sistemas de procesamiento de datos como compilers o sistemas de procesamiento de flujo de datos.

Ejemplo practico: Los datos pasan por una serie de transformaciones secuenciales aplicadas por diferentes filtros.

![image](https://github.com/user-attachments/assets/22e0141c-9066-400a-a3d9-353b7f15c165)

Referencia: 
Buschmann, F., Meunier, R., Rohnert, H., Sommerlad, P., & Stal, M. (1996). Pattern-Oriented Software Architecture, Volume 1: A System of Patterns. John Wiley & Sons. 

## 4. Arquitectura de Microservicios (Microservices Architecture)

Descripción: La arquitectura de microservicios divide una aplicación en un conjunto de pequeños servicios que no dependen unos de otros, los cuales se comunican entre sí a través de APIs. Cada microservicio es autónomo y proporciona soporte a una función.

Características:
* Cada servicio se desarrolla y despliega de manera independiente, sin condicionar a los demás.
* Los microservicios pueden aplicarse utilizando diferentes tecnologías y bases de datos.

Ventajas:
* Escalabilidad independiente de cada microservicio.
* Flexibilidad de usar diferentes tecnologías para diferentes servicios.

Desventajas:
* Mayor complejidad en el manejo y coordinación de los servicios.
* Aumento de la sobrecarga de comunicación entre los servicios.

Ejemplo:
Amazon, Netflix y Spotify aplican microservicios para realizar escalabilidad y flexibilidad a sus plataformas.

Ejemplo practico: Servicios independientes que realizan tareas específicas y se comunican entre ellos para formar un sistema completo.

![image](https://github.com/user-attachments/assets/7a66c31c-e595-4be8-ad8b-051e5643a477)

Referencia:
Newman, S. (2021). Building Microservices: Designing Fine-grained Systems (2nd ed.). O'Reilly Media. 

## 5. Arquitectura Cliente-Servidor (Client-Server Architecture)

Descripción: El patrón del cliente-servidor consiste en la separación de funciones en clientes que demandan servicios de un servidor que satisface esa demanda. El cliente representa la interfaz que usa el usuario y el servidor es el programa que gestiona recursos y datos. 

Características: 
* El servidor es el que almacena, procesa y gestiona los datos. 
* El cliente es el que consume los servicios que proporciona el servidor. 

Ventajas: 
* El control de los recursos y los datos está centralizando. 
* Los clientes son más ligeros porque el servidor es el que ejecuta las operaciones más complejas. 

Desventajas: 
* El servidor puede convertirse en un único punto de fallo. 
* El servidor puede tener problemas de escalabilidad si no está bien dimensionado. 

Ejemplo: 
Un sistema web en el cual el navegador (cliente) establece comunicación con un servidor que provee los datos y recursos requeridos. 

Ejemplo practico: El cliente hace una solicitud al servidor, que procesa la solicitud y devuelve una respuesta.

![image](https://github.com/user-attachments/assets/452c151c-1ab3-4ced-8515-89a10c9bf149)

Referencia: 
Tanenbaum, A. S., & Van Steen, M. (2017). Distributed Systems: Principles and Paradigms (2nd ed.). Pearson. 