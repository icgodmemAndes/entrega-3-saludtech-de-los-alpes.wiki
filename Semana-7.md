# Semana 7

### Recursos
- [Postman Colección](https://documenter.getpostman.com/view/5528678/2sAYdoF7Vr)
- [Diagramas TO-BE Refinados](https://uniandes-my.sharepoint.com/:b:/g/personal/c_zapatat_uniandes_edu_co/ETiIykxmKKdOhxj27bFC1c0BfyL0lkYXXLCRAk4K4YiVNQ?e=mdeTIv)
---
## Selección de Escenarios de Calidad.

Para el desarrollo de la entrega cinco (entrega final), de acuerdo a los [escenarios de calidad definidos](https://uniandes-my.sharepoint.com/:p:/g/personal/c_zapatat_uniandes_edu_co/ERB6FDTa5TNMsO7EAE8ovD4BksQSCO-AVHpIfjU_1YjXDQ?e=FcIpLD) hemos selecciónado los siguientes escenarios de calidad para el desarrollo del experimento:

* Atributo de Calidad: Confidencialidad
  * Escenario de Calidad: Anonimizador de Datos

![Escenario de calidad confidencialidad](https://github.com/user-attachments/assets/4b2fd547-973e-4979-a8fe-5ea50594d056)

  * Objetivo:<br>
  Todas las imagenes recibidas por el sistema deben ser anonimizadas para garantizar la confidencialidad de los usuarios y los proveedores de salud, evitando que sus datos sensibles sean expuestos. Para ello, los datos sensibles de las imagenes cargadas seran eliminados garantizandose que el 100% de las imagenes deben de estar anonimizadas antes de ser etiquetadas y guardadas. 


<br><br>
* Atributo de Calidad: Escalabilidad
  * Escenario de Calidad: Ingesta Masiva de Datos

![NoMonoliticas-2025-03-08-035958](https://github.com/user-attachments/assets/8d2a4c67-0fd9-445e-9752-c66066b1ebea)

  * Objetivo: En picos de alta demananda ante un aumento en la cantidad de datos provenientes de partnership, el sistema ingesta debe escalar automaticamente para absorber el incremento, sin generar afectación en latencia ni en la integridad de los datos. Para ello, sistema deberá activar mecanismos de autoescalado y distribuir la carga en multiples instancia, garantizando así que el procesamiento sea continuo y sin retrasos. El incremento en carga debe ser hasta de un 150% en menos de 60 segundos, manteniendo una tasa de procesameinto del 99%. 

<br><br>
* Atributo de Calidad: Integridad
  * Escenario de Calidad: Integridad en la información Procesada para el etiquetado y categorización de datos

  ![Captura de pantalla 2025-03-01 a la(s) 9 21 46 p  m](https://github.com/user-attachments/assets/213da523-fc53-4bfd-b080-071220e48fca)

  * Objetivo: Garantizar que los datos etiquetados y categorizados sean correctos, completos y no sufran de alteraciones indebildas durante el procesamiento y la transmisión. Para ello no podrá haber pérdida de información ni data corrupta, siendo esta procesada y categorizada en el 99,95% de las veces

## [Resultados de la experimentación](https://uniandes-my.sharepoint.com/:b:/g/personal/c_zapatat_uniandes_edu_co/ET5jE2KPjw5Po4lSaMKwLnoBhZOoP5wQsb1Wgxl2HAh0Ng?e=xs5gtF)

**[PDF](https://uniandes-my.sharepoint.com/:b:/g/personal/c_zapatat_uniandes_edu_co/ET5jE2KPjw5Po4lSaMKwLnoBhZOoP5wQsb1Wgxl2HAh0Ng?e=xs5gtF)**

---
## Definición de Eventos de Acuerdo a los Escenarios de Calidad
Como se puede observar, en este experimento contaremos con cuatro componentes que interactuarán entre sí mediante comandos y eventos emitidos:

* El primer componente es un **comando enviado por el Backend for Frontend para solicitar la creación de una ingesta**. El microservicio de ingesta está suscrito al tópico donde se emite dicho comando y, al recibir el mensaje, extrae la información relevante, como el ID del proveedor, el ID del paciente y la ruta del archivo que se intenta persistir. <br>

* Una vez el microservicio ingesta procesa el comando previamente mencionado, éste emite un **evento notificando la creación de ingesta** así como un comando para la anonimización de la data. 
  * **El evento** es consumido por el `modulo de Imagenes de Ingesta`, mediante el cual se hace simulacion mediante **randomización para persistir en la base de datos si la imagen fue aceptada o rechadaza**.<br>
  * **El comando** emitido tiene como fin **solicitar el anonimizado de las imagenes**. Este comando consumido por el microservicio de anonimización de datos.<br>

* Dentro del microservicio **anonimizador de datos** se emite dos comandos una vez la anonimización es procesada exitosamente
  * **El primer comando** es consumido por el microservicio de **etiquetado y categorización** mediante el cual se solicita la categorización y etiquetado de la data.<br>
  * **El segundo comando** que emite solicita la **eliminación de la data en crudo ingestada**. Este comando emite un mensaje enviando el **ingesta_id** y es consumido por el microservicio **ingesta**, el cual realiza **un soft delete** de la información de la ingesta.<br>

* Dentro del microservicio de **etiquetado y categorizacion de datos** se emite un comando de entrenamiento de data al IA. Para fines de este experimento, estamos simulando la respuesta de los modelos de entrenamiento, y se emite un segundo comando para que después de etiquetado y categorización **se distribuya la información**.<br><br><br>

* En caso de que se produzcan fallos en alguno de los microservicios, se realizan comandos de compensación para revertir toda la transacción hasta su origen usando el patron sagas con coreografia. Iniciando por el microservicio de **etiquetado y categorización de datos*** se emite un comando **Revertir anonimizado** para que el microservicio **anonimizador de datos** los reciba y realice las respectivas actividades de compensación de la anonimización, posterior a esto, el **anonimizador de datos** emite un comando **Revertir ingesta** el cual es consumido por el microservicio de **Ingesta** El cual se encarga de revertir la operación de ingesta de la data. Finalmente, se emite un **Evento de fallo de ingesta** el cual es recibido y consumido por el componente **BFF** para que el usuario finalmente obtenga retroalimentación de la falla en su transacción larga.

### Haciendo uso de Eventos de Integración:

Bajo lo mencionado anteriormente, hemos optado por el uso de **eventos de integración** en lugar de eventos con carga de estado debido a las siguientes razones: 

1. Los eventos de integración permite un _**desacomplamiento entre microservicios**_ ya que permite la interación sin depende del estado completo de otros servicios. Cada microservicio necesita reaccionar únicamente a eventos relevantes sin almacenar o gestionar información innecesaria (_**ej: El microservicio de etiquetado y categorización no necesita enterarse de que la data cruda es eliminada**_). 

2. Con el uso de eventos de integración _**se optimiza el tráfico de datos**_ dado que el peso de los mensajes en la comunicación son significativamente de menor peso vs los mensajes emitidos a partir de eventos de integración, con lo que se hace uso eficiente en el uso de la red y por ende se mejora la eficiencia general del sistema. 

3. Al representar acciones especificas, los eventos de integración facilizan la trazabilidad de los cambios que ocurrieron en el sistema, lo que a su vez favorece al monitoreo y depuración.

4. Finalmente, y como se ha podido observar a lo largo del contenido del curso, los eventos de integración facilitan la restauración en el flujo de trabajo en caso de fallos o pérdida de datos, sin necesidad de reconstruir estados completos de las entidades involucradas. Esto está alineado con el objetivo que se quiere lograr mediante el atributo de calidad de Integridad.<br><br><br>

### Avro vs Protobuf:
Para la serialización de eventos, hemos decidio usar Apache Avro en lugar de Protobuf debido a las siguientes ventajas: 

1. Avro permite una definicion menos estricta y manejo de cambios en versiones menos complejo. Esto a su vez facilita la integración en la comunicación entre microservicios, en donde se pueden tener diferentes versiones del esquema sin romper la retrocompatibilidad entre estos.

2. Al tener como restricción técnica el uso de Apache Pulsar como Broker de eventos, vemos que Avro ofrece una integración más fluida gracias a su compatibilidad con Confliente Schema Registry, permitiendo validar y gestionar esquemas de eventos de manera centralizada. 

3. Avro tiene un mejor desempeño en escenarios donde se requiere serialización rápida y eficiente, al igual que favorece el desacoplamiento y la escalabilidad, lo cual se alinea con los atributos de calidad que hemos seleccionado para la ejecución de este experimento. 

### Haciendo uso de Eventos de Integración:
---
## Patrones y Tacticas Usados para el almacenado de datos
Para este experimento, hemos optado por un enfoque **descentralizado** con ciertas estrategias de sincronización cuando sea necesario. A continuación, las razones que nos llevaron a tomar dicha decision: 


1. Mayor autonomía de los microservicios (Descentralización):
Cada uno de los tres microservicios mantendrá su propia base de datos con el fin de garantizar la independencia y favorecer el desacoplamiento. A su vez esto facilita la escalabilidad, permitiendo que cada servicio maneje su propia lógica de persistencia sin depender de una única base de datos centralizada. 

2. Aunque cada microservicio mantiene su propia base de datos, ciertos datos clave, como el estado de procesamiento de la ingesta de datos es propagado a través de los eventos de integración, esto con el fin de evitar consultas a otras bases de datos, facilitando así la sincronización eventual sin generar dependencias fuertes.

3. Para garantizar la trazabilidad de los datos, vamos aplicar estrategias como soft delete en el microservicio de ingesta. Esto nos permitirá eliminar registros sin perder completamente la información. 


### Uso del Patron CRUD

Además de ser un patron ampliamente utilizado, consideramos que para el objetivo que se quiere con el experimento de poner en marcha una prueba de concepto, el tener que no depender de una infraestructura adicional para el almacenamiento de eventos como sucede con los Event Sourcing, nos facilitó el desarrollo y mantenimiento de los microservicios. 

Adicional a esto con el Patron CRUD se pueden acceder directamente a la ultima versión del estado de la informacion sin necesidad de tener que construirlo desde el historial de eventos. Esto reduce complejidad operatica y facilita las consultas en tiempo real. Además por como se han estructurado las operaciones y gestion de los datos dentro de los microservicios del experimento, no requerimos mecanismos avanzados de versionado o trazabilidad granular de cambios en el estado. 

Por ultimo, como decidimos implementar dentro de ciertas tablas Soft Delete en lugar de eliminaciones fisicas, con el patron CRUD se facilita la trazabilidad sin mantener un historial completo de eventos. 

### Uso del Patron sagas por coreografia

La lógica de negocio se encuentra localizada en cada servicio y cada servicio administra y valida su propio dominio. Por cada acción también definimos una acción de compensación en caso de fallo. Para la arquitectura planteada para saludTech de los Alpes, se tiene una Long running transaction para el proceso de tratamiento del video ingestado por una compañia usando una coreografia completa desde el BFF hasta el componente de etiquetado, donde cada microservicio va actualizando datos en su propia base de datos y emitiendo comandos para que los demas microservicios sigan complementando la transacción. En caso de fallos, se desea que las operaciones anteriores sean revertidas teniendo control de todas las operaciones realizadas, por tal motivo se introducen operaciones de compensación o "rollback" donde cada servicio le comunica al anterior que hacer para que se propage la compensación desde donde se origino hacia el BFF como se observa en la figura a continuación.

![image](https://github.com/user-attachments/assets/dfea54c1-2ff2-4247-b747-1c1b0ac37f73)

#### Validación por sql query de ejecución de la coreografía.

`select  i.id as id_ingesta, a.id as id_anonimizao, e.id as id_etiquetado,
		i.estado as estado_ingesta, a.url_path as estado_anonimizado, e.estado as estado_etiquetado
	from ingestas.ingestas i
	left join anonimizados.anonimizados a on i.id = a.id_ingesta
	left join etiquetados.etiquetados e on a.id = e.id_anonimizado
where i.id = 'b84fd4b4-980d-40a0-92d6-88239add8134' and i.estado = 'Fallida';`

![image](https://github.com/user-attachments/assets/7a2ce9fc-7c5e-4865-af2f-e886b243bfdd)

### BFF

Nuestro backend for front posterior a la terminación de los experimentos, además consumir los eventos de creación de una ingesta, se le adicionaron los eventos de ingesta fallida (el cual sucede cuando por coreografía se hace el flujo de compensación) y el evento de alerta ingesta (el cual consiste en notificar que se presento un problema en el eliminado de la data cruda).

Como se observa en la imagen, se logra observar el funcionamiento del backend for Frontend. En la parte superior tenemos el correcto funcionamiento de este componente mediante el uso de GraphQL mediante el cual se hace la ejecución de los compandos emitidos al sistema, para este caso la ejecución del comando crear-ingesta del cual se recibe como codigo de respuesta 203. ​
​
A su vez en la parte inferior se observa cómo el Backend For Frontend esta suscrito a los distintos eventos que son emitidos desde el sistema, en este caso son 3 tipos de eventos: ​
​
1. Evento-Ingesta-Creada: Emitido desde el componente ingesta una vez se ha creado correctamente una ingesta. ​
2. Evento-Fallo-Ingesta: Emitido desde el componente ingesta cuando la creación de una ingesta no ha sido correcta. ​
3. Evento-Alerta-Ingesta: Emitido desde el componente ingesta cuando la eliminacion de data en crudo de una ingesta, una vez ha sucedido la anonimización, no ha sido exitosa. 

![image (5)](https://github.com/user-attachments/assets/e07e3b33-f861-4dd9-a2af-8091f2483df5)

---
## Plataforma de Despliegue

Para este experimento, hemos decidido utilizar Google Cloud Platform (GCP) como nuestra plataforma de despliegue. La principal razon es que contabamos con el bono redimible otorgado por la universidad, adicional a la experiencia que hemos adquirido en cursos anteriores en el manejo de la plataforma nos permite reducir el costo y esfuerzo requerido para la implementación.  Adicional GCP se caracteriza por ser una plataforma flexible que permite el escalado automático de los recursos segun la demanda, ideal para el tipo de pruebas de carga y analisis de rendimiento que necesitamos realizar dentro de este experimento. 

Otra de las razones por las que elegimos GCP es su compatibilidad con Kubernetes mediante su servicio Google Kubernetes Engine, lo que facilita aun mas el despliegue de aplicaciones basadas en microservicios como sucede en este caso, garantizando a su vez que cada microservicio puede operar de forma independiente dentro de una arquitectura distribuida. 

Dentro de la Herramienta s se construyeron los siguientes recursos: 

### Instancia EC2 Para el despliegue de Pulsar

![Captura de pantalla 2025-03-02 a la(s) 6 07 30 p  m](https://github.com/user-attachments/assets/d30c60e9-e93c-4f69-a7fd-407da92c7ce6)


### Base de Datos MySQL por cada uno de los microservicios

<img width="657" alt="Captura de pantalla 2025-03-02 a la(s) 9 04 10 p  m" src="https://github.com/user-attachments/assets/c6c8d797-4f05-4f94-8cf8-83c2a7523d77" />

### Artifact Registry para imagenes
![image](https://github.com/user-attachments/assets/70b09084-8548-4dcc-a7a2-c0cf7ca3295b)


### Cluster de Kubernetes con Kubernetes Engine

![Captura de pantalla 2025-03-02 a la(s) 6 09 22 p  m](https://github.com/user-attachments/assets/58e21e22-7694-4121-b50d-9cd7b0d5711a)

### Ingress
<img width="1445" alt="Captura de pantalla 2025-03-02 a la(s) 9 02 05 p  m" src="https://github.com/user-attachments/assets/40752875-9988-4ebc-8994-ea376a912824" />


### Cargas de trabajo para cada uno de los microservicios
<img width="1454" alt="Captura de pantalla 2025-03-02 a la(s) 9 02 17 p  m" src="https://github.com/user-attachments/assets/90b59241-5324-4761-962a-dd51e0a3a8ec" />