# Semana 6

---
## Seleccion de Escenarios de Calidad.

Para el desarrollo de la entrega cuatro, de acuerdo a los [escenarios de calidad definidos](https://uniandes-my.sharepoint.com/:p:/g/personal/c_zapatat_uniandes_edu_co/ERB6FDTa5TNMsO7EAE8ovD4BksQSCO-AVHpIfjU_1YjXDQ?e=FcIpLD) hemos selecciónado los siguientes escenarios de calidad para el desarrollo del experimento:

* Atributo de Calidad: Confidencialidad
  * Escenario de Calidad: Anonimizador de Datos

  ![Captura de pantalla 2025-03-01 a la(s) 9 17 47 p  m](https://github.com/user-attachments/assets/bcee389f-a3ac-49f0-a19a-43a3e9e0ab2f)

  * Objetivo:<br>
  Todas las imagenes recibidas por el sistema deben ser anonimizadas pra garantizar la confidencialidad de los usuarios y los proveedores de salud, evitando que sus datos sensibles sean expuestos. Para ello, los datos sensibles de las imagenes cargadas seran eliminados garantizandose que el 100% de las imagenes deben de estar anonimizadas antes de ser etiquetadas y guardadas. 



<br><br>
* Atributo de Calidad: Escalabilidad
  * Escenario de Calidad: Ingesta Masiva de Datos

  ![Captura de pantalla 2025-03-01 a la(s) 9 20 35 p  m](https://github.com/user-attachments/assets/b4850be9-41c5-4c1a-a36a-e5a60b9df3ff)

  * Objetivo: En picos de alta demananda ante un aumento en la cantidad de datos provenientes de partnership, el sistema ingesta debe escalar automaticamente para absorber el incremento, sin generar afectación en latencia ni en la integridad de los datos. Para ello, sistema deberá activar mecanismos de autoescalado y distribuir la carga en multiples instancia, garantizando así que el procesamiento sea continuo y sin retrasos. El incremento en carga debe ser hasta de un 150% en menos de 60 segundos, manteniendo una tasa de procesameinto del 99%. 

<br><br>
* Atributo de Calidad: Integridad
  * Escenario de Calidad: Integridad en la información Procesada para el etiquetado y categorización de datos

  ![Captura de pantalla 2025-03-01 a la(s) 9 21 46 p  m](https://github.com/user-attachments/assets/213da523-fc53-4bfd-b080-071220e48fca)

  * Objetivo: Garantizar que los datos etiquetados y categorizados sean correctos, completos y no sufran de alteraciones indebildas durante el procesamiento y la transmisión. Para ello no podrá haber pérdida de información ni data corrupta, siendo esta procesada y categorizada en el 99,95% de las veces

---
## Definicion de Eventos de Acuerdo a los Escenarios de Calidad


---
## Patrones y Tacticas Usados para el almacenado de datos


---
## Plataforma de Despliegue