# Añadiendo dockerfile y nginx

<img width="1600" height="866" alt="image" src="https://github.com/user-attachments/assets/cb4655d3-77bb-4409-b614-cd243b68fc6d" />


### Descripción 

Para simplificar el despliegue en una única máquina virtual (VM), el proyecto se configuró mediante un Dockerfile centralizado en la raíz que unifica los entornos del frontend y el backend, a pesar de haber sido desarrollados y mantenidos por separado. Para resolver la comunicación y el enrutamiento de las peticiones entre ambos servicios dentro del mismo entorno, se implementó NGINX como proxy inverso; este se encarga de servir los archivos estáticos de la interfaz de usuario y de redirigir de manera eficiente el tráfico de las solicitudes HTTP hacia la API del backend bajo un mismo dominio o puerto.

Del mismo modo, se actualizó el .env para que se pudiera cambiar a la hora de haber levantado la VM (se pusieron los coampos necesarios porque, al igual que con el front y el bacl, la DB tambien corre en la misma VM). 

# Generación de VM en Google Cloud 

<img width="1600" height="866" alt="image" src="https://github.com/user-attachments/assets/597bd8c3-d691-453c-a303-19be393d663f" />

### Descripción 

Para alojar el proyecto, creé una instancia de máquina virtual en Google Cloud Platform (GCP) utilizando la configuración e2-small (con 2 vCPU y 2 GB de memoria RAM), la cual ofrecía el balance perfecto entre rendimiento y eficiencia para nuestra carga de trabajo. Esta elección nos permitió mantener la solución ligera y optimizada, logrando un costo de operación bastante rentable que ronda los 13 dólares mensuales aproximados.

# Instalación de Docker en la VM de GCP y clonación del repo

<img width="1600" height="868" alt="image" src="https://github.com/user-attachments/assets/36e6f6cf-df79-401c-a96f-ca3b48d6c610" />

<img width="1600" height="859" alt="image" src="https://github.com/user-attachments/assets/74ce0845-a8c6-49ab-9056-2a0cb97d92a5" />


### Descripción 

Para preparar el entorno de ejecución, se accedió por SSH a la máquina virtual configurada en GCP y se realizó la instalación completa de Docker, dejando listo el motor de contenedores en el sistema. Posteriormente, se clonó el repositorio del proyecto directamente en la VM, lo que permitió disponer de todo el código fuente del frontend, backend y los archivos de configuración en el servidor para iniciar el proceso de despliegue.

# Configurando variables de entorno 

<img width="1600" height="871" alt="image" src="https://github.com/user-attachments/assets/4551370a-4fe5-4562-b081-282e13d1c77f" />

### Descripción 

Para asegurar la conexión y el funcionamiento de la base de datos, se configuraron las variables de entorno necesarias en un archivo .env ubicado en la máquina virtual de GCP. Esto permitió establecer de forma segura las credenciales de acceso, los puertos y los parámetros de red requeridos para que los servicios de la aplicación interactuaran correctamente con MySQL.


# Configurando contenedor Docker en la VM 

<img width="1600" height="869" alt="image" src="https://github.com/user-attachments/assets/ec4cacd7-cb3b-47ac-8dc1-336a7840e29b" />

<img width="1600" height="869" alt="image" src="https://github.com/user-attachments/assets/86b6855d-8d8a-441d-90cc-c28e45784dd2" />


### Descripción 

Para poner en marcha la aplicación, se procedió a construir y levantar el contenedor Docker utilizando el archivo de configuración centralizado en la raíz de la máquina virtual de GCP. Este proceso permitió empaquetar y ejecutar tanto el frontend como el backend de forma simultánea, integrando las reglas del proxy inverso de NGINX para asegurar la correcta comunicación y disponibilidad de los servicios en el servidor.

# Mostrando el proyecto corriendo en la nube 

<img width="1600" height="867" alt="image" src="https://github.com/user-attachments/assets/e1122ff0-8851-43f8-b946-21eb2cd1a314" />


### Descripción 

Para verificar el correcto funcionamiento del sistema en producción, se accedió a la dirección pública de la máquina virtual en GCP para comprobar que el servicio respondía adecuadamente. Con esto se validó que tanto el contenedor Docker como NGINX operaban de forma integrada, permitiendo visualizar la interfaz del frontend y confirmar la conexión exitosa con el backend y la base de datos MySQL en la nube.


# Despliegue 

El proceso de despliegue de una arquitectura de software con capas de frontend y backend físicamente separadas dentro de una misma máquina virtual en Google Cloud Platform requiere una secuencia técnica rigurosa de empaquetado, aprovisionamiento e integración de servicios. A continuación, se detalla formalmente cada una de las fases ejecutadas en este modelo de despliegue unificado.

Empaquetado Multi-Etapa y Redirección de Tráfico con NGINX
La integración del código fuente del frontend y del backend en un único artefacto ejecutable se fundamenta en la implementación de un archivo de definición de contenedor (Dockerfile) ubicado en la raíz del repositorio. Este archivo utiliza una estrategia de compilación multietapa (multi-stage build). En la primera etapa, el entorno de construcción compila los activos estáticos del frontend generando minificación de archivos HTML, JavaScript y CSS. De manera paralela o consecutiva, se prepara el runtime de la aplicación backend estableciendo las dependencias correspondientes a la lógica de negocio.

La capa de red interna es gestionada por el servidor web NGINX, el cual actúa como un servidor de activos estáticos para el frontend y como un Reverse Proxy (proxy reverso) para el backend. Toda petición entrante al puerto HTTP público es recibida por NGINX; si el tráfico corresponde a la interfaz de usuario, NGINX entrega los archivos estáticos de forma directa. Por el contrario, si la petición coincide con rutas prefijadas para la API de la aplicación (por ejemplo, /api/*), NGINX intercepta el tráfico y lo redirige de forma transparente al socket o puerto local donde escucha el proceso del backend. Este mecanismo elimina la necesidad de configurar reglas complejas de CORS (Cross-Origin Resource Sharing) al unificar el origen bajo un mismo dominio e IP.

Configuración y Aislamiento de Variables de Entorno
La parametrización del entorno de ejecución se gestiona mediante la separación estricta entre el código fuente y las credenciales del sistema. Se utiliza un archivo de plantilla estandarizado (.envexample) para declarar los identificadores, variables de puerto y claves de conexión requeridas por el software, excluyendo cualquier valor sensible del control de versiones.

Durante la fase de preparación para producción, los parámetros contenidos en esta plantilla son sustituidos por las credenciales definitivas del entorno real. Esta configuración abarca las cadenas de conexión hacia la base de datos relacional MySQL, especificando los parámetros de host, puerto, nombre de base de datos, usuario y contraseña. La arquitectura garantiza que el contenedor de la aplicación consulte estas variables en tiempo de ejecución, manteniendo la seguridad de la información sensible y permitiendo la interoperabilidad con instancias de MySQL alojadas en servicios gestionados como Google Cloud SQL o en servidores dedicados dentro de la misma red privada virtual.

Aprovisionamiento de Infraestructura en Google Cloud Compute Engine
El entorno de alojamiento es provisto a través de la consola gráfica de Google Cloud Platform mediante el aprovisionamiento de una instancia de máquina virtual en Compute Engine de tipo e2-small. Esta especificación de hardware proporciona 2 vCPU compartidas y 2 GB de memoria RAM, representando un equilibrio óptimo de recursos computacionales para cargas de trabajo ligeras o entornos de validación operativa.

En esta fase, la configuración de infraestructura física y lógica abarca el filtrado de red a nivel de firewall virtual (VPC Firewall Rules). Se establecen explícitamente las reglas de ingreso (ingress rules) que permiten la apertura y el tráfico de paquetes a través de los puertos de red 80 (HTTP) y 443 (HTTPS). La máquina virtual recibe una dirección IP pública ejecutable, quedando habilitada para responder a las solicitudes web provenientes de la red de Internet.

Preparación del Sistema Operativo y Despliegue de Código
Una vez aprovisionada la máquina virtual, se establece una sesión remota segura mediante SSH para realizar el aprovisionamiento de software en el sistema operativo huésped. Se ejecuta la instalación del motor de ejecución de contenedores Docker, configurando los demonios y permisos de usuario necesarios para la gestión de contenedores aislados.

Posteriormente, se clona el repositorio de código fuente en el almacenamiento local de la instancia a través del sistema de control de versiones Git. Con el árbol de archivos presente en el servidor, se procede a la creación manual del archivo de variables de entorno .env en la raíz del proyecto. Este procedimiento inyecta los valores específicos de producción directamente al sistema de archivos local de la VM, dejándolo listo para ser consumido por el proceso de construcción del contenedor.

Construcción, Ejecución y Validación del Contenedor
La etapa final comprende el ciclo de vida del contenedor Docker. Se ejecuta el comando de construcción de la imagen (docker build), el cual lee las instrucciones del Dockerfile raíz, ejecuta los pasos de compilación del frontend, instala los paquetes de dependencias del backend, y empaqueta la configuración personalizada de NGINX junto con el ejecutable principal.

Una vez generada la imagen inmutable, el contenedor es instanciado en modo desacoplado (docker run -d) asociando las variables declaradas en el archivo .env mediante flags de configuración del entorno. Se aplica el mapeo de puertos de red desde el host hacia el contenedor (-p 80:80), lo que redirige el tráfico entrante a la IP pública de la máquina virtual hacia el puerto 80 del servidor NGINX dentro del contenedor. El proceso de despliegue culmina con la fase de prueba funcional, donde se verifica el acceso a través del navegador web, comprobando la carga de la aplicación web y la correcta comunicación bidireccional entre el cliente, el backend y la base de datos MySQL.


