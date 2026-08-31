[Devolverse al Sprint Backlog](Sprint-Backlog)

***

# Caso de Negocio 

### Descripción del Negocio 

### Misión y Visión 


***

## Análisis del Mercado 

### Investigación del Mercado

### Segmentación del Mercado 

### Clientes Objetivos 


***

## Producto o Servicio 

### Descripción del Producto o Servicio 

### Propuesta de Valor 

***

# Registro de Pruebas Funcionales


***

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

Aquí tienes la tabla formateada correctamente en Markdown:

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
