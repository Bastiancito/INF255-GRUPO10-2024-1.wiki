Indicar alguno de los actores identificados durante el levantamiento: Algunos de los actores que identificamos durante el levantamiento son los clientes que realizan los pedidos, puestos que estos interactuaran con el sistema para comprar productos. El gerente de la pyme también sera un actor importante puesto que será este quien estará supervisando lo que se realiza, así también estarán presentes los proveedores de insumos que estarán conectados para realizar actualizaciones sobre la disponibilidad de los insumos.
Escenario relevante dentro del contexto del negocio:  
Un escenario relevante dentro del contexto del negocio podría ser el proceso de gestión de pedidos. En este escenario, los usuarios realizarían pedidos a través de la plataforma, que luego serían procesados por el "personal" de Veysa o la misma Dueña para luego ser enviados a la manufactura para su producción y entrega.  

Diagrama y Patrón MVC
![MVC](uploads/c7cbccaff22ed98fee0031579d8a3956/MVC.png)
(1)El usuario interactúa con la plataforma a través de la vista.  
(2)La vista envía las solicitudes del usuario al controlador.  
(3)El controlador procesa las solicitudes y se comunica con el modelo.  
(4)El modelo actualiza los datos según las acciones del usuario y los envía de vuelta al controlador.  
(5)El controlador actualiza la vista con los datos actualizados y muestra la respuesta al usuario.  