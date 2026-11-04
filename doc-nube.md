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





