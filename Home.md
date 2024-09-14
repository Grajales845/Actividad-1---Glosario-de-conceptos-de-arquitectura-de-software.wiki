Actividad-1---Glosario-de-conceptos-de-arquitectura-de-software wiki!

Estudiante: Alberto Grajales González.

___________________________________________________________________________________________________________________________________________________________

## **Patrones Arquitectónicos.**
  
### 1. Patrón en Capas.
        
Organiza el sistema en capas con funcionalidad relacionada con cada capa. Una capa da servicios a la capa de encima, de modo que las capas de nivel inferior representan servicios núcleo que es probable se utilicen a lo largo de todo el sistema (Somerville, 2011, p 158).

**Capa de Presentación:**  Gestiona la interacción con el usuario final (visualización). Muestra los datos al usuario y recoge las entradas del mismo.

**Capa de Negocio:** Contiene la lógica central del sistema. Aquí se implementan las reglas de negocio y el comportamiento que determina cómo el sistema responde a las solicitudes del usuario.

**Capa de Datos:** Gestiona el acceso y manipulación de los datos almacenados, típicamente en una base de datos u otros sistemas de almacenamiento persistente.

![image](https://github.com/user-attachments/assets/75b41cc0-2b2b-4864-84ee-673ec6f35135)

https://arevalomaria.wordpress.com/wp-content/uploads/2010/12/ejemplo_mvc1.png

Este modelo lo podemos usar en:

                     - Aplicaciones empresariales grandes y complejas (Sistemas de gestión empresarial ERP, CRM...).

                     - Desarrollo de aplicaciones web.

                     - Sistemas bancarios o financieros.

Ejemplo de un escenario de Gestión de Usuarios:

![image](https://github.com/user-attachments/assets/0e05a0e9-8675-41c1-9a2f-7078ca86264f)

CAPA DATOS

![image](https://github.com/user-attachments/assets/68be1d49-42fb-420b-8f0a-f3d527900013)

CAPA NEGOOCIO

![image](https://github.com/user-attachments/assets/258a4907-d89c-4615-9ed3-e972baef75d4)

CAPA PRESENTACION

![image](https://github.com/user-attachments/assets/ed9ba02b-4755-4a59-996f-55e1099765b7)

 

### 2. Patrón de Cliente-Servidor.

La funcionalidad del sistema se organiza en servicios, y cada servicio lo entrega un servidor independiente. Los clientes son usuarios de dichos servicios y para utilizarlos ingresan a los servidores (Somerville, 2011, p 161).

**Cliente:** Inicia la comunicación enviando una solicitud al servidor. EL cliente no tiene que gestionar la lógica compleja; simplemente actúa como interfaz de usuario (como un navegador web o una app).

**Servidor:** Es el sistema que responde a las solicitudes del cliente, proporcionando los servicios o recursos solicitados. Es el que maneja las operaciones complejas, la lógica de negocios y el almacenamiento de datos.


![image](https://github.com/user-attachments/assets/7e4a74d8-cfd9-481b-85f8-bc1b613a8f29)

https://infimg.com/bimg/2019/02/diagrama-cliente-servidor.jpeg

Este modelo lo podemos usar en:

                     - Aplicaciones de bases de datos(sistema de gestión de inventarios).

                     - Aplicaciones Web-moviles (uber, WhatsApp).

                     - Sistemas correo electrónico (gmail, outlook)

Ejemplo:

![image](https://github.com/user-attachments/assets/a653afcd-f683-4abe-8ae6-6c40bf778ef6)


SERVIDOR

![image](https://github.com/user-attachments/assets/3b0aedad-8a4d-4e05-9890-47af3059d139)

CLIENTE

![image](https://github.com/user-attachments/assets/bf035b7c-e3e5-4e6a-b5f8-d12dafacbf5b)


### 3. Tubería y filtro (pipe and filter).

El procesamiento de datos en un sistema se organiza de forma que cada componente de procesamiento (filtro) sea discreto y realice un tipo de transformación de datos. Los datos fluyen (como en una tubería) de un componente a otro para su procesamiento. (Somerville, 2011, p 162).

**Tuberías:** Son los canales a través de los cuales los datos fluyen de un filtro a otro. Las tuberías conectan los filtros, permitiendo que la salida de un filtro sea la entrada de otro. Las tuberías pueden ser sincrónicas o asincrónicas, dependiendo de cómo se gestionan los datos.

**Filtros:** Son componentes que procesan los datos. Cada filtro toma una entrada, la transforma de alguna manera y produce una salida. Los filtros pueden ser de cualquier tipo y pueden realizar operaciones como filtrado, transformación, análisis, etc.


![image](https://github.com/user-attachments/assets/9188b6c3-7188-46d3-85dd-966dc850e587)

https://prezi.com/p/z4smwri59ayp/pipe-filter/


Este modelo lo podemos usar en:

                     - Aplicaciones de procesamiento de datos.

                     - Sistemas de procesamiento de audio y video.

                     - Aplicaciones que procesan imágenes

Ejemplo escenarios lista de números:

![image](https://github.com/user-attachments/assets/c1961786-70ff-45c7-a1af-9f2032dc12e2)

FILERTS:

![image](https://github.com/user-attachments/assets/91f0a41f-cb47-40d3-9d5a-4b63cdd208ae)

![image](https://github.com/user-attachments/assets/1d00502a-c0df-4828-a8ce-258ea249e112)

MAIN PIPE:

![image](https://github.com/user-attachments/assets/02f046c0-908c-47e2-ab16-5f68444a0039)




### 4. Patrón de Modelo-Vista-Controlador.

Este patrón tiene como principio que cada uno de los componentes esté separado en diferentes objetos, esto significa que los componentes no se pueden combinar dentro de una misma clase. Sirve para clasificar la información, la lógica del sistema y la interfaz que se le presenta al usuario.

**Modelo:** Maneja los datos del sistema y las operaciones asociadas a esos datos.

**Vista:** Define y gestiona cómo se presentan los datos al usuario.

**Controlador:** Dirige la interacción del usuario (por ejemplo, teclas oprimidas, clics del mouse, etcétera) y pasa estas interacciones a Vista y Modelo.


![image](https://github.com/user-attachments/assets/a9dc3c3c-4ef1-4b8c-b2f1-6f9b106bf79e)

Sommerville, I. (2011). Ingeniería de software. Pearson Educación. https://www-ebooks7-24-com.ibero.basesdedatosezproxy.com/?il=3313

Este modelo lo podemos usar en:

                     - Desarrollo de aplicaciones Web (frameworks).

                     - Aplicaciones de escritorio (word).

                     - Aplicaciones moviles (instagram).

Ejemplo calculo de suma:

![image](https://github.com/user-attachments/assets/f4e2043a-8816-4765-9e5f-5ed4f8bd4ddf)

MODELO:

![image](https://github.com/user-attachments/assets/350d2397-ea06-41e0-b6a3-bdd9a70a52b9)

VISTA:

![image](https://github.com/user-attachments/assets/1888052d-eec9-4e2b-b0a7-3e24f179ffe4)

CONTROLADOR:

![image](https://github.com/user-attachments/assets/60a647ca-3a33-4424-a67a-0ef3012b3802)

MAIN:

![image](https://github.com/user-attachments/assets/f0f45a7f-bbbb-4db7-8d3e-521944651811)



### 5. Patrón de Pizarra.

Se utiliza comúnmente en sistemas complejos que requieren la integración de diversos componentes o módulos que deben colaborar para resolver un problema específico. 

**Pizarra:** Es el medio donde se comparten datos y se lleva a cabo la comunicación entre los diferentes componentes del sistema. Actúa como un espacio de trabajo colaborativo donde se pueden almacenar y acceder a información y resultados. La pizarra puede ser un repositorio de datos, una base de datos, o un espacio en memoria donde se pueden escribir y leer datos.

**Fuente de conocimiento:** Representa las entidades que generan o producen información o conocimiento que se va a compartir en la pizarra. Estas fuentes pueden ser sistemas de procesamiento de datos, algoritmos de análisis, sensores, o cualquier otro componente que pueda aportar datos relevantes. Su función principal es publicar información en la pizarra para que otros componentes la utilicen.

**Componente de control:** Este componente se encarga de gestionar y coordinar la interacción entre la pizarra y las fuentes de conocimiento. Su responsabilidad incluye el monitoreo del estado de la pizarra, la gestión de las solicitudes de lectura y escritura, y la sincronización de las operaciones entre los diferentes componentes. Puede implementar lógica para determinar cuándo se deben activar las fuentes de conocimiento en función de los cambios en la pizarra.


![image](https://github.com/user-attachments/assets/901f4315-989e-4c80-a869-5703a72bf0ef)

https://aprendearquitecturasoftware.wordpress.com/wp-content/uploads/2018/10/blackboard2.jpg


Este modelo lo podemos usar en:

                     - Sistemas de monitoreo y control (entornos industriales).

                     - Sistemas de recomendación ( apps comercio electrónico o streaming)

                     - Juegos y simulaciones.

