[Devolverse al Sprint Backlog](Sprint-Backlog)

***
# Caso de Negocio

## Descripción del Negocio

El negocio consiste en el desarrollo de una plataforma web para la gestión administrativa y financiera de edificios residenciales y copropiedades. El sistema busca centralizar en una única aplicación los principales procesos que actualmente pueden ser gestionados mediante herramientas independientes, registros manuales o diferentes fuentes de información.

La plataforma permitirá al administrador del edificio gestionar información relacionada con el inventario de activos, mantenimientos, pólizas de seguro, facturación, cartera, presupuesto y proyectos. Mediante la centralización de estos procesos, se busca reducir la dispersión de información, facilitar su consulta y actualización, mejorar la trazabilidad de las operaciones y proporcionar información que facilite la toma de decisiones administrativas.

El modelo inicial contempla un único tipo de usuario: el administrador del edificio. Este usuario tendrá acceso a los diferentes módulos del sistema y será responsable de registrar, consultar y actualizar la información de la copropiedad.

## Misión y Visión

### Misión

Proporcionar una herramienta tecnológica centralizada que facilite la gestión administrativa y financiera de edificios residenciales, permitiendo a los administradores organizar, consultar y controlar de manera eficiente la información relacionada con los activos, mantenimientos, seguros, facturación, presupuestos y proyectos.

### Visión

Convertirse en una solución integral de gestión para administradores de edificios y copropiedades, evolucionando progresivamente hacia una plataforma que permita automatizar una mayor cantidad de procesos administrativos y financieros, incorporar nuevos perfiles de usuario y ofrecer información útil para la toma de decisiones.

---

# Análisis del Mercado

## Investigación del Mercado

El mercado objetivo está relacionado con la administración de edificios residenciales y copropiedades, un contexto en el que los administradores deben gestionar simultáneamente diferentes procesos operativos, administrativos y financieros.

La gestión de estos procesos puede realizarse mediante herramientas independientes, hojas de cálculo, documentos y sistemas especializados para determinadas actividades. Esta fragmentación puede generar dificultades para mantener la información actualizada, realizar consultas, hacer seguimiento a actividades pendientes y obtener una visión general del estado administrativo y financiero de la copropiedad.

A partir de esta necesidad se identifica una oportunidad para una plataforma que centralice diferentes procesos dentro de un mismo sistema. Una solución de este tipo puede facilitar el acceso a la información y reducir la dependencia de múltiples herramientas para realizar actividades relacionadas entre sí.

El producto propuesto se plantea inicialmente como una solución enfocada en el administrador del edificio, priorizando las funcionalidades necesarias para la gestión de activos, mantenimientos, seguros, facturación, presupuesto y proyectos. En versiones posteriores, el sistema podría ampliar su alcance mediante nuevos perfiles de usuario y funcionalidades financieras o administrativas adicionales.

## Segmentación del Mercado

El mercado puede segmentarse principalmente de acuerdo con el tipo de organización que administra la propiedad y con el nivel de complejidad de sus procesos administrativos.

El segmento principal está compuesto por **edificios residenciales y copropiedades** que requieren administrar activos, mantenimientos, pólizas, presupuestos y procesos financieros de manera organizada. Dentro de este segmento se encuentran edificios que pueden ser administrados directamente por un administrador o por empresas encargadas de la administración de propiedades.

También puede considerarse el tamaño y nivel de complejidad de la copropiedad como criterio de segmentación. Los edificios con una mayor cantidad de activos, mantenimientos, contratos, pólizas y operaciones financieras presentan una mayor necesidad de centralizar y controlar su información.

Inicialmente, el producto se enfocará en copropiedades que requieran una herramienta web centralizada para mejorar la organización y trazabilidad de sus procesos administrativos, dejando para futuras etapas segmentos con necesidades más especializadas o requerimientos de múltiples perfiles de usuario.

## Clientes Objetivos

El cliente objetivo principal es el **administrador de un edificio residencial o copropiedad**, quien necesita gestionar diferentes procesos administrativos y financieros desde una única plataforma.

El usuario objetivo busca principalmente mantener organizada la información del edificio, realizar seguimiento a las actividades pendientes, consultar rápidamente el estado de los procesos y disponer de información consolidada para apoyar la toma de decisiones.

Como mercado potencial secundario se encuentran las **empresas de administración de propiedades**, que podrían utilizar una evolución del sistema para gestionar múltiples edificios desde una misma plataforma. Sin embargo, este escenario se considera una posibilidad de expansión futura, ya que el alcance inicial del proyecto contempla la gestión de un edificio mediante un único tipo de usuario.

---

# Producto o Servicio

## Descripción del Producto o Servicio

El producto es una **plataforma web de gestión administrativa para edificios y copropiedades**, desarrollada bajo una arquitectura monolítica y compuesta por una interfaz web, un backend y una base de datos relacional.

La interfaz será desarrollada con React, proporcionando al administrador una experiencia web dinámica para interactuar con los diferentes módulos. El backend será implementado con Node.js y será responsable de procesar las solicitudes, ejecutar las reglas de negocio y comunicarse con la base de datos MySQL.

La plataforma contará con un Panel General desde el cual el administrador podrá consultar indicadores relevantes sobre el estado de la copropiedad. Entre estos indicadores se encuentran la cantidad de activos registrados, pólizas activas, estado de la cartera y porcentaje de ejecución presupuestal. También se podrán presentar alertas relacionadas con pólizas próximas a vencer, mantenimientos pendientes y cartera en mora.

El sistema estará organizado en diferentes módulos, entre ellos **Inventario, Mantenimientos, Seguros/Pólizas, Facturación, Presupuesto y Proyectos**. Cada módulo permitirá gestionar la información correspondiente de acuerdo con las funcionalidades definidas para el alcance del proyecto.

En términos generales, el producto busca funcionar como un punto central de información para la administración del edificio, permitiendo registrar, consultar y actualizar los datos necesarios para realizar el seguimiento de sus principales procesos.

## Propuesta de Valor

La propuesta de valor del sistema consiste en **centralizar la gestión administrativa y financiera de una copropiedad en una única plataforma**, reduciendo la dispersión de información y facilitando el seguimiento de los diferentes procesos del edificio.

A diferencia de una gestión basada en múltiples herramientas independientes, el sistema permitirá relacionar y consultar información de diferentes áreas desde un mismo entorno. El administrador podrá acceder a los datos de activos, mantenimientos, pólizas, facturación, presupuesto y proyectos sin necesidad de gestionar cada proceso en sistemas separados.

Otro elemento de valor es la **trazabilidad de la información**. Las operaciones realizadas sobre los diferentes módulos quedarán registradas dentro del sistema, facilitando el seguimiento de los procesos y la actualización de la información.

El **Panel General** también aporta valor al proporcionar una visión consolidada del estado de la copropiedad mediante indicadores y alertas. Esto permite que el administrador identifique situaciones que requieren atención, como mantenimientos pendientes, pólizas próximas a vencer o problemas relacionados con la cartera.

En conjunto, la solución busca mejorar la **organización, disponibilidad y control de la información**, reducir la dependencia de procesos manuales y facilitar la toma de decisiones administrativas mediante información centralizada y actualizada.


***

 Registro de Pruebas Funcionales

Se evaluaron las 16 historias terminadas del Sprint 1. Los **criterios de aceptación** establecen lo que debe cumplir cada historia. Los **casos de prueba** indican cómo se verificó cada criterio.

## 1. Casos de Pruebas

| Historia                                                                                   | Criterios de aceptación                                                                                                                                                                                                                                            | Casos de prueba asociados                                                                                                                                                                                                                                                                                                                       |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [HU-001](https://github.com/smartinezg2018/proyecto-2/issues/4) Registrar edificio         | **SR-001.1:** Dado un administrador, cuando registra un edificio, entonces puede guardar nombre, NIT, dirección y contacto.<br>**SR-001.2:** Dado un registro, cuando faltan datos obligatorios o el NIT ya existe, entonces el sistema no lo guarda.              | **CP-001-01:** Registrar un edificio con datos válidos; debe quedar guardado.<br>**CP-001-02:** Omitir cada campo obligatorio; debe rechazarse.<br>**CP-001-03:** Repetir un NIT; debe rechazarse.                                                                                                                                              |
| [HU-002](https://github.com/smartinezg2018/proyecto-2/issues/5) Consultar edificios        | **SR-002.1:** Dado un usuario, cuando consulta edificios, entonces solo ve los que tiene asignados.<br>**SR-002.2:** Dado un edificio disponible, cuando lo selecciona, entonces puede consultar su detalle.                                                       | **CP-002-01:** Consultar como usuario limitado; solo deben aparecer sus edificios.<br>**CP-002-02:** Abrir un edificio asignado; debe mostrar sus datos.                                                                                                                                                                                        |
| [HU-003](https://github.com/smartinezg2018/proyecto-2/issues/6) Actualizar edificio        | **SR-003.1:** Dado un edificio, cuando se modifican datos autorizados y válidos, entonces se guardan.<br>**SR-003.2:** Dada una modificación, cuando se guarda, entonces se registra fecha y usuario.                                                              | **CP-003-01:** Cambiar la dirección; debe persistir y aparecer en auditoría.<br>**CP-003-02:** Vaciar un campo obligatorio; debe rechazarse y conservar el valor anterior.                                                                                                                                                                      |
| [HU-004](https://github.com/smartinezg2018/proyecto-2/issues/7) Crear perfiles             | **SR-004.1:** Dado un perfil nuevo, cuando se registra, entonces conserva nombre y descripción.<br>**SR-004.2:** Dado un perfil, cuando se seleccionan permisos, entonces quedan asociados.                                                                        | **CP-004-01:** Crear perfil con permisos; debe conservar todos los datos.<br>**CP-004-02:** Crear perfil sin nombre; debe rechazarse.                                                                                                                                                                                                           |
| [HU-005](https://github.com/smartinezg2018/proyecto-2/issues/8) Registrar usuarios         | **SR-005.1:** Dado un usuario nuevo, cuando se registra, entonces conserva identificación, nombre, correo válido y estado.<br>**SR-005.2:** Dado un correo o identificación existente, cuando se intenta reutilizar, entonces se rechaza.                          | **CP-005-01:** Registrar usuario válido; debe aparecer en el listado.<br>**CP-005-02:** Repetir su correo, incluso en mayúsculas; debe rechazarse.<br>**CP-005-03:** Omitir identificación, nombre o correo; debe rechazarse.<br>**CP-005-04:** Usar `correo-sin-formato`; debe rechazarse con 400. **Falló: respondió 201 y creó el usuario.** |
| [HU-006](https://github.com/smartinezg2018/proyecto-2/issues/9) Asignar roles y permisos   | **SR-006.1:** Dado un usuario, cuando se le asignan perfiles, entonces quedan asociados.<br>**SR-006.2:** Dado un usuario sin permiso, cuando intenta una operación restringida, entonces se deniega.                                                              | **CP-006-01:** Asignar y consultar perfiles; deben persistir sin duplicarse.<br>**CP-006-02:** Crear un usuario con sesión sin permiso; debe responder 403.                                                                                                                                                                                     |
| [HU-007](https://github.com/smartinezg2018/proyecto-2/issues/10) Asignar edificios         | **SR-007.1:** Dado un usuario, cuando se le asignan edificios, entonces puede consultarlos.<br>**SR-007.2:** Dado un edificio no asignado, cuando intenta consultarlo o modificarlo, entonces se deniega el acceso.                                                | **CP-007-01:** Asignar dos edificios y consultarlos como ese usuario; ambos deben aparecer.<br>**CP-007-02:** Consultar y modificar un edificio no asignado; ambas operaciones deben responder 403.                                                                                                                                             |
| [HU-008](https://github.com/smartinezg2018/proyecto-2/issues/11) Iniciar sesión            | **SR-008.1:** Dado un usuario activo, cuando presenta credenciales válidas, entonces puede iniciar sesión; si son inválidas o está inactivo, se rechaza.<br>**SR-008.2:** Dada una sesión, cuando se crea o se cierra, entonces su estado se aplica correctamente. | **CP-008-01:** Iniciar con credenciales válidas y consultar `/auth/me`; debe conservar la sesión.<br>**CP-008-02:** Usar contraseña o correo incorrectos; debe responder 401.<br>**CP-008-03:** Ingresar como usuario inactivo; debe responder 403.<br>**CP-008-04:** Cerrar sesión y reutilizarla; `/auth/me` debe responder 401.              |
| [HU-009](https://github.com/smartinezg2018/proyecto-2/issues/12) Consultar auditoría       | **SR-009.1:** Dada una operación, cuando se audita, entonces se identifica usuario, fecha, acción, entidad y edificio.<br>**SR-009.2:** Dados varios registros, cuando se filtran, entonces solo aparecen las coincidencias.                                       | **CP-009-01:** Actualizar un edificio y consultar su auditoría; debe contener todos los campos.<br>**CP-009-02:** Filtrar por entidad, edificio y módulo; todos los resultados deben coincidir.                                                                                                                                                 |
| [HU-010](https://github.com/smartinezg2018/proyecto-2/issues/13) Registrar inmueble        | **SR-010.1:** Dado un edificio, cuando se registra un inmueble válido, entonces conserva número, torre, tipo, coeficiente y estado.<br>**SR-010.2:** Dado un número y torre existentes en el edificio, cuando se repiten, entonces se rechaza el duplicado.        | **CP-010-01:** Registrar inmueble válido; debe quedar asociado al edificio.<br>**CP-010-02:** Repetir número y torre; debe responder 409.<br>**CP-010-03:** Probar coeficientes fuera y dentro de 0–100; debe aplicar el rango.                                                                                                                 |
| [HU-011](https://github.com/smartinezg2018/proyecto-2/issues/14) Registrar responsable     | **SR-011.1:** Dado un responsable, cuando se registra, entonces conserva identificación, nombre y contacto.<br>**SR-011.2:** Dadas una o varias unidades, cuando se asocia el responsable, entonces no se generan credenciales.                                    | **CP-011-01:** Asociar una persona a dos unidades; debe aparecer en ambas y no como usuario.<br>**CP-011-02:** Omitir identificación, nombre o unidades; debe rechazarse.                                                                                                                                                                       |
| [HU-012](https://github.com/smartinezg2018/proyecto-2/issues/17) Registrar activo          | **SR-012.1:** Dado un activo nuevo, cuando se registra, entonces conserva código, nombre, descripción, tipo, estado y una fecha válida.<br>**SR-012.2:** Dado un activo, cuando se registra, entonces debe estar asociado a un edificio.                           | **CP-012-01:** Registrar un activo válido; debe quedar asociado y persistido.<br>**CP-012-02:** Omitir edificio, código o nombre; debe rechazarse.<br>**CP-012-03:** Usar la fecha imposible `2026-02-31`; debe rechazarse con 400. **Falló: respondió 500.**                                                                                   |
| [HU-013](https://github.com/smartinezg2018/proyecto-2/issues/18) Consultar activos         | **SR-013.1:** Dado un edificio seleccionado, cuando se consulta el inventario, entonces solo aparecen sus activos.<br>**SR-013.2:** Dado el listado, cuando se muestran activos, entonces presenta código, nombre, tipo, estado y ubicación.                       | **CP-013-01:** Consultar dos edificios con activos diferentes; no deben mezclarse y deben mostrar los campos requeridos.<br>**CP-013-02:** Consultar un edificio sin activos; debe devolver un listado vacío.                                                                                                                                   |
| [HU-014](https://github.com/smartinezg2018/proyecto-2/issues/19) Actualizar activo         | **SR-014.1:** Dado un activo, cuando se modifican campos autorizados y válidos, entonces se guardan.<br>**SR-014.2:** Dada una modificación, cuando se guarda, entonces registra usuario, fecha y valores cambiados.                                               | **CP-014-01:** Cambiar nombre y ubicación; deben persistir y aparecer en el historial.<br>**CP-014-02:** Guardar sin nombre; debe rechazarse y conservar los valores anteriores.                                                                                                                                                                |
| [HU-015](https://github.com/smartinezg2018/proyecto-2/issues/20) Cambiar estado del activo | **SR-015.1:** Dado un activo, cuando cambia de estado, entonces acepta los estados definidos.<br>**SR-015.2:** Dado un cambio de estado, cuando se guarda, entonces registra fecha, usuario y motivo.                                                              | **CP-015-01:** Cambiar a mantenimiento con motivo; debe guardar el cambio y su historial.<br>**CP-015-02:** Cambiar sin motivo; debe rechazarse y conservar el estado anterior.                                                                                                                                                                 |
| [HU-016](https://github.com/smartinezg2018/proyecto-2/issues/21) Consultar historial       | **SR-016.1:** Dado un activo modificado, cuando se consulta su historial, entonces conserva los cambios de información y estado.<br>**SR-016.2:** Dado el historial, cuando se muestra, entonces aparece ordenado con usuario y fecha.                             | **CP-016-01:** Consultar un activo con varios cambios; deben aparecer en orden cronológico con usuario y fecha.                                                                                                                                                                                                                                 |

## 2. Ejecución de Pruebas y Reporte de Errores

El 13 de septiembre de 2026 se ejecutaron 38 casos sobre la API y una base MySQL aislada, usando el commit `4b3756a`.

| Resultado                       | Cantidad |
| ------------------------------- | -------: |
| Casos ejecutados                |       38 |
| Casos aprobados                 |       36 |
| Casos fallidos                  |        2 |
| Defectos encontrados            |        2 |
| Issues de bug creadas en GitHub |        0 |

Pasaron 36 casos y fallaron dos validaciones: formato del correo de usuario y fecha real de adquisición del activo. También pasaron las migraciones, los datos semilla, ESLint y la compilación del frontend. El detalle está en [Resultados_ejecucion_Sprint_1.md](Resultados_ejecucion_Sprint_1.md).

La ejecución validó reglas y persistencia de la API. Para completar la evidencia manual de la guía faltan las capturas de los recorridos en el navegador, las cuales se deben agregar al [registro de ejecución](Registro_ejecucion_Sprint_1.csv).

Si una prueba falla posteriormente, se debe crear un bug con: versión, pasos, datos usados, resultado esperado, resultado obtenido, evidencia y severidad.

## 3. Conexión HU–CP–Errores

La relación entre los elementos es:

`Historia de usuario → Criterio de aceptación (SR) → Caso de prueba (CP) → Ejecución y evidencia → Bug, si falla`

Ejemplo aprobado: `HU-001 → SR-001.2 → CP-001-03 → Aprobado`.

Ejemplo fallido encontrado: `HU-012 → SR-012.1 → CP-012-03 → Fallido → bug pendiente → reejecución después de corregir`.

# Calidad de Software
# Decisiones de Calidad de Software y Estándares de Código

Este documento establece las decisiones técnicas, los estándares de nombramiento, las herramientas de análisis estático y la estrategia de integración continua basadas en **Trunk-Based Development** para proyectos desarrollados en **JavaScript**.

---

## 1. Estrategia de Ramificación: Trunk-Based Development

Se adopta **Trunk-Based Development (TBD)** como la estrategia de control de versiones para maximizar la velocidad de entrega y asegurar una integración continua real.

- **Rama Principal (Trunk / main):** Es la única rama de integración a largo plazo. Todo código funcional y validado reside aquí.
- **Ramas de Corta Duración (Short-lived Branches):** Se crean ramas efímeras directamente desde `main` para tareas específicas (ej. `feature/login-form` o `fix/data-validation`). Su tiempo de vida no debe superar las 24 a 48 horas.
- **Revisión de Pares (Code Review):** Se implementa mediante Pull Requests (PRs) de tamaño reducido que se fusionan rápidamente tras una aprobación y un pipeline en verde.
- **Feature Flags:** Se emplean banderas de características para ocultar funcionalidades en desarrollo dentro de `main`, evitando ramas de características de larga duración.

---

## 2. Estándares de Nombramiento en JavaScript

Los estándares adoptados se basan en la **Airbnb JavaScript Style Guide**, ampliamente reconocida y validada por la comunidad de desarrollo en JavaScript y Node.js.


<table>
<thead>
<tr>
<th>Elemento</th>
<th>Convención</th>
<th>Ejemplo</th>
<th>Referencia</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Variables y Constantes Primitivas</strong></td>
<td><code>camelCase</code> (Variables) / <code>UPPER_SNAKE_CASE</code> (Constantes globales)</td>
<td><code>let userCounter = 0;</code><br><code>const MAX_RETRIES = 3;</code></td>
<td>https://google.github.io/styleguide/jsguide.html#naming-local-variable-names</td>
</tr>
<tr>
<td><strong>Funciones y Métodos</strong></td>
<td><code>camelCase</code> (preferiblemente verbos descriptivos)</td>
<td><code>function calculateTotal(price, tax) { ... }</code></td>
<td>https://google.github.io/styleguide/jsguide.html#features-functions-top-level-functions</td>
</tr>
<tr>
<td><strong>Clases y Constructores</strong></td>
<td><code>UpperCamelCase</code></td>
<td><code>class ShoppingCart { ... }</code></td>
<td>https://google.github.io/styleguide/jsguide.html#naming-class-names</td>
</tr>
<tr>
<td><strong>Atributos y Propiedades de Clases</strong></td>
<td><code>camelCase</code> (pueden usar sufijo <code></code> para indicar privacidad interna)</td>
<td><code>this.userName = 'Ana';</code><br><code>this.cache = new Map();</code></td>
<td>https://google.github.io/styleguide/jsguide.html#naming-method-names</td>
</tr>
<tr>
<td><strong>Archivos de Clases o Componentes</strong></td>
<td><code>PascalCase.js</code> o <code>kebab-case.js</code> (preferiblemente <code>PascalCase.js</code> para componentes/clases principales)</td>
<td><code>UserProfileCard.jsx</code><br><code>order-service.js</code></td>
<td>https://google.github.io/styleguide/jsguide.html#naming-class-names</td>
</tr>
<tr>
<td><strong>Archivos de Módulos / Utilidades</strong></td>
<td><code>kebab-case.js</code> o <code>camelCase.js</code></td>
<td><code>date-formatter.js</code></td>
<td>https://google.github.io/styleguide/jsguide.html#naming-module-local-names</td>
</tr>
</tbody>
</table>

---

## 3. Análisis Estático de Código y Formateo Automático

Para asegurar el cumplimiento de los estándares y prevenir errores en tiempo de ejecución, se integran las siguientes herramientas:

- **ESLint:** Herramienta de análisis estático configurada con un perfil estricto (derivado de Airbnb). Incluye reglas para enforzar automáticamente las reglas de nombramiento descritas en la sección anterior.
- **Prettier:** Formateador automático de código para estandarizar el estilo visual (espacios, comillas, sangrías, punto y coma).
- **Husky + Lint-Staged:** Ganchos de Git (_Git Hooks_) que ejecutan ESLint y Prettier automáticamente sobre los archivos modificados antes de permitir realizar un `git commit`.

---

## 4. Pipeline de Integración Continua (CI)

El flujo de trabajo automatizado se ejecuta mediante GitHub Actions en cada Pull Request dirigido a la rama `main`:

```yaml
name: JavaScript CI / Quality Pipeline

on:
  pull_request:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout del código
        uses: actions/checkout@v4

      - name: Configurar Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"

      - name: Instalar dependencias
        run: npm ci

      - name: Verificar Formato (Prettier)
        run: npx prettier --check .

      - name: Ejecutar Análisis Estático (ESLint)
        run: npm run lint

      - name: Ejecutar Pruebas Unitarias
        run: npm test
```

---

## 5. Reglas de Protección de Rama (Merge Blocking)

Trunk-Based Development is a key enabler of Continuous Integration and by extension Continuous Delivery. When individuals on a team are committing their changes to the trunk multiple times a day it becomes easy to satisfy the core requirement of Continuous Integration that all team members commit to trunk at least once every 24 hours. This ensures the codebase is always releasable on demand and helps to make Continuous Delivery a reality.

Para garantizar la estabilidad del proyecto en un esquema de Trunk-Based Development, se configuran las siguientes reglas estrictas en el repositorio:

- **Bloqueo de Fusión Directa:** No se permiten `git push` directos sobre la rama `main`.
- **Estado del Pipeline en Verde:** El pipeline de integración continua debe reportar éxito (_Green_) obligatoriamente.
- **Aprobación de Pares (Code Review):** Se requiere al menos un approve por parte de un miembro del equipo antes de habilitar el botón de merge del Pull Request.

---

## 6. Referencias Oficiales

1. **Estrategia de Ramificación:**

- _Trunk-Based Development_ (Paul Hammant & DevOps Community). Disponible en: [https://trunkbaseddevelopment.com/](https://trunkbaseddevelopment.com/)

2. **Estándares de Nombramiento y Estilo:**

- _Google JavaScript Style Guide_. Disponible en: [https://google.github.io/styleguide/jsguide.html](https://google.github.io/styleguide/jsguide.html)

3. **Análisis Estático y Formateo:**

- _ESLint Documentation_. Disponible en: [https://eslint.org/](https://eslint.org/)
- _Prettier Documentation_. Disponible en: [https://prettier.io/](https://prettier.io/)
- _Husky_ y _Lint-Staged_. Disponibles en: [https://typicode.github.io/husky/](https://typicode.github.io/husky/) y [https://github.com/lint-staged/lint-staged](https://github.com/lint-staged/lint-staged)

4. **Integración Continua:**

- _GitHub Actions Documentation_. Disponible en: [https://docs.github.com/en/actions](https://docs.github.com/en/actions)


***
