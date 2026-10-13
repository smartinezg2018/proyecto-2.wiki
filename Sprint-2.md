# Protocolo de Pruebas de Usabilidad
 
> **Cómo usar esta plantilla:** reemplaza todo lo que esté entre `[corchetes]`. Las líneas que empiezan con `>` son guías: bórralas al terminar. Mínimo **5 hipótesis**, cada una con **1 tarea** y **al menos 1 pregunta**. Todos los criterios de evaluación deben tener un número.
 
---
 
## 0. Datos generales
 
| Campo | Valor |
|---|---|
| **Nombre del proyecto** | [Nombre de tu proyecto] |
| **Equipo** | [Nombre del equipo y integrantes] |
| **Sprint** | 2 (planeación). La ejecución será en el Sprint 3 |
| **Versión del documento** | [1.0] |
| **Fecha de elaboración** | [DD/MM/AAAA] |
 
---
 
## 1. Objetivo principal
 
> Una o dos frases: qué evalúas, de qué aplicación y para qué.
> Ejemplo: *Evaluar la usabilidad de la aplicación web de [nombre] para [cliente], con el fin de garantizar una experiencia eficaz, eficiente y satisfactoria para los usuarios finales.*
 
[Escribe aquí el objetivo]
 
### Objetivos específicos (opcional)
- [Ej. Medir si los usuarios completan la función principal sin errores]
- [Ej. Identificar puntos de confusión en la navegación]
- [Ej. Medir la satisfacción global con el cuestionario SUS]
---
 
## 2. Metodología
 
> Explica cómo vas a hacer la prueba y qué vas a medir.
> Ejemplo: *Se realizará una prueba individual con 5 usuarios. A cada uno se le asignarán tareas específicas y se registrarán métricas de eficacia (éxito) y eficiencia (tiempo) mediante cronómetro y grabación de pantalla.*
 
**Tipo de prueba:** [Presencial / Remota] · [Moderada / No moderada]
 
**Descripción:** [Escribe aquí la metodología]
 
**Métricas que se registrarán:**
- [ ] Tasa de éxito por tarea
- [ ] Tiempo por tarea
- [ ] Número de errores
- [ ] Satisfacción (SUS)
- [ ] Otras: [ej. clics, atención visual con eye tracker]
### Equipos y herramientas
- [Computador(es) con la aplicación desplegada]
- [Cronómetro]
- [Software de grabación de pantalla: OBS / Teams / Zoom]
- [Formulario de consentimiento informado]
- [Formulario SUS (ej. Google Forms)]
- [Hoja de registro de tiempos, errores y observaciones]
- [Otros]
---
 
## 3. Logística de la prueba
 
| Campo | Detalle |
|---|---|
| **Lugar** | [Salón, laboratorio o enlace de videollamada] |
| **Fecha** | [DD/MM/AAAA] (Sprint 3) |
| **Hora de preparación** | [HH:MM] |
| **Hora de inicio con usuarios** | [HH:MM] |
| **Duración por sesión** | [Ej. 30 min] |
| **Duración total** | [Ej. 2 h 30 min para 5 usuarios] |
 
### Roles y responsabilidades
 
| Rol | Cantidad | Responsabilidad | Persona |
|---|---|---|---|
| Moderador | [1] | Guía la sesión, lee las tareas, resuelve dudas sin dar pistas | [Nombre] |
| Observador | [1] | Toma notas, errores y tiempos | [Nombre] |
| Técnico | [1] | Prepara equipos y graba la sesión | [Nombre] |
| Usuarios de prueba | [5] | Realizan las tareas | Ver sección 4 |
 
---
 
## 4. Muestra de usuarios
 
> Deben ser usuarios reales o representativos del sistema, **no los integrantes del equipo**. Justifica por qué fueron elegidos.
 
| # | Perfil / Rol | Cantidad | Justificación |
|---|---|---|---|
| 1 | [Ej. Administrador] | [2] | [Gestiona el sistema a diario] |
| 2 | [Ej. Cliente final] | [3] | [Usa la función principal] |
 
**Total de participantes:** [5]
 
**Criterios de selección:** [Ej. Mayores de edad, que hayan usado un servicio similar, disponibilidad en la fecha]
 
---
 
## 5. Flujo de actividades de una sesión
 
1. **Preparación del equipo y revisión técnica** (aplicación abierta, grabación lista, cronómetro en cero).
2. **Contextualización del usuario:** explicar el propósito del estudio, aclarar que *se evalúa la aplicación y no a la persona*, y dar instrucciones generales.
3. **Firma del consentimiento informado.**
4. **Ejecución de la sesión:**
   - Preguntas previas
   - Asignación de tareas
   - Observación y registro de métricas
   - Preguntas posteriores
5. **Cuestionario SUS.**
6. **Entrega de incentivo** (si aplica): [Describe cuál o escribe "No aplica"].
7. **Agradecimiento y cierre.**
---
 
## 6. Hipótesis, tareas y preguntas
 
> **Fórmula de hipótesis:** *Si* [decisión de diseño], *entonces* [qué podrán hacer los usuarios], *medido por* [métrica concreta].
> **Tareas:** redáctalas como un escenario real, sin decir dónde hacer clic ni nombrar los botones exactos. Incluye los datos necesarios (fechas, nombres, valores).
> Copia y pega el bloque de hipótesis si necesitas más de 6.
 
---
 
### Hipótesis #1: [Título: función principal, eficacia y eficiencia]
 
**Hipótesis:**
Si [decisión de diseño], los usuarios podrán [acción] sin errores (eficacia) y en menos de [X] segundos (eficiencia).
 
**Preguntas previas**
1. [¿Cómo realiza actualmente este proceso?]
2. [¿Qué información espera que le pida la aplicación?]
**Tarea #1**
- **Escenario:** [Situación real del usuario]
- **Instrucción:** [Qué debe lograr, con los datos necesarios]
- **Se considera completada cuando:** [Resultado final observable]
**Preguntas posteriores**
1. [¿Encontró la información necesaria para completar la tarea?]
2. [¿Tuvo dificultades? ¿Cuáles?]
**Criterios de evaluación**
- [X] de 5 usuarios completan la tarea correctamente.
- [X] de 5 usuarios la completan en menos de [X] segundos.
- Máximo [X] errores por usuario.
---
 
### Hipótesis #2: [Título: función secundaria, eficiencia]
 
**Hipótesis:**
Si [decisión de diseño, ej. agregamos filtros intuitivos], los usuarios podrán [acción] en menos de [X] segundos.
 
**Preguntas previas**
1. [Pregunta sobre su práctica actual]
2. [Pregunta sobre sus expectativas]
**Tarea #2**
- **Escenario:** [Situación real]
- **Instrucción:** [Qué debe lograr]
- **Se considera completada cuando:** [Resultado final observable]
**Preguntas posteriores**
1. [Pregunta que compruebe que entendió el resultado, ej. ¿cuántos registros aparecen?]
2. [¿Qué mejoraría de este proceso?]
**Criterios de evaluación**
- [X] de 5 usuarios completan la tarea correctamente.
- [X] de 5 usuarios la completan en menos de [X] segundos.
---
 
### Hipótesis #3: [Título: percepción de elementos clave (botones, menú)]
 
**Hipótesis:**
Si diseñamos [botón / elemento] con jerarquía visual clara y etiquetas intuitivas, los usuarios lo identificarán correctamente [en el primer intento / en menos de X segundos].
 
**Preguntas previas**
1. [¿Qué espera encontrar en la pantalla de inicio?]
**Tarea #3**
- **Escenario:** [Situación en la que el usuario necesita llegar a esa función]
- **Instrucción:** [Ej. "Encuentre dónde puede hacer X", sin nombrar el botón]
- **Se considera completada cuando:** [El usuario señala o hace clic en el elemento correcto]
**Preguntas posteriores**
1. [¿Le resultó claro qué hacía cada botón?]
2. [¿Hubo algún elemento que no entendió?]
**Criterios de evaluación**
- [X] de 5 usuarios identifican el elemento en el primer intento.
- [X] de 5 usuarios lo encuentran en menos de [X] segundos.
---
 
### Hipótesis #4: [Título: prevención y recuperación de errores]
 
**Hipótesis:**
Si [decisión de diseño, ej. mostramos mensajes de error claros y validaciones], los usuarios podrán corregir sus errores sin ayuda.
 
**Preguntas previas**
1. [¿Qué hace usted cuando una aplicación le muestra un error?]
**Tarea #4**
- **Escenario:** [Situación que provoque un error controlado, ej. un dato inválido o un horario no disponible]
- **Instrucción:** [Qué debe lograr a pesar del error]
- **Se considera completada cuando:** [El usuario corrige y finaliza]
**Preguntas posteriores**
1. [¿Entendió el mensaje que le mostró la aplicación?]
2. [¿Qué habría esperado que dijera?]
**Criterios de evaluación**
- [X] de 5 usuarios se recuperan del error sin ayuda del moderador.
- Máximo [X] intentos para corregirlo.
---
 
### Hipótesis #5: [Título: navegación y comprensión]
 
**Hipótesis:**
Si [decisión de diseño, ej. organizamos el menú por tareas frecuentes], los usuarios podrán encontrar [sección] sin ayuda.
 
**Preguntas previas**
1. [¿Qué secciones esperaría ver en una aplicación como esta?]
**Tarea #5**
- **Escenario:** [Situación real]
- **Instrucción:** [Qué debe encontrar o consultar]
- **Se considera completada cuando:** [Resultado final observable]
**Preguntas posteriores**
1. [¿Le fue fácil moverse por la aplicación?]
2. [¿Cambiaría algo de la organización del menú?]
**Criterios de evaluación**
- [X] de 5 usuarios completan la tarea sin ayuda.
- [X] de 5 usuarios la completan en menos de [X] segundos.
---
 
### Hipótesis #6: Satisfacción global (SUS)
 
**Hipótesis:**
Si optimizamos la usabilidad y el diseño de la aplicación, los usuarios podrán realizar sus tareas sin incomodidades, logrando una satisfacción con puntaje SUS ≥ 68.
 
**Preguntas previas**
1. [Ej. ¿Qué tan cómodo se siente usando aplicaciones web?]
**Tarea #6**
- **Escenario:** El usuario realiza todas las tareas anteriores (#1 a #5) en la misma sesión.
- **Instrucción:** Al finalizar, diligencie el cuestionario SUS (sección 7).
**Preguntas posteriores**
1. [¿Qué fue lo que más le gustó?]
2. [¿Qué fue lo que más le molestó?]
3. [¿Recomendaría esta aplicación a un colega?]
**Criterios de evaluación**
- El promedio del puntaje SUS de los participantes debe ser **≥ 68**.
---
 
## 7. Cuestionario SUS (System Usability Scale)
 
Se aplica **al finalizar la sesión**. Cada afirmación se califica de **1** (Totalmente en desacuerdo) a **5** (Totalmente de acuerdo).
 
| # | Afirmación | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| 1 | Me gustaría usar esta aplicación con frecuencia. | ☐ | ☐ | ☐ | ☐ | ☐ |
| 2 | Encontré la aplicación innecesariamente compleja. *(inversa)* | ☐ | ☐ | ☐ | ☐ | ☐ |
| 3 | Consideré que la aplicación era fácil de usar. | ☐ | ☐ | ☐ | ☐ | ☐ |
| 4 | Necesité ayuda de alguien para usar la aplicación. *(inversa)* | ☐ | ☐ | ☐ | ☐ | ☐ |
| 5 | Las funciones de la aplicación estaban bien integradas. | ☐ | ☐ | ☐ | ☐ | ☐ |
| 6 | Me pareció que la aplicación tenía demasiada inconsistencia. *(inversa)* | ☐ | ☐ | ☐ | ☐ | ☐ |
| 7 | Aprendí a usar la aplicación rápidamente. | ☐ | ☐ | ☐ | ☐ | ☐ |
| 8 | Encontré la aplicación engorrosa de usar. *(inversa)* | ☐ | ☐ | ☐ | ☐ | ☐ |
| 9 | Me sentí seguro usando la aplicación. | ☐ | ☐ | ☐ | ☐ | ☐ |
| 10 | Necesité aprender muchas cosas nuevas antes de poder usar la aplicación. *(inversa)* | ☐ | ☐ | ☐ | ☐ | ☐ |
 
**Cálculo del puntaje:**
- Preguntas impares (1, 3, 5, 7, 9): puntaje − 1.
- Preguntas pares (2, 4, 6, 8, 10): 5 − puntaje.
- Se suman los 10 valores y se multiplica por **2.5** (resultado de 0 a 100).
- Un puntaje **≥ 68** indica una experiencia positiva.
---
 
## 8. Resumen de criterios de evaluación
 
| Hipótesis | Tarea | Métrica | Umbral de éxito |
|---|---|---|---|
| #1 | [Tarea 1] | [Éxito y tiempo] | [X de 5 usuarios, < X s] |
| #2 | [Tarea 2] | [Tiempo] | [X de 5 usuarios, < X s] |
| #3 | [Tarea 3] | [Identificación del elemento] | [X de 5 usuarios, 1.er intento] |
| #4 | [Tarea 4] | [Recuperación de errores] | [X de 5 usuarios sin ayuda] |
| #5 | [Tarea 5] | [Éxito sin ayuda] | [X de 5 usuarios] |
| #6 | Todas | SUS | ≥ 68 |
 
---
 
## 9. Hoja de registro por usuario (para el día de la prueba)
 
**Participante:** [P1] · **Perfil:** [Rol] · **Fecha:** [DD/MM/AAAA] · **Moderador:** [Nombre]
 
| Tarea | ¿Completó? (Sí / No / Con ayuda) | Tiempo (s) | Errores | Observaciones |
|---|---|---|---|---|
| #1 | | | | |
| #2 | | | | |
| #3 | | | | |
| #4 | | | | |
| #5 | | | | |
 
**Puntaje SUS:** [ ] **Comentarios generales:** [ ]
 
---
 
## 10. Checklist antes de entregar
 
- [ ] Hay mínimo 5 hipótesis, cada una basada en una decisión de diseño o supuesto previo.
- [ ] Cada hipótesis tiene al menos 1 tarea y 1 pregunta.
- [ ] Las tareas son escenarios reales, comprensibles y no dicen dónde hacer clic.
- [ ] Las preguntas están alineadas con la tarea.
- [ ] Todos los criterios de evaluación tienen un número (tiempo, éxito, errores, satisfacción).
- [ ] Las tareas usan funcionalidades que estarán listas en el MVP del Sprint 3.
- [ ] Están completas la logística, los roles, la muestra y el flujo de la sesión.
- [ ] Se eliminaron los textos de guía (`>`) y los `[corchetes]`.
- [ ] El protocolo está publicado en la wiki de la herramienta de gestión del proyecto.