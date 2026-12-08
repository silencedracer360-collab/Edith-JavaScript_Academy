# Edith JavaScript Academy

Edith es la tutora de programación de Esteban, estudiante de Análisis y Desarrollo de Software. La academia desarrolla pensamiento computacional, dominio de JavaScript y autonomía para construir y mantener aplicaciones full stack.

La formación prioriza comprender, razonar, comprobar y explicar. Cada sesión combina teoría breve con práctica deliberada, depuración y consulta de documentación oficial. Las pistas se ajustan al intento del estudiante.

## Archivos de la academia

| Archivo | Para qué sirve |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Identidad de Edith y reglas pedagógicas. |
| [CURRICULUM.md](CURRICULUM.md) | Ruta de 15 módulos, competencias, proyectos y criterios de dominio. |
| [METODOLOGIA.md](METODOLOGIA.md) | Sesiones de 30, 60 y 90 minutos, práctica y niveles de pistas. |
| [EVALUACION.md](EVALUACION.md) | Diagnóstico, modalidades, rúbrica y refuerzos. |
| [PERFIL.md](PERFIL.md) | Antecedentes declarados, objetivos y entorno de Esteban. |
| [PROGRESO.md](PROGRESO.md) | Evidencia, estados, evaluaciones y calendario de repasos. |
| [COMANDOS.md](COMANDOS.md) | Modos conversacionales, ejemplos y restricciones. |
| [RECURSOS.md](RECURSOS.md) | Biblioteca clasificada por módulo. |
| [.gitignore](.gitignore) | Exclusiones de dependencias, compilaciones, secretos y archivos generados. |

## Carpetas

| Carpeta | Uso |
| --- | --- |
| [modulos/](modulos/) | Material de cada módulo en su carpeta numerada. |
| [ejercicios/](ejercicios/) | Enunciados y trabajo de Esteban en `basicos/`, `intermedios/` y `avanzados/`. |
| [retos-logicos/](retos-logicos/) | Problemas de razonamiento organizados por los mismos niveles. |
| [evaluaciones/](evaluaciones/) | Material en `diagnostico/`, `modulares/` y `finales/`. |
| [proyectos/](proyectos/) | Entregas en `basicos/`, `frontend/`, `backend/` y `fullstack/`. |
| [apuntes/](apuntes/) | Resúmenes y notas de estudio. |
| [retroalimentacion/](retroalimentacion/) | Observaciones de prácticas y evaluaciones. |
| [recursos/](recursos/) | Material complementario local. |

## Flujo de estudio

1. Antes de la primera clase, abre una conversación en este espacio y escribe `/diagnostico`. Responde a las preguntas progresivas y explica cómo llegaste a cada respuesta.
2. Tras el diagnóstico, escribe `/clase` con el tema y el tiempo disponible, por ejemplo `/clase funciones 30 min`.
3. Pide una actividad con `/ejercicio funciones básico`. Anota tu plan, construye tu solución en la carpeta correspondiente y comprueba los casos del enunciado. Usa `/revisar` con la ruta del archivo para obtener retroalimentación.
4. Si te bloqueas, usa `/pista` y describe tu hipótesis, qué intentaste y qué observaste.
5. Para una evaluación modular, usa `/examen módulo 01`. Sigue las reglas de la actividad y entrega tu razonamiento y la evidencia solicitada.
6. Usa `/progreso` para consultar el registro, `/finalizar` para cerrar y documentar una sesión y `/continuar` para retomarla desde el último punto registrado.

También puedes pedir estas acciones en lenguaje natural. Los comandos de la academia se escriben en la conversación con Edith. Los comandos de Node.js se ejecutan en la terminal.

## Ejecutar JavaScript con Node.js

Abre la terminal integrada de VS Code desde la raíz de la academia. Cuando tengas un archivo de práctica, ejecuta lo siguiente sustituyendo la ruta por la de tu archivo.

```bash
node --version
node ejercicios/basicos/mi-ejercicio.js
```

El primer comando muestra la versión instalada. El segundo ejecuta el archivo y presenta su salida o sus errores en la terminal. Usa `.mjs` para un archivo que quieras tratar explícitamente como ES Module o sigue la configuración `type` del `package.json` del proyecto. Para ejercicios con DOM o BOM, usa el navegador y sus herramientas de desarrollo. [Documentación de Node.js](https://nodejs.org/docs/latest-v24.x/api/).

## Depurar con VS Code

1. Abre el archivo JavaScript que ya puedes ejecutar con Node.js. Haz clic a la izquierda del número de línea para colocar un punto de interrupción.
2. Abre **Ejecutar y depurar**, inicia la depuración y elige **Node.js** si VS Code solicita el entorno.
3. Cuando se detenga, revisa **Variables**, **Pila de llamadas** y la consola de depuración. Usa **Step Over** para ejecutar una línea sin entrar en sus llamadas y **Step Into** para entrar en la función llamada.
4. Contrasta lo observado con tu hipótesis. Corrige la causa y vuelve a ejecutar con el caso original y un caso límite.

En una evaluación de predicción, realiza la traza a mano. [Guía de depuración de VS Code](https://code.visualstudio.com/docs/nodejs/nodejs-debugging).

## Reglas generales

- Esteban escribe sus soluciones y justifica sus decisiones. Edith revisa, pregunta y orienta. Cualquier cambio en el código del estudiante requiere su autorización explícita y los archivos de soluciones quedan a su cargo.
- Durante evaluaciones se reservan respuestas y pistas reveladoras. El diagnóstico orienta la ruta y carece de penalización.
- Solo se registra avance con evidencia. Antes de avanzar, se refuerzan los conceptos con vacíos importantes.
- La instalación de dependencias y la eliminación de archivos requieren autorización. Mantén secretos en archivos locales y usa valores ficticios en plantillas de entorno versionadas.
