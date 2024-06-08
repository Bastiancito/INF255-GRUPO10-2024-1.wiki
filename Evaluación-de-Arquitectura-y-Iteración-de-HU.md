# IDENTIFICACIÓN DE CONCERS IMPORTANTES

***

_**Usabilidad**_

> Escenario: Intuición y Facilidad de Uso
> Descripción: "Queremos que los usuarios encuentren el sistema intuitivo y fácil de usar."
* Explicación del Concern:

La usabilidad es un atributo de calidad que se refiere a la facilidad con la que los usuarios pueden aprender a utilizar un sistema, su eficiencia en el uso del sistema, la retención del uso aprendido, la tasa de errores y la satisfacción del usuario. Un sistema con buena usabilidad es intuitivo, fácil de navegar y reduce la carga cognitiva del usuario.

* Concern del Cliente: La plataforma debe ser intuitiva y fácil de usar para los usuarios finales, incluyendo dueños de PYMEs y clientes.
* Impacto en Atributos de Calidad: Este concern impacta en la usabilidad y accesibilidad.
* Decisiones de Arquitectura: Diseño de una interfaz de usuario (UI) amigable y pruebas de usabilidad para asegurar que los usuarios puedan navegar y utilizar la plataforma de manera eficiente.

_**Modificabilidad**_

> Escenario: Incorporación de Nuevas Funcionalidades
> Descripción: "Queremos agregar nuevas funcionalidades al sistema sin realizar cambios significativos en la arquitectura existente."
* Explicación del Concern:

La modificabilidad es la capacidad del sistema para facilitar el cambio. Esto incluye la adición, eliminación o modificación de funcionalidades sin introducir errores o afectar negativamente otros componentes del sistema. La modificabilidad es crucial en sistemas que deben adaptarse rápidamente a nuevas necesidades del negocio o cambios tecnológicos.

**Impacto en Decisiones de Arquitectura:**
* Diseño Modular: Implementar un diseño modular donde los componentes sean independientes y tengan interfaces bien definidas.
* Desacoplamiento: Utilizar patrones de diseño que promuevan el bajo acoplamiento, como el patrón de diseño de microservicios.
* Uso de Interfaces: Definir interfaces claras y estables para componentes que puedan cambiar frecuentemente.


_**Seguridad**_

> Escenario: Prevencion de acceso no autorizado
> Descripción: "Un usuario no autorizado intenta acceder al sistema de administración de productos"
* Explicación del Concern:

La seguridad en el desarrollo de software se enfoca en proteger la integridad, confidencialidad y disponibilidad de la información y los recursos del sistema contra accesos no autorizados, ataques y amenazas potenciales.

**Impacto en Decisiones de Arquitectura:**
* Autenticacion y Autorizacion: Eleccion de metodos de autenticacion y autorizacion centralizada que gestione y verifique credenciales de usuarios. Esto mejoraría la protección contra accesos no autorizados.
* Encriptación de datos: La necesidad de encriptar datos de tránsito y en reposo afecta cómo se diseñan las comunicaciones y el almacenamiento de datos.
* Monitoreo y detección de intrusiones: Necesidad de monitorear continuamente el sistema para detectar y responder a actividades sospechosas.

**ANÁLISIS DE DISEÑO Y REQUISITOS**

_**Usabilidad**_

* Análisis: El diseño debe centrarse en el usuario final, con un enfoque en la experiencia del usuario (UX) y diseño responsivo.
* Cambios Necesarios: Realizar pruebas de usuario y iteraciones basadas en feedback continuo para mejorar la UI/UX.

_**Modificabilidad**_

* Análisis: Suponiendo que el diseño ya incluye componentes modulares y desacoplados, la arquitectura permite cambios sin afectar otros módulos.
* Cambios Necesarios: Si el diseño no aborda la modificabilidad, sería necesario reestructurar los componentes para mejorar la modularidad y desacoplamiento. La implementación de una capa de abstracción podría ser una solución adicional.

_**Seguridad:**_

* Análisis: La seguridad debe ser integral, abordando autenticación robusta, encriptación de datos y protección contra ataques comunes para garantizar la integridad y confidencialidad de la información.
* Cambios necesarios: Implementar autenticación multifactor (MFA), encriptar todas las comunicaciones con HTTPS y datos sensibles en la base de datos y adoptar prácticas seguras de codificación como el uso de consultas preparadas y sanitización de entradas.


_**IDENTIFICACIONES DE TRADE-OFF Y RIESGOS**_

**Trade-off y Riegos de Usabilidad:**

* Trade-offs Un diseño centrado en la usabilidad puede limitar la flexibilidad para personalizar la plataforma según las necesidades específicas de diferentes PYMEs.
* Riesgos: Menor adaptabilidad de la plataforma a nichos de mercado específicos o funcionalidades avanzadas.

_**Trade-offs y Riesgos de Modificabilidad:**_

* Trade-offs: Mejorar la modificabilidad puede incrementar la complejidad inicial del diseño y el tiempo de desarrollo debido a la necesidad de definir interfaces y componentes modulares.
* Riesgos: Riesgo de sobrediseño donde la arquitectura se vuelve innecesariamente compleja, afectando otros atributos como el rendimiento.

_**Trade-off y Riesgos de Seguridad:**_

* Trade-offs: Aumentar la seguridad en el sistema implica implementar medidas como autenticación multifactor, encriptación de datos y protección contra ataques, lo cual puede implementar la complejidad y el costo del desarrollo y mantenimiento.
* Riesgos: El aumento de la complejidad puede llevar a errores de implementación, afectando la experiencia del usuario con procesos de autenticación más largos y potenciales problemas de rendimiento debido a la sobrecarga de encriptación. Además, una mayor inversión en infraestructura de seguridad puede desviar recursos de otras áreas críticas del proyecto.

## EXPLICACIÓN MODIFICACIONES

***
* Las modificaciones al código se basaron en mejorar la usabilidad dentro del sistema, para esto eliminamos la “API_PYMES” ya que buscamos flexibilizar la relación entre los productos y las pymes registradas en la base de datos, se crearon nuevos endpoints que permiten establecer una relación entre una pyme específica y uno o muchos productos, todo esto mediante una tabla de intersección entre las tablas de productos y de pymes de la base de datos.

* Se hizo una mejora respecto a la HU8, nuestro sistema además de permitir realizar un filtro para agilizar la búsqueda de una pyme registrada dentro de la plataforma, a la hora de seleccionar la pyme, el contenedor de productos también se actualiza y solamente muestra los productos que vende específicamente la pyme seleccionada.

* La razón por la que elegimos modificar esta parte del código fue porque de esta forma agilizamos la usabilidad del sistema por parte del usuario, logramos lo que busca el cliente, lo cual es permitir que en el sistema varias pymes puedan vender sus productos, y aunque no está implementado por completo un sistema de compra, este ya es un paso, ya que permite que otros usuarios puedan seleccionar una pyme registrada dentro del sistema y que al seleccionarla solo puedan ver los productos que vende la pyme que se seleccionó.

