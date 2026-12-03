# Uso de inteligencia artificial

## Enfoque

La inteligencia artificial se incorporó como apoyo a lo largo del ciclo de vida de la kata. La primera iniciativa fue utilizar **Spec-Driven Development (SDD)** para comprender el problema y construir la especificación inicial del proyecto antes de comenzar la implementación. La especificación dejó visibles los requisitos, las decisiones técnicas, los criterios de aceptación y los contratos que guiaron el trabajo. Después, SDD se mantuvo por incremento y se combinó con **Test-Driven Development (TDD)**.

La IA apoyó el análisis de alternativas y la preparación de artefactos. La factibilidad, la arquitectura, la tecnología y la metodología se contrastaron con las necesidades del proyecto y se documentaron. Los cambios se revisaron con pruebas y verificaciones; la IA no reemplazó esa revisión ni la evidencia de ejecución.

## Flujo de trabajo

1. **Levantamiento y análisis:** Codex ayudó a revisar el enunciado, ordenar los requisitos, identificar preguntas y convertir la información inicial en decisiones explícitas.
2. **Análisis técnico:** antes de implementar, se evaluaron alternativas de tecnología, arquitectura y metodología, la factibilidad de los cambios y los casos que debía cubrir cada funcionalidad.
3. **Especificación y planeación:** con SDD se prepararon historias, criterios de aceptación, contratos, investigación y planes. La IA también apoyó la descomposición del trabajo, la creación de tareas y la organización del tablero de GitHub Projects. Consulta la [planeación](Planeacion-y-pase-a-produccion), la [especificación técnica](Especificacion-tecnica-y-plan-de-desarrollo) y la [arquitectura](Arquitectura-y-decisiones-tecnicas).
4. **Pruebas con TDD:** a partir de los criterios se prepararon casos de prueba específicos. El flujo fue comprobar primero el fallo esperado, implementar lo mínimo para pasar y refactorizar con las pruebas en verde.
5. **Desarrollo e integración:** con el alcance, las tareas y los contratos definidos, la IA apoyó la implementación de frontend, backend y su integración. También se utilizó en cambios de infraestructura y despliegue.
6. **Documentación continua:** durante el ciclo se registraron decisiones, avances, verificaciones y pendientes en la bitácora, los documentos de trabajo y la wiki. La [bitácora del proyecto](Bitacora-del-proyecto) conserva el detalle de los incrementos.

## Selección de modelos y consumo

Como el uso de IA se considera por consumo, se eligió **Sol** para tareas de especificación y análisis, y **Luna** para apoyar la implementación. Codex también ayudó a escoger el modelo según el tipo de tarea, con el propósito de aprovechar el consumo en cada etapa.

Esta descripción registra el criterio de uso del proyecto; no es una comparación medida de calidad o costo. No se registraron aquí tokens, importes de facturación ni cifras de ahorro.

## Prompts y skills de apoyo

Se usaron múltiples instrucciones durante el proyecto. En lugar de publicar un inventario completo, se sintetizan sus objetivos: entender el problema, documentar desde el inicio, especificar antes de implementar, derivar pruebas de los criterios, trabajar en tareas verificables y registrar evidencia.

Fragmentos de las instrucciones iniciales:

> necesito que vayas documentando todo en un punto MD de todo lo que vamos haciendo.

> Entonces necesito que crees esa estructura desde un inicio y crees también el repositorio público donde se va a subir todo esto.

La IA también apoyó la definición de guías de trabajo especializadas. El mapa presenta estos roles y entregables reutilizables como propuestas para el proyecto:

| Skill propuesta | Uso | Entrega esperada |
| --- | --- | --- |
| `reservas-frontend` | Pantallas, navegación, accesibilidad y estados de interacción. | Recorrido de usuario, comportamiento de carga y error, criterios de accesibilidad y pruebas de vista. |
| `reservas-backend` | Dominio, API, persistencia y eventos SSE. | Reglas del servidor vinculadas a criterios, contraejemplos y pruebas del dominio o la API. |
| `reservas-integracion` | Flujos que conectan interfaz, API y eventos. | Contrato HTTP/SSE, datos de prueba y evidencia del recorrido completo. |
| `reservas-infraestructura` | Ambientes, infraestructura como código, permisos, despliegues y recuperación. | Plan revisable, configuración por ambiente, permisos y pasos de despliegue y verificación. |
| `reservas-calidad` | Revisión de especificaciones, pruebas y cambios. | Hallazgos con evidencia sobre cobertura, legibilidad, defectos y pendientes. |

Las skills Spec Kit versionadas en el repositorio apoyan las fases de especificación, análisis, planeación y ejecución. Las guías anteriores describen responsabilidades de trabajo para frontend, backend, integración, infraestructura y calidad.

## Revisión y evidencia

La asistencia se contrastó con pruebas y verificaciones de los cambios. Por ejemplo, las pruebas detectaron propiedades de parámetro que Node 24 no ejecuta con el borrado de tipos; se cambiaron a campos explícitos y se activó la verificación de sintaxis borrable en TypeScript. La prueba del panel también llevó a asociar la etiqueta del selector por identificador y a reabrir el canal cuando el navegador recibe un `503` transitorio. El contexto se registra en la [bitácora](Bitacora-del-proyecto).

La estimación del tiempo ahorrado queda pendiente de medición. Los resultados funcionales, las pruebas ejecutadas y los pendientes se registran en las entradas de bitácora y guías de validación.
