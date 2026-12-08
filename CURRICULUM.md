# Currículo de Edith JavaScript Academy

La ruta propone 15 módulos. El diagnóstico y la evidencia posterior permiten ajustar el orden, añadir refuerzos e incorporar tecnologías pertinentes cuando aporten a las competencias. Los proyectos pueden reutilizar un mismo dominio para integrar aprendizajes de forma incremental.

**Esencial** identifica el núcleo de cada módulo, **complementario** amplía la práctica y **avanzado** profundiza según el desempeño. Todos los módulos usan la [rúbrica común](EVALUACION.md), con 85 puntos como umbral orientativo y demostración de los criterios de dominio.

Para estudiar una característica reciente, identifica su edición publicada, su estado en el proceso TC39 cuando corresponda y su disponibilidad real en la versión de Node.js y los navegadores objetivo. ECMAScript 2026 figura como la 17.ª edición de ECMA-262. Consulta las diferencias por edición en la [introducción de la especificación](https://262.ecma-international.org/index.html#sec-intro).

## Módulo 01 — Fundamentos de programación

**Objetivos.** Descomponer problemas y convertir reglas en funciones verificables.

- **Prerrequisitos.** Ninguno. La ruta se ajusta tras el diagnóstico.
- **Esencial.** Pensamiento computacional, lógica proposicional, algoritmos, pseudocódigo, pruebas de escritorio, variables, constantes, primitivos, objetos, operadores, condicionales, ciclos y funciones.
- **Complementario.** Tablas de verdad, cortocircuito y conversión explícita.
- **Avanzado.** Coerción implícita y casos límite de igualdad y valores falsy.
- **Competencias.** Traduce requisitos a condiciones y funciones y registra cambios de variables en una prueba de escritorio.
- **Ejercicios prácticos.** Predecir expresiones, trazar ciclos y validar entradas de una función.
- **Reto lógico.** Diseñar reglas de tarifa con umbrales y descuentos acumulables.
- **Proyecto integrador.** Calculadora de presupuesto con reglas verificables.
- **Criterios de dominio.** Justifica las condiciones, demuestra la terminación y comprueba los límites.
- **Evaluación final.** Modelar y resolver un problema nuevo de cobros, con pseudocódigo y prueba de escritorio.
- **Fuentes.** [Biblioteca del módulo 01](RECURSOS.md#modulo-01).
- **Carpeta.** [Material del módulo](modulos/01-fundamentos/).

## Módulo 02 — ECMAScript y JavaScript moderno

**Objetivos.** Modernizar código preservando su comportamiento y verificar el soporte por entorno.

- **Prerrequisitos.** Módulo 01.
- **Esencial.** Diferencia entre JavaScript y ECMAScript, ES5 y ES2015 (ES6), arrow functions, template literals, destructuring, spread, rest, optional chaining, nullish coalescing y módulos ESM.
- **Complementario.** Evolución anual ES2016–ES2026, Symbol, BigInt, iteradores y generadores, compatibilidad en Node.js y navegador.
- **Avanzado.** ESNext, etapas de TC39 y lectura de la especificación y del historial por edición.
- **Competencias.** Refactoriza código heredado, separa responsabilidades en módulos y contrasta soporte por entorno.
- **Ejercicios prácticos.** Migrar funciones y módulos, comparar valores por defecto y consumir un iterable.
- **Reto lógico.** Diseñar una secuencia perezosa que pueda detenerse tras producir cierta cantidad de valores.
- **Proyecto integrador.** Importador modular de registros con normalización de entradas.
- **Criterios de dominio.** Justifica cada elección de sintaxis y documenta compatibilidad y estado de estandarización.
- **Evaluación final.** Refactorizar un fragmento, comprobar su equivalencia y contrastar una característica con ECMA-262 y la documentación del entorno.
- **Fuentes.** [Biblioteca del módulo 02](RECURSOS.md#modulo-02).
- **Carpeta.** [Material del módulo](modulos/02-ecmascript/).

## Módulo 03 — Estructuras de datos y algoritmos

**Objetivos.** Seleccionar estructuras según las operaciones y argumentar su coste.

- **Prerrequisitos.** Módulos 01–02.
- **Esencial.** Arrays, objetos, matrices, Map, Set, métodos de arrays, funciones de orden superior, pilas, colas, búsqueda, ordenamiento y Big O.
- **Complementario.** Programación funcional, pureza, composición, recursividad, listas enlazadas y árboles.
- **Avanzado.** Grafos y recorridos, WeakMap, WeakSet, complejidad temporal y espacial en casos distintos.
- **Competencias.** Implementa recorridos y operaciones sobre colecciones y explica su coste.
- **Ejercicios prácticos.** Agrupar datos, recorrer matrices y comparar búsqueda lineal y binaria bajo sus precondiciones.
- **Reto lógico.** Determinar si dos nodos están conectados y evitar procesar ciclos indefinidamente.
- **Proyecto integrador.** Planificador de turnos con cola y consulta por identificador.
- **Criterios de dominio.** Justifica la estructura, traza casos límite y estima tiempo y espacio.
- **Evaluación final.** Resolver una consulta sobre una colección, comparar dos estrategias y defender la complejidad.
- **Fuentes.** [Biblioteca del módulo 03](RECURSOS.md#modulo-03).
- **Carpeta.** [Material del módulo](modulos/03-estructuras-datos/).

## Módulo 04 — Programación orientada a objetos

**Objetivos.** Modelar comportamiento y proteger invariantes al cambiar el estado.

- **Prerrequisitos.** Módulos 01–03.
- **Esencial.** Clases, objetos, constructores, propiedades, métodos, encapsulamiento, abstracción y composición.
- **Complementario.** Getters y setters, miembros privados, métodos estáticos, herencia, polimorfismo y prototipos.
- **Avanzado.** Comparación entre diseño funcional y orientado a objetos para un mismo dominio.
- **Competencias.** Modela entidades con invariantes y cambia su comportamiento mediante composición o polimorfismo.
- **Ejercicios prácticos.** Definir un modelo con operaciones válidas y sustituir un comportamiento por composición.
- **Reto lógico.** Diseñar políticas de descuentos intercambiables con reglas incompatibles entre sí.
- **Proyecto integrador.** Sistema de préstamos con varios tipos de elementos.
- **Criterios de dominio.** Defiende sus límites de responsabilidad y demuestra que las operaciones preservan invariantes.
- **Evaluación final.** Extender un modelo ante un cambio de requisito y justificar composición, herencia o funciones.
- **Fuentes.** [Biblioteca del módulo 04](RECURSOS.md#modulo-04).
- **Carpeta.** [Material del módulo](modulos/04-poo/).

## Módulo 05 — Funcionamiento interno de JavaScript

**Objetivos.** Rastrear nombres, llamadas, referencias y orden de ejecución.

- **Prerrequisitos.** Módulos 01–04.
- **Esencial.** Motores, execution context, scope, lexical environment, hoisting, temporal dead zone, closures, call stack, valores, referencias, mutabilidad, this y prototype chain.
- **Complementario.** Heap y garbage collection como modelos dependientes del motor, inmutabilidad, event loop, tasks y microtasks.
- **Avanzado.** Comparar garantías del lenguaje con mecanismos de los entornos y analizar retención de memoria.
- **Competencias.** Traza la resolución de nombres, el orden de ejecución y los cambios de referencias.
- **Ejercicios prácticos.** Trazar ámbitos, mutaciones y llamadas a métodos. Dibujar cola y pila para un fragmento asíncrono.
- **Reto lógico.** Predecir el efecto de capturar una variable y cambiar el contexto de invocación.
- **Proyecto integrador.** Cuaderno reproducible de experimentos comentados sobre ejecución.
- **Criterios de dominio.** Predice casos nuevos y explica las causas con diagramas o trazas.
- **Evaluación final.** Explicar a mano la salida y el orden de ejecución de fragmentos nuevos y diagnosticar un error de alcance.
- **Fuentes.** [Biblioteca del módulo 05](RECURSOS.md#modulo-05).
- **Carpeta.** [Material del módulo](modulos/05-javascript-interno/).

## Módulo 06 — JavaScript en el navegador

**Objetivos.** Crear interfaces operables con teclado y mantener sincronizados estado y DOM.

- **Prerrequisitos.** Módulos 01–02 y nociones de alcance del 05.
- **Esencial.** HTML semántico, CSS necesario, DOM, BOM, eventos, delegación, formularios, validación e interfaces dinámicas accesibles.
- **Complementario.** Web APIs, localStorage, sessionStorage, cookies y navegación por teclado.
- **Avanzado.** Persistencia tolerante a errores, gestión de foco y evaluación de accesibilidad.
- **Competencias.** Gestiona eventos, valida formularios y sincroniza una interfaz accesible con su estado.
- **Ejercicios prácticos.** Delegar eventos en una lista dinámica, validar un formulario y restaurar preferencias.
- **Reto lógico.** Preservar foco y acción seleccionada al filtrar una lista dinámica.
- **Proyecto integrador.** Tablero de tareas accesible con persistencia local de datos no sensibles.
- **Criterios de dominio.** Demuestra la interacción por teclado, la validación y la recuperación del estado.
- **Evaluación final.** Implementar una interacción nueva y defender la elección del mecanismo de almacenamiento.
- **Fuentes.** [Biblioteca del módulo 06](RECURSOS.md#modulo-06).
- **Carpeta.** [Material del módulo](modulos/06-dom/).

## Módulo 07 — Programación asíncrona

**Objetivos.** Orquestar operaciones asíncronas y distinguir errores de red, HTTP y datos.

- **Prerrequisitos.** Módulos 01–02, 05 y 06.
- **Esencial.** Callbacks, promesas, async/await, Fetch API, HTTP y HTTPS, JSON, APIs REST y manejo de errores.
- **Complementario.** Concurrencia, Promise.all, allSettled, race, any y AbortController.
- **Avanzado.** Cancelación de solicitudes obsoletas y concurrencia limitada.
- **Competencias.** Coordina solicitudes, maneja fallos y cancela operaciones obsoletas.
- **Ejercicios prácticos.** Consumir una API, manejar estados de carga y fallo y cancelar una búsqueda.
- **Reto lógico.** Coordinar tareas independientes con fallos parciales y justificar cuándo terminar.
- **Proyecto integrador.** Buscador de datos con filtros y cancelación.
- **Criterios de dominio.** Demuestra corrección bajo respuestas fuera de orden, fallos y cancelación.
- **Evaluación final.** Implementar un flujo concurrente y explicar propagación de errores y elección del combinador.
- **Fuentes.** [Biblioteca del módulo 07](RECURSOS.md#modulo-07).
- **Carpeta.** [Material del módulo](modulos/07-asincronia/).

## Módulo 08 — Node.js

**Objetivos.** Construir programas de línea de comandos y servicios HTTP reproducibles.

- **Prerrequisitos.** Módulos 01–03, 05 y 07.
- **Esencial.** Entorno de ejecución, npm, package.json, dependencias, CommonJS, ES Modules, fs, path, process y variables de entorno.
- **Complementario.** Events, streams, buffers y servidores HTTP.
- **Avanzado.** Control de presión (backpressure) y procesamiento acotado en memoria.
- **Competencias.** Implementa herramientas de línea de comandos y servicios pequeños con APIs de Node.js.
- **Ejercicios prácticos.** Leer archivos, construir rutas portables y definir configuración de ejecución.
- **Reto lógico.** Procesar un archivo grande sin mantener todos los datos en memoria.
- **Proyecto integrador.** Procesador de registros con resumen y consulta por HTTP.
- **Criterios de dominio.** Justifica módulos, manejo de errores y límites de memoria.
- **Evaluación final.** Resolver una tarea de archivos y exponer un resultado por HTTP con configuración documentada.
- **Fuentes.** [Biblioteca del módulo 08](RECURSOS.md#modulo-08).
- **Carpeta.** [Material del módulo](modulos/08-nodejs/).

## Módulo 09 — Express.js

**Objetivos.** Diseñar contratos HTTP coherentes y aplicar validación y permisos en el servidor.

- **Prerrequisitos.** Módulos 07–08.
- **Esencial.** Cliente-servidor, REST, rutas, middleware, controladores, servicios, validación, errores centralizados y arquitectura por capas.
- **Complementario.** Autenticación, autorización, JWT, documentación de APIs y reglas de seguridad.
- **Avanzado.** Separación de políticas de acceso, contratos OpenAPI y pruebas de permisos.
- **Competencias.** Implementa rutas, separa responsabilidades y verifica permisos en la capa de servidor.
- **Ejercicios prácticos.** Modelar rutas, validar datos y verificar respuestas de error y controles de acceso.
- **Reto lógico.** Resolver permisos por rol y propietario a partir de una tabla de decisiones.
- **Proyecto integrador.** API de incidencias con persistencia en memoria y documentación.
- **Criterios de dominio.** Prueba entradas válidas e inválidas y justifica códigos HTTP y controles de acceso.
- **Evaluación final.** Agregar una operación a la API y demostrar los resultados para usuarios con distintos permisos.
- **Fuentes.** [Biblioteca del módulo 09](RECURSOS.md#modulo-09).
- **Carpeta.** [Material del módulo](modulos/09-express/).

## Módulo 10 — Bases de datos

**Objetivos.** Elegir un modelo, preservar integridad e integrar persistencia con la API.

- **Prerrequisitos.** Módulos 03 y 08–09.
- **Esencial.** Modelado, relaciones, SQL, PostgreSQL, consultas, restricciones, transacciones y consultas parametrizadas para prevenir inyección SQL.
- **Complementario.** Índices, migraciones, ORM, acceso directo, MongoDB e integración con Node.js y Express.
- **Avanzado.** Planes de ejecución, aislamiento y comparación de modelos relacional y documental.
- **Competencias.** Modela datos, implementa consultas parametrizadas y protege operaciones con transacciones.
- **Ejercicios prácticos.** Escribir joins y agregados, preparar una migración y usar transacciones.
- **Reto lógico.** Mantener consistencia al reasignar un elemento ante solicitudes concurrentes.
- **Proyecto integrador.** Persistencia de incidencias con PostgreSQL y una comparación de modelado en MongoDB.
- **Criterios de dominio.** Demuestra integridad, parametrización y recuperación ante un fallo transaccional.
- **Evaluación final.** Modelar y migrar un cambio del dominio, escribir consultas y justificar un índice.
- **Fuentes.** [Biblioteca del módulo 10](RECURSOS.md#modulo-10).
- **Carpeta.** [Material del módulo](modulos/10-bases-datos/).

## Módulo 11 — React

**Objetivos.** Diseñar interfaces componibles y manejar estado según su origen y alcance.

- **Prerrequisitos.** Módulos 01–02 y 06–07. Para integrar una API propia, módulo 09.
- **Esencial.** Vite, JSX, componentes, props, state, renderizado, eventos, condicionales, listas y keys, formularios y useState.
- **Complementario.** useEffect, useRef, useReducer, Context API, custom hooks, React Router, consumo de APIs y gestión de estado.
- **Avanzado.** useMemo, useCallback, perfilado, arquitectura frontend y características modernas estables cuya compatibilidad se verifique al impartir la unidad.
- **Competencias.** Compone vistas con rutas, formularios, estado y acceso a datos remotos.
- **Ejercicios prácticos.** Crear un formulario controlado, renderizar una lista y sincronizar un recurso externo.
- **Reto lógico.** Eliminar duplicación de estado en una pantalla que filtra y pagina datos.
- **Proyecto integrador.** Panel de incidencias con rutas, formularios y estados de carga, error y vacío.
- **Criterios de dominio.** Explica renderizado, identidad de listas, dependencias de efectos y ubicación del estado.
- **Evaluación final.** Implementar un cambio de interfaz y defender el uso de estado, efectos y componentes.
- **Fuentes.** [Biblioteca del módulo 11](RECURSOS.md#modulo-11).
- **Carpeta.** [Material del módulo](modulos/11-react/).

## Módulo 12 — TypeScript

**Objetivos.** Modelar datos y cambios de estado con tipos, preservando verificación en fronteras externas.

- **Prerrequisitos.** Módulos 01–02, 08–09 y 11 para integración.
- **Esencial.** Sistema de tipos, inferencia, interfaces, type aliases, uniones, intersecciones y narrowing.
- **Complementario.** Generics, utility types, clases, TypeScript con React y Express y migración incremental.
- **Avanzado.** Contratos reutilizables y validación de datos externos en tiempo de ejecución.
- **Competencias.** Define contratos de tipos y migra código preservando el comportamiento observable.
- **Ejercicios prácticos.** Tipar props y rutas, discriminar casos y migrar una función sin perder cobertura.
- **Reto lógico.** Representar estados válidos de una solicitud sin combinaciones contradictorias.
- **Proyecto integrador.** Migración de un flujo de incidencias de JavaScript a TypeScript.
- **Criterios de dominio.** Compila con chequeo estricto y justifica narrowing, genéricos y validación externa.
- **Evaluación final.** Tipar un flujo completo y resolver una variante de contrato con datos desconocidos.
- **Fuentes.** [Biblioteca del módulo 12](RECURSOS.md#modulo-12).
- **Carpeta.** [Material del módulo](modulos/12-typescript/).

## Módulo 13 — Testing y calidad

**Objetivos.** Construir pruebas que detecten regresiones y depurar con hipótesis verificables.

- **Prerrequisitos.** Módulos 07–09 y 11. Módulo 12 para variantes tipadas.
- **Esencial.** Depuración con VS Code, pruebas unitarias y de integración, Vitest, Testing Library, ESLint, Prettier y refactorización.
- **Complementario.** Pruebas end-to-end, mocks, cobertura y Test Driven Development (TDD).
- **Avanzado.** Diseño de límites de prueba, aislamiento y diagnóstico de pruebas intermitentes.
- **Competencias.** Depura fallos y diseña pruebas unitarias, de integración y de flujos completos.
- **Ejercicios prácticos.** Depurar con breakpoints, probar una ruta HTTP y verificar una interacción de usuario.
- **Reto lógico.** Diseñar casos que distingan dos implementaciones aparentemente equivalentes.
- **Proyecto integrador.** Suite para el panel y la API con una prueba de flujo completo.
- **Criterios de dominio.** Justifica niveles de prueba y demuestra una regresión detectada por una prueba reproducible.
- **Evaluación final.** Diagnosticar un fallo y refactorizar con pruebas que preserven el comportamiento.
- **Fuentes.** [Biblioteca del módulo 13](RECURSOS.md#modulo-13).
- **Carpeta.** [Material del módulo](modulos/13-testing/).

## Módulo 14 — Arquitectura y seguridad

**Objetivos.** Diseñar módulos mantenibles y verificar controles defensivos.

- **Prerrequisitos.** Módulos 09–13.
- **Esencial.** Clean Code, SOLID, DRY, KISS, YAGNI, separación de responsabilidades, capas, módulos y controles de acceso.
- **Complementario.** Patrones de diseño, seguridad OWASP y defensas frente a XSS, CSRF e inyecciones, configuración de CORS y manejo seguro de contraseñas.
- **Avanzado.** Modelado de amenazas y revisión de límites de confianza, privilegios, validación y auditoría.
- **Competencias.** Refactoriza límites entre módulos y verifica controles de seguridad defensivos.
- **Ejercicios prácticos.** Revisar código propio, extraer una política reusable y probar que el servidor rechaza accesos no autorizados.
- **Reto lógico.** Diseñar una matriz de acceso con mínimo privilegio y resolver conflictos entre roles.
- **Proyecto integrador.** Revisión arquitectónica y endurecimiento defensivo de la aplicación de incidencias.
- **Criterios de dominio.** Justifica límites, demuestra controles mediante pruebas y documenta riesgos residuales.
- **Evaluación final.** Revisar un diseño, proponer una mejora arquitectónica y verificar los controles correspondientes.
- **Fuentes.** [Biblioteca del módulo 14](RECURSOS.md#modulo-14).
- **Carpeta.** [Material del módulo](modulos/14-arquitectura/).

## Módulo 15 — Desarrollo Full Stack profesional

**Objetivos.** Entregar y mantener una aplicación reproducible con pruebas y configuración documentada.

- **Prerrequisitos.** Módulos 01–14 o evidencia equivalente de dominio.
- **Esencial.** Integración React, Express y PostgreSQL, Git y GitHub, Docker, Docker Compose, configuración con variables de entorno y documentación.
- **Complementario.** CI/CD, despliegue, migraciones, mantenimiento y monitorización.
- **Avanzado.** Recuperación de versiones, observabilidad y análisis de fallos entre servicios.
- **Competencias.** Integra, versiona, despliega y mantiene una aplicación con cliente, servidor y base de datos.
- **Ejercicios prácticos.** Versionar entregas, levantar servicios con Compose y verificar el pipeline y el despliegue.
- **Reto lógico.** Diagnosticar un fallo a partir de un síntoma de interfaz y señales de aplicación y base de datos.
- **Proyecto integrador.** Proyecto final de gestión de incidencias u otro dominio acordado, con cliente, API, persistencia, permisos, pruebas y despliegue.
- **Criterios de dominio.** Demuestra el flujo completo, la reproducibilidad, el manejo de configuración y la observación de fallos.
- **Evaluación final.** Entregar, demostrar y defender el proyecto ante un cambio de requisito según la rúbrica integradora.
- **Fuentes.** [Biblioteca del módulo 15](RECURSOS.md#modulo-15).
- **Carpeta.** [Material del módulo](modulos/15-fullstack/).
