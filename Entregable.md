# Alcance

Desarrollar una aplicación móvil que le permita a los usuarios de tarjetas de crédito tuya simular el pago de una gran variedad de productos a través de múltiples cuotas, estos productos pueden ser consultados a través de la propia aplicación o escaneados con códigos QR haciendo uso de la cámara del dispositivo móvil. Algunos de los productos pueden tener descuentos exclusivos con el uso de productos tarjetas de crédito tuya para el pago; Estos productos podrán ser identificados dentro de la aplicación y su descuento se tendrá en cuenta para la simulación al igual que la cuota de manejo de la tarjeta de crédito. Adicionalmente, existirá la opción de tener en cuenta abonos de capital que modifiquen las cuotas definidas. Los datos resultantes de la simulación serán mostrados al usuario a través del valor total a pagar y una tabla de amortización que detalle todas y cada una de las cuotas a pagar y los abonos de capital establecidos por el usuario, todo con sus respectivas fechas. Los usuarios podrán ingresar a la aplicación con los mismos datos empleados en las demás aplicaciones de tuya y podrá hacer simulaciones con las tarjetas de crédito que posea, por lo cual, detalles como el saldo disponible serán tenido en cuenta al momento de hacer la simulación. Para aclarar dudas e informarse con respecto al uso de la aplicación, habrá una guía de usuario accesible en cualquier momento que explique apropiadamente el uso de todas las funcionalidades de la aplicación.

# Descripción de Componentes

El sistema está diseñado como una arquitectura de tres capas, las cuales son: capa de presentación, capa de lógica, y capa de datos. A continuación, se hace una descripción detallada de los componentes que contiene cada capa:
* **Capa de presentación:** El nivel de presentación es la interfaz de usuario y de comunicación de la aplicación, donde el usuario final interactúa con la aplicación. Su objetivo principal es mostrar información al usuario y recopilar datos de este. En últimas, esta capa contiene todas las vistas que estarán disponibles para el usuario en la aplicación móvil. Las vistas son las siguientes:
  * Simulation View: Constituye la lógica que muestra todo lo relacionado con la simulaciones de compras de productos, esto incluye los pagos y el interés que se dan en los meses que se eligió para pagar un producto en específico.
  * Errors: Consituye toda la lógica que representa de manera adecuada los posibles errores que se puedan dar en la aplicación.
  * Product View: Consituye la vista en donde el usuario elige un producto a su lista de simulación, ya sea por busqueda o por código QR.
  * Home View: Constituye la vista que ofrece la pantalla principal en el aplicativo. Aquí aparece las opciones que tiene el usuario para realizar una simulación.
  * Auth View: Vista relacionada con el login que tiene que realizar el usuario para ingresar al aplicativo.
  * Layout: este componente hace referencia a aquellos elementos que son comunes en todas las vistas de la aplicación.

* **Capa de aplicación:** En esta capa, contamos principalmente con dos componentes generales, los cuáles son los controladores y los modelos(o servicios de acuerdo a la terminología de NestJS, el cuál es el framework que se utilizará para manejar la lógica en el lado del backend). A continuación se explica el funcionamiento de los controladores:
  * Simulation Controller: Responde a los eventos que el usuario dispara para ver cómo es el financiamiento de su producto(s).
  * Product Controller: Responde al evento que dispara un usuario cuando quiere agregar o quitar de su simulación un producto en específico.
  * CreditCard Controller: Este componente se encarga de manejar las tarjetas de crédito que tiene el usuario apropiadamente para la realización de las simulaciones.
  * Home Controller: Se encarga de presentar la información relevente que debe de ir en la página principal del aplicativo.
  * Auth: Es responsable de realizar la autenticación adecuadamente del usuario dentro del aplicativo (login).

  Además de los controladores, se tienen un conjunto de modelos/servicios que representa la    información clave (lógica de negocio) sobre 
  la cual el sistema opera:
  * Simulation Service: Dicho modelo, se encarga de representar toda la información relacionada con la simulación de financiación de productos. Esto incluye tener en cuenta la tasa de interés, la cantidad de cuotas, los descuentos de los productos, etc.
  * Product Service: Dicho modelo se encarga de modelar la información relacionada de los productos que se pueden adquirir con las tarjetas Tuya.
  * CreditCard Service: Este componente se encarga de tener la información que contiene las tarjetas Tuya como tal. Esto incluye cuotas de manejo, cupo, saldo, etc.
  * User Service: Se encarga de tener toda la información del usuario y relacionarlo con las tarjetas de credito, productos y simulaciones que realiza el usuario dentro del aplicativo.

* **Capa de datos:** Para la comunicación con el servidor de Bases de Datos que será MaraDB, se usará un ORM llamado TypeORM, el cual permitirá una comunicación eficiente con la base de datos a través del mapeo que hay entre objetos y entidades.

**Nota adicional:** Para la comunicación entre el Frontend y el Backend se utilizará un API Gateway para realizar las peticiones HTTP. Dicho API gateway tendrá distintos endpoints que constituyen los recursos que se van a utilizar desde el lado del back.

# Dimensión del Sistema

Teniendo en cuenta que hay más de 3 millones de usuarios que cuentan con tarjetas de la compañía Tuya, se estima que el programa podrá recibir alrededor de 300.000 peticiones concurrentes, lo cual constituye el 10% del total de usuarios. Además, el programa podrá hacer llamados asincrónicos a APIs Externas y base de Datos.
En cuanto a tiempos de respuesta, siguiendo los lineamientos de experiencia de usuario, se espera que el programa tarde menos de 2 segundos en responder en redirecciones y menos de 3 segundos en llamados a APIs y bases de datos.
Además de esto, el sistema estará acoplado bajo una arquitectura de tres capas, las cuales son la capa de presentación, de aplicación y de base de datos.
Para mejorar tiempos de respuesta, el sistema en su capa de aplicación, podrá contar con un balanceador de carga HTTP.  

# Requisitos No Funcionales - Atributos de Calidad

* **[CTNFR-001]:** El sistema debre proveer acceso para usuarios autenticados.
* **[CTNFR-002]:** El sistema debe estar preparado para una concurrencia de 300000 usuarios.
* **[CTNFR-003]:** El sistema en su capa de aplicación debe de tener un auto escalamiento en sus servidores.
* **[CTNFR-004]:** El sistema debe proveer un plan de backup de base de datos cada 7 días.
 

# Diagrama de Clases

![image](https://user-images.githubusercontent.com/53051441/154875767-c3f522e5-b486-480d-89e7-a64e6bf1b0cc.png)

**Nota:** Se sugiere abrir la imagen en una nueva pestaña para una merjor visualización.

# Diagrama de Componentes del Sistema

![Components-Components drawio](https://user-images.githubusercontent.com/53051441/154899354-7360a21e-189d-4c48-b142-59757d251c36.png)

**Nota:** Se sugiere abrir la imagen en una nueva pestaña para una merjor visualización.

# Diagrama de Despliegue del Sistema

![deployment](https://user-images.githubusercontent.com/53051441/159932266-86a4f044-f4ec-45e5-9484-9d166adfe0f5.png)

# Casos de Prueba


[Documento de casos de prueba](https://dev.azure.com/AvalonTests/)

# Diagrama de Despliegue continúo del Backend

![image](https://user-images.githubusercontent.com/53051441/166608227-85e678ba-3110-4e64-8741-318445cb9bab.png)


