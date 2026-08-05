

# 1. Generalidades del Proyecto

## 1.1 Descripción del problema

La administración de un edificio implica la gestión de múltiples procesos que requieren un control constante, como el inventario de activos, el mantenimiento de equipos, la administración de pólizas de seguro, la facturación de cuotas, el seguimiento de la cartera, la planificación presupuestal y la ejecución de proyectos. Cuando estos procesos se realizan de manera manual o mediante herramientas independientes, es frecuente que la información se encuentre dispersa, dificultando su actualización, consulta y seguimiento, lo que puede generar inconsistencias, retrasos en las operaciones y una menor capacidad para tomar decisiones oportunas.

## Solución Propuesta

La solución consiste en implementar un sistema de gestión administrativa que centralice la información y automatice los principales procesos del edificio. La plataforma permitirá registrar, consultar y actualizar los activos, gestionar los mantenimientos y las pólizas de seguro, generar y controlar la facturación y los pagos, administrar el presupuesto anual y realizar el seguimiento de proyectos desde su planificación hasta su finalización. De esta manera, se mejora la organización de la información, se facilita la trazabilidad de las operaciones y se optimiza la eficiencia en la administración del edificio. 

Adicionalmente, si el alcance y el tiempo de desarrollo lo permiten, se buscará implementar funcionalidades complementarias orientadas a la gestión del presupuesto (incluyendo gastos de personal y de la copropiedad), la facturación, la administración de cartera y el registro de ingresos de caja, con el fin de ofrecer una solución más completa para la gestión financiera del edificio.

---

## 1.2 Personas y roles del proyecto

<img width="200" height="250" alt="WhatsApp Image 2026-07-29 at 12 45 44 PM" src="https://github.com/user-attachments/assets/9985d22c-9496-476b-af8c-cf82557e32ee" />

- Alejandro correa 
- Acorream2@eafit.edu.co
- Scrum master y Desarrollador

<img width="200" height="250" alt="1722697785116" src="https://github.com/user-attachments/assets/e3a6f252-3cf6-4c91-9e64-df12d09cc9d0" />

- Simón Martínez Gómez
- smartinezg@eafit.edu.co
- arquitecto,Desarrollador

<img width="200" height="250" alt="image" src="https://github.com/user-attachments/assets/f8116916-a93f-4fc6-8536-a39e1eadabe5" />

- jeronimo gomez alzate
- jgomeza18@eafit.edu.co
- QA,Analista de Requisitos Y Desarrollador

<img width="200" height="250" alt="WhatsApp Image 2026-08-04 at 3 48 01 PM" src="https://github.com/user-attachments/assets/c023af34-cd30-457b-85d1-3c3cfce7221c" />


- Samuel Granados López
- sgranadosl@eafit.edu.co
- Desarrollador

<img width="200" height="250" alt="image" src="https://github.com/user-attachments/assets/cdc99017-7daf-469a-a6b8-144da4d33e24" />

- Pablo José Benítez Trujillo 
- pjbenitezt@eafit.edu.co
- UI/UX y desarrollador

---

## 1.3 Público objetivo y contexto

## Público Objetivo

El producto está diseñado para administradores de propiedades o edificios residenciales que requieren una herramienta para gestionar de manera eficiente las operaciones administrativas y financieras de una copropiedad. Entre sus principales usuarios se encuentran los administradores encargados del control de activos, mantenimientos, seguros, facturación, cartera, presupuestos y proyectos. No obstante, para el desarrollo de este proyecto el alcance se centrará en un único tipo de usuario: el administrador del edificio, quien será el responsable de interactuar con el sistema y ejecutar todas las funcionalidades implementadas. Esta decisión permite enfocar el desarrollo en las necesidades del usuario principal, sin descartar la posibilidad de incorporar otros perfiles de usuario en futuras versiones del sistema.

---

## Contexto

El sistema será desarrollado bajo una arquitectura monolítica, en la que tanto la lógica de negocio como el acceso a datos estarán integrados en una única aplicación. Para la interfaz de usuario se utilizará React, permitiendo una experiencia web dinámica e interactiva para el administrador del edificio. El backend será implementado con Node.js, encargado de procesar las solicitudes, aplicar las reglas de negocio y gestionar la comunicación con la base de datos. Para el almacenamiento de la información se empleará MySQL, una base de datos relacional que permitirá gestionar de forma estructurada e íntegra los datos relacionados con activos, mantenimientos, seguros, facturación, presupuestos y demás módulos del sistema. En cuanto al hardware, la aplicación se ejecutará sobre un servidor capaz de alojar el backend y la base de datos, mientras que el usuario accederá al sistema mediante un computador con un navegador web y conexión a Internet, sin requerir dispositivos o infraestructura especializada.

### Software relacionado

- Node.js, MySQLy React

### Hardware relacionado

- Portátil o Pc de torre (la página corerá en local, sin necesidad de desplegar a internet)

### Diagrama de Contexto

<img width="738" height="387" alt="image" src="https://github.com/user-attachments/assets/7e00a659-e146-43c4-99b7-c07228ac9d66" />

## 1.4 Descripción del proceso de interacción

El sistema está diseñado para ser utilizado por un único tipo de usuario: el **Administrador del edificio**. Este usuario es responsable de gestionar toda la información administrativa y operativa del edificio a través de los diferentes módulos que ofrece la aplicación.

El proceso de interacción inicia cuando el administrador ingresa sus credenciales de acceso en la pantalla de inicio de sesión. Una vez autenticado, el sistema presenta el **Panel General**, donde se muestran indicadores relevantes como la cantidad de activos registrados, el número de pólizas activas, el estado de la cartera y el porcentaje de ejecución presupuestal. Además, se visualizan alertas relacionadas con pólizas próximas a vencer, mantenimientos pendientes o cartera en mora.

Desde el menú lateral, el administrador puede acceder a los módulos de **Inventario**, **Mantenimientos**, **Seguros/Pólizas**, **Facturación**, **Presupuesto** y **Proyectos**. En cada uno de ellos puede registrar, consultar, actualizar y administrar la información correspondiente, de acuerdo con las funcionalidades implementadas en el sistema.

Durante la operación, el sistema almacena toda la información registrada, actualiza los indicadores del **Panel General** y mantiene la trazabilidad de las operaciones realizadas. Finalmente, cuando el administrador concluye sus actividades, puede cerrar sesión de forma segura.

> **Nota:** El sistema cuenta únicamente con un tipo de usuario, el **Administrador del edificio**, quien es el responsable de gestionar toda la información correspondiente a cada edificio mediante los diferentes módulos de la aplicación.
---

## 1.5 Glosario de términos

## Glosario

| Término | Definición |
|----------|------------|
| **Facturación** | Proceso de generación de cobros por cuotas de administración y otros conceptos del edificio. |
| **Cartera** | Registro de las obligaciones de pago pendientes de los propietarios o residentes. |
| **Presupuesto** | Plan financiero que estima los ingresos y gastos del edificio para un período determinado. |
| **Ejecución presupuestal** | Seguimiento de los gastos e ingresos reales frente al presupuesto aprobado. |
| **Sistema CCTV** | Sistema de cámaras de seguridad utilizado para la vigilancia de las instalaciones del edificio. |
| **Motobomba** | Equipo encargado de impulsar el agua dentro de la red hidráulica del edificio. |
| **Activo** | Bien físico del edificio que requiere control y mantenimiento, como ascensores, extintores o cámaras de seguridad. |

---

# 2. Determinación de Necesidades

### 2...1.1 Proceso de levantamiento de requisitos

Para determinar las necesidades del producto se realizó una reunión de levantamiento de requisitos con con con la Product Owner y el equipo del proyecto.
| Campo | Información |
|---|---|
| **Fecha** | Domingo 2 de agosto de 2026 |
| **Participantes** | Product Owner y todos los integrantes del equipo |
| **Rol de la Product Owner** | Administradora de edificios y copropiedades |
| **Objetivo** | Identificar las necesidades administrativas y las funcionalidades principales del sistema |
| **Técnica principal** | Entrevista grupal de levantamiento de requisitos |
| **Técnicas complementarias** | Revisión colaborativa de los procesos y organización de las necesidades por módulos |
| **Resultado** | Documento inicial de requisitos funcionales y no funcionales |

### 2.1.2 Técnica de levantamiento

La técnica principal utilizada fue una **entrevista grupal con la Product Owner**. Esta técnica permitió conocer directamente las necesidades de una persona con experiencia en la administración de edificios y copropiedades.

Durante la reunión se identificaron los procesos que debía apoyar el software y se organizaron las necesidades encontradas de acuerdo con las principales áreas de la administración.

### 2.1.3 Proceso realizado

El equipo registró la información obtenida y posteriormente la consolidó en el documento denominado **“Requisitos Funcionales y No”**.

El levantamiento de requisitos se desarrolló mediante las siguientes actividades: 
1. Presentación del objetivo general del proyecto.
2. Identificación de los principales problemas de la administración de edificios.
3. Revisión de las actividades que realiza una administradora.
4. Identificación de las funcionalidades necesarias para apoyar estas actividades.
5. Organización de las funcionalidades por módulos.
6. Definición inicial de requisitos funcionales y no funcionales.
7. Elaboración del documento de requisitos.
8. Revisión posterior para corregir la redacción, numeración y alcance de los requisitos.

### 2.1.4 Resultados del levantamiento
Como resultado de la reunión se determinó que el sistema deberá:
- Permitir la administración de varios edificios.
- Mantener separada la información de cada edificio o copropiedad.
- Controlar el acceso mediante usuarios, roles y permisos.
- Gestionar activos y su historial.
- Programar y registrar mantenimientos.
- Administrar pólizas, cotizaciones y reclamaciones.
- Generar facturas, cuotas extraordinarias, cobros retroactivos y colillas de pago.
- Registrar pagos y generar recibos de caja.
- Controlar la cartera y calcular intereses de mora.
- Elaborar y controlar el presupuesto de cada edificio.
- Gestionar proyectos y comparar cotizaciones.
- Mantener un registro de las operaciones realizadas por los usuarios.
- Generar reportes para apoyar la toma de decisiones.

### 2.1.5 Evidencias
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/b7e9b016-d48b-434f-8fda-225105e28bed" />

## 2.2 Análisis de la competencia


### Comparación general
| Criterio | Propiedata | Vecindapp | Resia | Solución propuesta |
|---|---|---|---|---|
| Administración de varios edificios | Disponible según el plan | Orientada a empresas administradoras | Disponible en planes superiores | Será una función principal |
| Gestión de activos | No es su enfoque principal | Sí | Incluida dentro de su gestión | Sí | | Mantenimientos preventivos | Información no detallada públicamente | Sí | Sí | Sí |
| Gestión de pólizas y reclamaciones | Información no detallada públicamente | Información no detallada públicamente | Información no detallada públicamente | Sí |
| Facturación y cartera | Sí | Sí | Sí | Sí | | Presupuesto | Reportes administrativos | Funciones administrativas | Sí | Sí |
| Gestión de proyectos | Información no detallada públicamente | Información no detallada públicamente | Gestión de obras y proveedores | Sí |
| Acceso para residentes | Sí | Sí | Sí | No será necesario inicialmente |
| Colillas de pago sin cuenta de residente | No se identificó públicamente | Distribución de cuentas de cobro | Estado de cuenta para residentes registrados | Sí | | Control por usuarios y roles | Sí | Sí | Sí | Sí |


###  Ventaja competitiva de la solución propuesta

 La principal ventaja competitiva será la integración de los procesos internos necesarios para que una empresa o administrador pueda gestionar varios edificios desde una sola plataforma. 
La solución propuesta se diferenciará por: 
- Permitir administrar múltiples edificios. 
- Mantener separada la información de cada copropiedad. 
- No exigir que los residentes creen una cuenta. 
- Generar facturas y colillas de pago para los apartamentos. 
- Relacionar los activos con sus mantenimientos, costos y proveedores. 
- Controlar las pólizas, vencimientos y reclamaciones. 
- Relacionar el presupuesto con los gastos, mantenimientos y proyectos. 
- Comparar cotizaciones antes de contratar proveedores. 
- Mantener trazabilidad de las operaciones realizadas. 
- Concentrar la gestión administrativa en una interfaz sencilla. 


# 3. User Story Mapping y Backlog del Producto

## 3.1 Story Mapping

- Imagen del Story Mapping
<img width="1786" height="600" alt="image" src="https://github.com/user-attachments/assets/aae4d64c-f9da-431d-a353-dc2b64a396aa" />

- Enlace a Miro, Canva o herramienta utilizada
https://miro.com/app/board/uXjVH1BcTVw=/?share_link_id=445427079282

- Fuente de historias de usuario: https://github.com/smartinezg2018/proyecto-2/blob/main/Historias%20de%20usuario.md
---

## 3.2 Product Backlog

https://github.com/smartinezg2018/proyecto-2/blob/main/Backlog_provisional.md

---

## 3.3 Sprint 1 Planning

https://github.com/users/smartinezg2018/projects/5/views/3

---

# 4. Diseño de la Arquitectura
<img width="300" height="600" alt="DiagramaDeContenedores-dark" src="https://github.com/user-attachments/assets/d94887b8-71c2-4453-b4e0-abcff7455990" />


La separación de la arquitectura en capas y componentes de dominio independientes permite que el sistema responda con agilidad a las necesidades de la copropiedad sin comprometer su estabilidad. Al aislar las responsabilidades operativas e inmobiliarias de las operaciones financieras y contables, cualquier incorporación de nuevos módulos —como la gestión de asambleas, solicitudes de mantenimiento o comunicados a residentes— puede realizarse sin alterar la lógica existente. Esta alta cohesión y bajo acoplamiento facilita el mantenimiento continuo del código y permite escalar la plataforma según el crecimiento del condominio.

La inclusión de un middleware de autenticación y validación centralizado actúa como una barrera de control que protege cada petición antes de invocar la lógica de negocio. Este esquema intercepta las solicitudes para verificar la identidad del usuario, garantizar que las credenciales se manejen bajo algoritmos de cifrado seguros y restringir el acceso a las funcionalidades según el rol o perfil asignado. Al concentrar el flujo de entrada en este componente, se simplifica el registro automático de auditoría para rastrear las operaciones de creación, modificación o eliminación realizadas en el sistema.

El uso de una base de datos NoSQL orientada a documentos proporciona la flexibilidad necesaria para modelar la diversidad de datos del dominio inmobiliario. Conceptos como fichas técnicas de activos, programas de mantenimiento, cotizaciones comparativas y pólizas de seguro poseen estructuras heterogéneas que se benefician de un esquema dinámico, evitando consultas complejas sobre múltiples tablas. En la gestión financiera, esta misma ductilidad permite procesar con elegancia la facturación de expensas, cálculos de intereses moratorios únicamente sobre capital vencido, cobros diferidos de retroactivos o cuotas extraordinarias, así como la comparación entre presupuestos aprobados y ejecuciones reales.

Finalmente, la combinación de una interfaz gráfica desarrollada como aplicación de página única (SPA) y un entorno backend asíncrono garantiza una experiencia de usuario ágil y altamente reactiva desde los navegadores web modernos. El procesamiento no bloqueante del servidor gestiona múltiples solicitudes concurrentes con tiempos de respuesta reducidos, mientras que la separación de la capa de presentación asegura que la navegación sea intuitiva y consistente para los administradores del sistema.

## 4.1 Alcance
El enfoque para definir el Producto Mínimo Viable (MVP) de una aplicación local de gestión de edificios consiste en priorizar las operaciones críticas relacionadas con el flujo de caja diario, el mantenimiento esencial y mandejo de inventario y finanzas básico. Las funcionalidades analíticas, comparativas o de automatización avanzada se dejan para versiones posteriores.

## 1. Criterio de Selección del MVP

### Incluido en el MVP


Operaciones básicas necesarias para garantizar:

- El flujo de caja del edificio:
  - Facturación.
  - Cobro.
  - Gestión de cartera.
- La operabilidad física básica:
  - Registro de activos.
  - Gestión de mantenimientos.
  - Control presupuestal básico.

### Fuera del MVP (Fase 2 / Proversión)

Se incluyen funcionalidades como:

- Análisis avanzados.
- Comparativos complejos de cotizaciones.
- Metodologías avanzadas de presupuestación.
- Automatizaciones y seguimiento inteligente.

---

# 2. Alcance Detallado del MVP

Fuente de las HU: https://github.com/smartinezg2018/proyecto-2/blob/main/Historias%20de%20usuario.md

## Módulo 1. Inventario de Activos

### Incluido en el MVP

- Registro, edición y consulta de la ficha técnica del activo.
  - HU-001
  - HU-003
  - HU-005
- Cambio de estado del activo:
  - Operativo.
  - En reparación.
  - Dado de baja.
  - HU-004.

### Fuera del MVP

- Historial estructurado de trazabilidad por modernizaciones complejas.
- Depreciación automática de activos según su vida útil.

---

## Módulo 2. Mantenimientos

### Incluido en el MVP

- Registro de mantenimientos correctivos y realizados con su costo real.
  - HU-006.
- Consulta del historial de intervenciones por activo.
  - HU-009.

### Fuera del MVP

- Motor de programación y calendario recurrente de mantenimientos preventivos.
  - HU-007.
- Cruce automatizado contra presupuestos asignados por rubro específico.
  - HU-008.

---

## Módulo 3. Gestión de Pólizas y Seguros

### Incluido en el MVP

- Registro y consulta de pólizas asociadas al edificio.
  - HU-010.
  - HU-011.
  - HU-012.
- Indicador visual simple de fecha de vencimiento.
  - HU-013.

### Fuera del MVP

- Módulo completo de seguimiento a siniestros y trazabilidad de pagos de indemnizaciones.
  - HU-014.
- Alertas o notificaciones automáticas de vencimiento basadas en eventos del sistema.

---

## Módulo 4. Facturación y Recaudo (Núcleo Crítico del MVP)

### Incluido en el MVP


- Generación de facturas de administración por apartamento.
  - HU-015.
- Registro de pagos y emisión de recibos de caja.
  - HU-016.
  - HU-019.
- Consulta del estado de cartera y saldos pendientes.
  - HU-017.
  - HU-018.
- Cálculo básico de mora utilizando una tasa fija configurable.
  - HU-020.

### Fuera del MVP

- Diferenciación avanzada de métodos de facturación por coeficiente o consumo individual.
- Cálculo dinámico de la tasa máxima legal mediante Web Scraping o API.

---

## Módulo 5. Presupuesto y Ejecución

### Incluido en el MVP

- Registro del presupuesto anual global por categorías.
  - HU-021.
- Registro de egresos reales vinculados a categorías presupuestales.
  - HU-022.

### Fuera del MVP

- Asistente de formulación presupuestal mediante metodologías:
  - Base Cero.
  - Mixta.
- Comparativos gráficos avanzados en tiempo real de desviaciones presupuestales.

---

## Módulo 6. Proyectos

### Incluido en el MVP

- Registro y consulta básica de proyectos aprobados.
  - HU-023.
  - HU-025.
- Registro manual del porcentaje global de avance y cierre del proyecto.
  - HU-024.
  - HU-026.

### Fuera del MVP

- Módulo de análisis y comparación de cotizaciones o propuestas.
  - HU-024.
- Desglose del proyecto por hitos intermedios.
- Diagrama de Gantt para el seguimiento de la ejecución.
---

## 4.2 Dimensiones del sistema y requisitos no funcionales

La aplicación está diseñada como una solución web para la administración de edificios residenciales. Debido a que el sistema será utilizado principalmente por administradores de copropiedades y tendrá un número reducido de usuarios concurrentes, la arquitectura propuesta permite ofrecer un rendimiento adecuado y una experiencia de uso fluida. A continuación, se describen las principales dimensiones técnicas del sistema.

### Tiempo de respuesta esperado

El sistema deberá responder a las operaciones de consulta, registro y actualización en un tiempo inferior a **3 segundos** bajo condiciones normales de operación. Para consultas simples, como la visualización de activos o pólizas, el tiempo esperado será inferior a **1 segundo**.

### Cantidad de usuarios

La aplicación está diseñada para soportar **1 administrador** principalmente ya que solo una persona es la administradora de varios edificios, entonces solo va a tener el ingreso ese administrador.

### Peticiones por segundo

La arquitectura basada en **Node.js** permite atender aproximadamente entre **50 y 100 solicitudes HTTP por segundo** en un entorno local, siendo suficiente para la carga esperada del proyecto y permitiendo futuras ampliaciones.

### Seguridad

El acceso al sistema estará protegido mediante autenticación con usuario y contraseña. El Backend implementará un middleware de autenticación utilizando **JSON Web Token (JWT)** para validar cada solicitud antes de acceder a los recursos del sistema. Además, las contraseñas serán almacenadas utilizando algoritmos de cifrado seguros y el acceso a las funcionalidades estará restringido según los permisos del usuario.

### Accesibilidad

La aplicación será accesible desde cualquier navegador web moderno compatible con los estándares HTML5, CSS3 y JavaScript, como Google Chrome y Mozilla Firefox. La interfaz será responsiva y permitirá una navegación clara e intuitiva.

### Disponibilidad

Al tratarse de una aplicación web local, el sistema estará disponible mientras el servidor de aplicación y la base de datos se encuentren en ejecución. La arquitectura permitirá su despliegue posterior en un servidor dedicado o en servicios de nube para incrementar su disponibilidad.

### Escalabilidad

La arquitectura modular del sistema facilita la incorporación de nuevos módulos sin afectar el funcionamiento de los existentes. Asimismo, la separación entre Frontend, Backend y Base de Datos permite escalar cada componente de forma independiente cuando aumente la demanda del sistema.

### Usabilidad

La interfaz de usuario está diseñada para que el administrador pueda acceder fácilmente a las funcionalidades mediante un menú lateral y un Panel General con indicadores y alertas. La organización de los módulos busca minimizar la curva de aprendizaje y mejorar la eficiencia durante las tareas administrativas.

### Rendimiento

El uso de React como aplicación de página única (SPA), Node.js con procesamiento asíncrono y MySQL como base de datos relacional permite reducir los tiempos de carga y optimizar la ejecución de consultas mediante un esquema estructurado e indexado. Esta combinación tecnológica garantiza un desempeño adecuado para las operaciones habituales de gestión de edificios, asegurando la integridad de las transacciones financieras, y proporciona una base sólida para futuras ampliaciones del sistema.

---

## 4.3 Modelado del dominio

[Diagrama entidad-relacion](https://uml.planttext.com/plantuml/svg/tLnBZzl84RxhLpIKGsnZ1_2ydS5wiRH4UhMUaGGz36mkH8jiQTecsLe-nl7k6DYV422R7v1Z3ZdbjjVv9_jBKlqWrMoIaYOU9nWQzepOLUn7FRwghcxvsoJ5SPg50R8dxZZ0ALwoECIkvOSqeaaQOu-ooBLzkgJmAUdy4RtyZ3_m-cOGjCOnHlf8T_-Ea4zGCHhw_PTVqJXc7ucNCdG4RzkMCvYXe-T7PmT7w1PTCPy437aiyiWwpN30N_SPxv6X9_RuuFaXmeZ_Fd_w-LCVibHEyW8U47g6NgBn6_ZmzTVEcs--WQSWm3S4mUBk_X4HB2XpIRdxBQ8U5g_TtXuSi9-XxV1Y28-Vc7eSNbmfwksje1v-xemxAKq3WleKhs8CyhQZbFhOFvYGG0bRo7UZa6sww7IIzpJYAWjHG2EIVbmJnEBqccc4DVRUunMPfXzXt1YqXgDLG3I6v1hxx0EDLcY9WqIdn2oBV8_54OdH2wtT2t2Ie9yx2Bs2pbU2hSS25gC_E2ySo-bn2ejz4glMu-EJmzDJQBNYc7rGZIVdfwTdV-fyqZec88tqOttFjkESEOxPys7_nEw_W4v0CR__-ijZ_CjTI7W5rxpLlneC1zFPnEeDxlusH3yWgzUpfwD7l3nbWAWhLsaQz4U4FOyah0igjfqZnm7rWvQLANJj_i0Pz0QZBi898ihoXOLmRwS-ka2ZnJimwu4FhZq6rnQaWmFnY_gy7tX7O2RmmhZSqYK829Q8XOkO52JHvbDmbD8ReZab0LcoY9LRIOXfO3G1XFi6sv9urzZrOf9FnSSfIMb8D2hsE63IdsfOFkb2iSRMP6PTsSEPb0i6zqbn2EJzHPFBqZKPdK8oMKXYOnKfYsFYBWBsOsR8p6E4zmTpu0IVU3J4GOCqIekPsDFnQ3YrNbtQOZ4nITOiIl02yEeBwxb6TVKwhZM89fMuvehmEcKkNrQn7arX5VcFttnLgE2PBesjd4eGALtNsXsu7FSRQL9Q-v96cyRIWkRJkJLHVfSb6Ow_lDkLrQ5pho7WV03STwznShtRrx80l8Qv4bYs-D7OdZY3Ix74DOcNCFY-ApIchy_L9uaNq_LMQt7cGy2qeNKvw5jzCVuoY_WRuFsG3kmz3O_vTCNs5d38_2nezaIbSbSJIvR4hY4QPGmxx5Q-j8MfHX5kLIoy6vVBfXX-PyUSgIJDVIUHBxyKShW0Ac5dFn4q8cp3-DQyFvYD9WDBWaRcKq1RYlSsXgPP5LFQ3Va25CpOn43ak1eDYKnTQnlB8mZA3OQ4ZIGkXW01iuIFmF4kOL696cNaXccKJsr8xOvaQjUR3TwEfct9v8wGvQKKb0M9c_FSwJidvSHjDXYFNBbcOSyyCl441rxvNw7iU39wQzlzqKH2ISnk2F5Xr_28iegD_Eufkjs-hYcacQaGMZFBFMDGW-80lXQce7VaqjZ_CQC9rNBb3PIOH2qTzPcNoSpBO-4wnet2_mxsOHoEBtKpleQjottDU9UGTm9tBImB_NauN513Ej1c9e5A9WfwwsW2UCriGQoo99uMeF6nGEChQpYpXuEh0S_OMmFAn-YAApcY8T-8IMnsd5Vsgp8sbnOlp3hKNtimmzu3FPesBF2gg93v65KsBGIwoKotRyIL9Gu2R7f8bXXDM02nI4fsW8_74i0Ee02Y29eEBf88c_p082m1wZC2MQanBgppBy3awYwkWWCMoH90s5fMV750ODC8F3HAJQpgZMQ3FriyUNQholLOwd85xwtNaZLybde5k1YYkA6hN135Qd7WuSWpGWMElMjkNrbiXDC4mgdGbpIF1MC1mQr95qy4G4tjr_D9Uv3f14t9Aeib946oQDRvngDBC62Pg35U0ljoXImzGy49dnNuSOphK6YliaaUGjSnc7W53nRWj3327i1oFu-N0jDJ4oatCpbHhTktgWr0th1HrS16Mcc1CaAQ3vcaDipUsQc_Gl0ct5PrL8j7zT1Z52vxbzQLa8CgN7e1H2mHWVQLmAxrLSD2KvYhioXfbsfUbLX58v-4aLPjhakIatr5e5iY7z6qGqqwds-CBK3vKu7o3aXjlZdi0NbQytvhJdjEaSEFD3P7FM04EFEPJ4iFdQDo3532aFLG-U83Gicscli6R_W6oNIZfXoLXB33B6UXad33yKJbqXenoHOfIokf8UNRCfAGn0qbZEd4kXSI7FZCNPF8t--u1O7Sbp041paNGzQsgDbdoo3fUXdJ8euQNxOcJQddi6UFPoDNLvyw_jy_52XzDskc4VZgKanJO-N8QRrM0HEl7Z9MxMLW5K2lctu8WpLgq4Y5XIr0He9lZ6wCuwdBGK_YTB5yl0xSUuc0CszPsIuDgYB4Eg1UDHYfaeuWbhTsPi0Pl1gvFUjxAuyqTF5GAyXTW4K9RDPAnGyzPsnq_gegJKTn1gy5slDjscZZAakwahx_0CRuLJ5Fy5XS1oaUNjDK73F3nYt7dj8sQfCJkU1sFj6LqOBGUoOlsKpiwNmyjwUpriJRCpG6PMRh36A0k53HS-pAHckpR5KMBzvuG2pKSkeyajGcg2HMJbIEDq27QOc3e4emT5SOvcgISlpGWbiTVl1J-a7VSZTIiDJvBs0tzVVtG4riUvV69SZKrCJvXQhgEKDfQvcFLaNEDOizM1v-Hq1iNap2FEtGjpYY5r4tg-b1nX2Vyfi6b5-xQ8Gm-tkxDvTHn1JWfYYtFnWBaTyZLXPPnSu4G4juYgrC-IqMSnEjEQXKX6eAqGBaErV8D_h1xhMex7rUt4WLvQLJvxYAUdB9-KcWlBxwW2Mc6gzcm6UUe9I1Gy9LGowqfVQKLvzhQkCU9N5CzFR_SZyWAzbrsm--WA3QfuP3-8ONSzLrjcq9KL57Akc7LvAuZku1nbAX_xzIDI2JJ-jE4EvVmqReNPPiZftTWh5nGsEzjM0BLfQXLC43Il1UXvI6GLIAek84fI4QiKL2uXjSUnnpmu_aFLudhLIb93h__Q-FyI_CV69V2a-mfmAYnLtPHxoWuigKkbgltr2zG5rmbvIIY7GxEg7WpQzB0YTE6EYxsz5lXTRnwNGV-ktaTnOLitQH3RZLuAgXbWKoibN4hHERV9ixQPmjuvUqVWAcyWs-Ebvu2Ad8CabKFyD2RBpdug9qjoBE2gysMRFVpKKo8IQnyQlsQ72jnC1odYrpgwCskPMd4emkZMuuriRSL_IhLXN6Ogy1PbtSYAfm9Td6-CezwHTWW94_ShC9kgRT6OovJRNFe8uVyOBAkYtV0X5Ay-Y2r5XAXLD5yswdJ57inGq4WVsfGA1AdpeJ407EIVkCvQH5wACEwbKyZp5NlsehSMWeu6MmJJ8XfS85say1BY2UGGvPZLNQIJEtF4ZSxtwh35rcWirE1emyJpSPzMDRZdo0UqG2bKxHcBM9uYN_Gfsv7eC9e9a5cSTFgLiPK4zRPDBviIEtAyZLwXDKZGcsXuIRIjvK65zHgEhw95a5BE61hwOlSG2pBJ7RCF2ZKsxclA58WTKH3hT5SNPIcOhEKi1vtiNjRNw2ibbmQGB0e9zFI5U7nwoDWVoiJTYibVKveWOuAhA-3QMmCLdy5keDPU3DsnIBVkTo4-pRPW7dhR80LUNK5LOqQb5IbDfs9MOvKv6OcJsfWXC78lZ4-p7teGM3jXK8222eZsAwkkRdFxSlqVJkN-621KnyXbsji5g8dBUSZ9x1lqlnbNvnaullLv-CtpnLLFMj_vob-DP_JfthLFdzVqLJSxn5ymWsqIZCl6kMe2U75yEyR_MV0joYAqdRC0qlhfvgtG1avjray1FwECp9Ho_oBqYH11xFqTq_rp271FaaG0lilG_OIh7cNqBZ7z_naWQ2P0O4fwxIG5u4Qk7Ae4IK6peWHYdCJkTR-9c5mNy0)
---

## 4.4 Descripción de los componentes

### 1. Cliente y Navegador

* **Nombre:** Dispositivo Local / Navegador Web (Chrome/Firefox)
* **Función:** Es el punto de entrada del usuario final. Ejecuta el entorno donde interactúa el usuario y gestiona el envío de solicitudes (*HTTP Requests*) hacia la aplicación web, así como la recepción e interpretación de las respuestas (*HTTP Responses*).
* **Tecnología utilizada:** Navegador web (Google Chrome, Mozilla Firefox, etc.) en el dispositivo local (`localhost`).

---

### 2. Frontend (Capa de Interfaz de Usuario)

* **Nombre:** React.js
* **Función:** Encargado de renderizar los elementos visuales (*UI Components*) y gestionar el estado local de la interfaz (*State Management*). Envía y recibe datos en formato JSON mediante peticiones HTTP asíncronas hacia el servidor de Backend.
* **Tecnología utilizada:** React.js (desplegado localmente en el puerto `localhost:3000`).

---

### 3. Backend (Capa de Lógica y API)

* **Nombre:** Node.js + Express
* **Función:** Servidor web que define los puntos de acceso (*REST API Endpoints*) y las rutas de la aplicación (como `/api/items` y `/api/users`). Recibe las peticiones JSON del Frontend, ejecuta la lógica de negocio y realiza las operaciones necesarias sobre la base de datos.
* **Tecnología utilizada:** Node.js, Express.js (desplegado localmente en el puerto `localhost:5000`).

---

### 4. Base de Datos (Capa de Persistencia)

* **Nombre:** MySQL Server
* **Función:** Sistema de almacenamiento persistente encargado de guardar y recuperar los datos del sistema organizados en tablas y relaciones (*Tables, Rows*). Atiende las peticiones de lectura y escritura (*CRUD Operations* y consultas SQL) enviadas por el Backend, garantizando la integridad transaccional (propiedades ACID).
* **Tecnología utilizada:** MySQL (Base de datos Relacional, ejecutada en `localhost:3306`).
---

## 4.5 Diagrama de componentes

Agregar un diagrama que muestre la arquitectura completa del sistema.
<img width="750" height="1000" alt="DiagramaDeComponentesBackend-dark" src="https://github.com/user-attachments/assets/5a487e95-3ad7-46c1-9803-b0f6bd0c96ed" />


Además justificar por qué esa arquitectura cumple los requisitos del proyecto.

---

# 5. Diseño de Interfaces

## 5.1 Prototipo

Agregar:

- Enlace al prototipo interactivo (Figma u otra herramienta)
https://www.figma.com/make/f7Qxa2M3mtGJ9NjYhm5J3P/Frontend-Development?t=DPBUSn8jnUS2qCUJ-1

- Capturas de las principales pantallas
<img width="2088" height="600" alt="image" src="https://github.com/user-attachments/assets/936de28a-1f80-4394-89c0-9e86cc4f2828" />
<img width="2091" height="600" alt="image" src="https://github.com/user-attachments/assets/888331d3-e480-4e69-a82c-b9e4b3242df3" />
<img width="2083" height="600" alt="image" src="https://github.com/user-attachments/assets/6d710814-5a79-43e8-b189-3391cb523dde" />
<img width="2077" height="600" alt="image" src="https://github.com/user-attachments/assets/31fa7aff-bb6b-4817-966e-0dc508af3ec3" />
<img width="2087" height="600" alt="image" src="https://github.com/user-attachments/assets/1d0bb0ac-c4a3-49dd-8b60-9c59f3082bd8" />
<img width="2092" height="600" alt="image" src="https://github.com/user-attachments/assets/83fa940e-8637-486b-b952-ea9df05eefe8" />
<img width="2091" height="600" alt="image" src="https://github.com/user-attachments/assets/4f18a862-2214-4247-ae34-57eefe621b54" />

---

## 5.2 Prueba del prototipo

## Casos de prueba realizados

| N.º | Caso de prueba | Resultado |
|:---:|----------------|-----------|
| 1 | Flecha para el despliegue de edificios. | No funciona correctamente. |
| 2 | Botón de búsqueda. | No realiza ninguna acción. |
| 3 | Navegación desde el Panel de Control. | Los indicadores no redirigen a ningún submenú. |
| 4 | Consulta de presupuestos. | No existe un filtro para seleccionar un mes o un rango de meses. |
| 5 | Visualización del presupuesto. | Solo se muestra una gráfica; se requiere comparar presupuesto y ejecución real, mostrando los valores en miles. |
| 6 | Consulta de facturación. | Solo se visualiza el valor recaudado; no se muestra el valor facturado durante el mes. |

---

## Comentarios del usuario

| N.º | Comentario |
|:---:|------------|
| 1 | El sistema debe desplegar la lista de edificios registrados. Si únicamente existe un edificio, este deberá mostrarse automáticamente. |
| 2 | El botón de búsqueda debe encontrarse habilitado y operativo. |
| 3 | Los indicadores del Panel de Control deben permitir acceder al detalle de la información mediante un submenú. |

---

## Cambios sugeridos

| N.º | Cambio |
|:---:|--------|
| 1 | Mostrar automáticamente la lista de edificios registrados, incluso cuando exista un único edificio. |
| 2 | Habilitar el botón de búsqueda. |
| 3 | Implementar la navegación desde el Panel de Control hacia los submenús correspondientes. |
| 4 | Incorporar un filtro para consultar el presupuesto por mes o por rango de meses. |
| 5 | Mostrar dos barras comparativas: una para el presupuesto aprobado y otra para la ejecución real, presentando los valores en miles. |
| 6 | Permitir consultar el valor facturado, el valor recaudado y el saldo vencido correspondiente al período seleccionado. |

---

## Aprobación del diseño

| N.º | Estado |
|:---:|--------|
| 1 | Se aprueba la propuesta, pero es necesario habilitar el despliegue de edificios. |
| 2 | Se aprueba la propuesta, pero es necesario habilitar el botón de búsqueda. |
| 3 | Se aprueba la propuesta, pero es necesario implementar la navegación hacia los submenús desde el Panel de Control. |

---

# 6. Repositorios

Agregar los enlaces de:

- Repositorio principal
https://github.com/smartinezg2018/proyecto-2
- Wiki
https://github.com/smartinezg2018/proyecto-2/wiki
- Organización (si existe)

---

# 7. Acuerdos con el Cliente

Documentar:

- Reuniones realizadas
- Decisiones tomadas
- Requerimientos aprobados
- Cambios solicitados

Adjuntar evidencias cuando sea posible.

---

# 8. Evidencias de las Ceremonias

Incluir las evidencias de las ceremonias Scrum:

- Sprint Planning
- Daily Meetings
- Sprint Review
- Sprint Retrospective

Adjuntar:

- Actas
- Fotografías
- Grabaciones
- Capturas de pantalla

---

# 9. Sustentación

La presentación debe incluir:

## Problemática

- Explicar el problema.
- Presentar cifras o estadísticas que lo sustenten.

---

## Solución

- Explicar la propuesta.
- Mostrar cómo resuelve la problemática.

---

## Arquitectura
- Explicar la arquitectura elegida.
- Justificar el diseño.

---

## Tecnologías

Enumerar las tecnologías que utilizará el proyecto.

Ejemplo:

- Lenguaje de programación
- Framework
- Base de datos
- Librerías
- Servicios externos

---

## Funcionalidades

Presentar las funcionalidades principales del sistema.

---

## Competencia

Mostrar las aplicaciones similares y explicar la ventaja competitiva del proyecto.

---

## Product Backlog

Presentar el backlog y las historias de usuario principales.

---

## Prototipo

Mostrar el prototipo interactivo y explicar el flujo de navegación.

---

## Pitch Final

Realizar una presentación breve y clara del proyecto, destacando:

- Problema
- Solución
- Beneficios
- Valor agregado