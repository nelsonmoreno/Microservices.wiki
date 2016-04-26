En este punto ya es claro que los microservicios se usan principalmente en la construcción de aplicaciones distribuidas de empresa, es decir para desarrollar funciones de negocio que por sus características deben cumplir con algunos de los objetivos de un **sistema distribuido**.

### Accesibilidad
La mayoria de las implementaciones de microservicios permiten ser desplegados en plataformas con minimas capacidades de computo, de forma simple y eficiente. Lo No obstante permiten ser escalados a escenarios mas o menos demandantes, lo cual los hace economicos.
### Transparencia

**Transparencia de acceso:** el modelo de persistencia de los servicios es independiente para cada uno de los servicios, esto significa que cada cual eligira el modelo de datos que mas le convenga (relacional, documental, columnar, grafos)  por lo que en una API construida con microservicios usara por omisión el enfoque de persistencia poliglota. 

**Transparencia de ubicación:** en contraste con una aplicación monolitca con los microservicios la logica y los datos estan distribuidos en multiples end points, lo cual implica que tengamos que decidir el modelo con el cual el cliente va a interactuar con cada uno de estos. 

**El primero modelo** se conecta punto a punto con cada uno de los microservicios, como se muestra en la siguiente gráfica de ejemplo de una tienda en linea, sin embargo este modelo no es muy cómodo de administrar y no cubre el objetivo de transparencia de ubicación ya que el cliente debe conocer la dirección de cada microservicio.

**El segundo modelo** utiliza un patrón API Gateway, quien es responsable por el enrutamiento, composición y la transformación de protocolos.

Los beneficios de este segundo modelo ademas de la transparencia en la ubicación de los servicios, son que: puede proporcionar el servicio o API adecuada a cada cliente, reduce el número de llamadas a servicios ya que el gateway puede invocar multiples servicios simultaneamente con una sola llamada del cliente y simplifica la lógica y la complejidad del lado del cliente.

Esto modelo require conocer la ubicación de los microservicios con los cuales se comunica, especialmente cuando estos cambian de ubicación frecuentemente,  para testo se utiliza el patrón Service Discovery, para el cual existen dos alternativas, Server Side Discovery o Client Side Discovery, ambos usan el patron Service Registry:

**Server Side Discovery**: cuando el API Gateway realiza una llamada a un servicio lo hace a travez de un enrutador cuya dirección es bien conocida, este a su vez consulta la ubucación del servicio en el Service Registry, quien luego reenvia la llamada a dicha ubicación.

**Client Side Discovery: **cuando el API Gateway realiza una llamada, consulta la ubucación del servicio en el Service Registry quien a su vez reenvia la llamada a dicha ubicación.

**Transparencia en la replicación y las fallas:** como se aprecia en la grafica el enrutador actua tambien como un balanceador de carga, ocultando el número de copias que existen de los microservicios y al tiempo puede ocultar las fallas y recuperaciones de los mismos


### Grado de apertura de los microservicios:
La oferta de los microservicios se realiza sobre plataformas estandares con protocolos y lenguajes que garantizan la neutralidad, portabilidad y interoperabilidad.

### Escalabilidad:
Los microservicios son una de las tecnologias que ha evolucionado con las plataformas en la nube por lo que su implementación inicia desde computadores locales a ambientes con crecimiento y decrecimiento automatizado, a ademas estan deslocalizados geograficamente facilmente administrables de forma remota a traves de interfaces WEB. 
