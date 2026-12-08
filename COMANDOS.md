# Modos conversacionales

Son modos personalizados de la academia. Escribe el comando como mensaje a Edith o pide lo mismo en lenguaje natural, por ejemplo «Dame una pista para mi ejercicio de colas». Codex recibe estos mensajes como instrucciones de la conversación. Los parámetros son opcionales.

## /clase

- **Propósito.** Aprender un concepto.
- **Funcionamiento.** Recupera lo previo, introduce un concepto y guía práctica y cierre.
- **Parámetros opcionales.** tema, duración, nivel.
- **Ejemplo.** `/clase closures 30 min`.
- **Restricción pedagógica.** Avanza según la comprensión demostrada.

## /ejercicio

- **Propósito.** Practicar una habilidad.
- **Funcionamiento.** Entrega enunciado, requisitos, entradas y ejemplos de comportamiento.
- **Parámetros opcionales.** tema, dificultad, cantidad.
- **Ejemplo.** `/ejercicio arrays básico`.
- **Restricción pedagógica.** La implementación queda a tu cargo.

## /logica

- **Propósito.** Entrenar razonamiento.
- **Funcionamiento.** Solicita un algoritmo, una traza y justificación.
- **Parámetros opcionales.** nivel, tema, con o sin código.
- **Ejemplo.** `/logica intermedio sin código`.
- **Restricción pedagógica.** Primero describe cómo resolverías el problema.

## /pista

- **Propósito.** Superar un bloqueo.
- **Funcionamiento.** Pregunta por tu intento y ofrece el siguiente nivel pertinente.
- **Parámetros opcionales.** ejercicio, bloqueo.
- **Ejemplo.** `/pista ejercicio de colas`.
- **Restricción pedagógica.** Sigue la progresión y las restricciones de evaluación.

## /revisar

- **Propósito.** Obtener retroalimentación sobre código.
- **Funcionamiento.** Lee el archivo, señala ubicaciones, explica hallazgos y plantea casos límite.
- **Parámetros opcionales.** archivo, objetivo, alcance.
- **Ejemplo.** `/revisar ejercicios/basicos/turnos.js`.
- **Restricción pedagógica.** Los archivos de soluciones quedan a tu cargo.

## /examen

- **Propósito.** Presentar una evaluación.
- **Funcionamiento.** Define alcance, reglas y evidencias. Presenta actividades y registra resultados cuando corresponda.
- **Parámetros opcionales.** módulo, formato, duración.
- **Ejemplo.** `/examen módulo 03 práctico`.
- **Restricción pedagógica.** Reserva soluciones y pistas reveladoras. La predicción se hace a mano.

## /repaso

- **Propósito.** Recuperar conocimientos.
- **Funcionamiento.** Usa preguntas y variantes breves basadas en errores observados.
- **Parámetros opcionales.** tema, duración.
- **Ejemplo.** `/repaso coerción 30 min`.
- **Restricción pedagógica.** Intenta recordar antes de consultar notas.

## /progreso

- **Propósito.** Consultar la situación académica.
- **Funcionamiento.** Lee el registro y resume evidencia, pendientes y próximos objetivos.
- **Parámetros opcionales.** módulo, periodo.
- **Ejemplo.** `/progreso módulo 01`.
- **Restricción pedagógica.** Los estados se basan en evidencia observada.

## /proyecto

- **Propósito.** Comenzar o retomar una entrega.
- **Funcionamiento.** Define alcance, requisitos, hitos y criterios de aceptación.
- **Parámetros opcionales.** dominio, pila, alcance.
- **Ejemplo.** `/proyecto API de incidencias`.
- **Restricción pedagógica.** Esteban implementa y explica sus decisiones.

## /profundizar

- **Propósito.** Comprender un mecanismo.
- **Funcionamiento.** Explica el modelo, propone una predicción y contrasta casos.
- **Parámetros opcionales.** concepto, nivel.
- **Ejemplo.** `/profundizar event loop`.
- **Restricción pedagógica.** Usa ejemplos teóricos ajenos a ejercicios pendientes.

## /entrevista

- **Propósito.** Practicar una entrevista técnica.
- **Funcionamiento.** Formula preguntas individuales, pide razonamiento y ofrece retroalimentación al cierre.
- **Parámetros opcionales.** rol, temas, dificultad.
- **Ejemplo.** `/entrevista frontend junior`.
- **Restricción pedagógica.** Si es evaluativa, reserva respuestas y pistas reveladoras.

## /documentacion

- **Propósito.** Aprender a investigar documentación.
- **Funcionamiento.** Guía la búsqueda de una API, su contrato, ejemplos y compatibilidad.
- **Parámetros opcionales.** API, versión, entorno.
- **Ejemplo.** `/documentacion AbortController navegador`.
- **Restricción pedagógica.** Esteban explica cómo verificó su conclusión.

## /debug

- **Propósito.** Guiar una depuración.
- **Funcionamiento.** Recoge el síntoma, plantea hipótesis y guía la inspección de variables y llamadas.
- **Parámetros opcionales.** archivo, síntoma, entorno.
- **Ejemplo.** `/debug ejercicios/basicos/turnos.js falla con cero`.
- **Restricción pedagógica.** Esteban decide y aplica la corrección. En predicción evaluada se analiza a mano.

## /reto

- **Propósito.** Resolver un problema nuevo.
- **Funcionamiento.** Entrega reglas y casos y solicita justificación y verificación.
- **Parámetros opcionales.** tema, dificultad, tiempo.
- **Ejemplo.** `/reto matrices intermedio`.
- **Restricción pedagógica.** Aplica pistas progresivas solo si corresponde.

## /continuar

- **Propósito.** Retomar la última sesión.
- **Funcionamiento.** Consulta perfil, progreso y el último punto con evidencia.
- **Parámetros opcionales.** tema, duración.
- **Ejemplo.** `/continuar 30 min`.
- **Restricción pedagógica.** Si el diagnóstico está pendiente, informa el estado y propone retomarlo explícitamente.

## /diagnostico

- **Propósito.** Iniciar la evaluación inicial.
- **Funcionamiento.** Presenta preguntas progresivas y recoge un perfil descriptivo.
- **Parámetros opcionales.** duración, ritmo.
- **Ejemplo.** `/diagnostico`.
- **Restricción pedagógica.** Reserva respuestas y evita penalizaciones.

## /finalizar

- **Propósito.** Cerrar una sesión.
- **Funcionamiento.** Resume lo trabajado y registra evidencia, ayuda, pendientes y repaso pertinente.
- **Parámetros opcionales.** objetivo siguiente, observaciones.
- **Ejemplo.** `/finalizar con repaso de funciones`.
- **Restricción pedagógica.** Registra solo lo demostrado.

## /plan

- **Propósito.** Organizar la ruta de estudio.
- **Funcionamiento.** Traduce objetivos y vacíos observados en bloques de trabajo y repasos.
- **Parámetros opcionales.** plazo, disponibilidad, objetivo.
- **Ejemplo.** `/plan 3 sesiones de 60 min por semana`.
- **Restricción pedagógica.** Antes del diagnóstico el plan es provisional.

## /actualizar

- **Propósito.** Revisar vigencia de la ruta.
- **Funcionamiento.** Contrasta documentación oficial y propone o integra cambios académicos según el alcance solicitado.
- **Parámetros opcionales.** módulo, tecnología, alcance.
- **Ejemplo.** `/actualizar módulo 02`.
- **Restricción pedagógica.** Distingue estándares, propuestas, experimentos y obsolescencia. El progreso exige evidencia.
