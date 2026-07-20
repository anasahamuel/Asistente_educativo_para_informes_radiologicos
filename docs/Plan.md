# Plan de implementación del asistente educativo para informes radiológicos

## 1. Objetivo

Construir progresivamente el producto definido en `docs/Brief.md`, comenzando por un prototipo interno que reciba informes como texto y terminando, únicamente si supera las evaluaciones necesarias, en una prueba controlada.

Este plan combina trabajo de producto, revisión clínica, privacidad, ingeniería y pruebas. A partir de la Fase 5 incluye implementación de código.

Principio de ejecución:

> Cada incremento debe ser pequeño, verificable y seguro antes de añadir la siguiente capacidad.

Completar una fase técnica no autoriza el uso con pacientes. La autorización depende también de las revisiones clínica, jurídica, regulatoria, de privacidad y seguridad.

---

## 2. Alcance técnico acordado

La primera implementación tendrá estas condiciones:

- TypeScript sobre una versión moderna y soportada de Node.js.
- Ejecución inicial mediante consola.
- Entrada inicial como texto en español.
- Informes de radiografía, tomografía y resonancia.
- Explicaciones educativas en español.
- Uso inicial exclusivo con casos sintéticos o debidamente anonimizados.
- OpenRouter como acceso inicial al modelo, sujeto a la aprobación de privacidad del proveedor y del modelo seleccionado.
- LangChain solo si simplifica de manera demostrable la composición del flujo.
- Sin interfaz web en la primera implementación.
- Sin interpretación de imágenes médicas ni archivos DICOM.
- Sin integración con historias clínicas.
- Sin diagnóstico, tratamiento, pronóstico o decisiones clínicas.

---

## 3. Flujo general de implementación

El proyecto avanzará en este orden:

**Alineación del producto** → **Casos de uso** → **Reglas clínicas** → **Privacidad y regulación** → **Diseño técnico** → **Preparación del repositorio** → **Modelo de datos** → **Validación del texto** → **Estructuración del informe** → **Generación de la explicación** → **Controles de seguridad** → **Aplicación de consola** → **Pruebas y evaluación** → **PDF y OCR** → **Preguntas posteriores** → **Evaluación integral** → **Prueba controlada** → **Decisión de lanzamiento**.

En cada fase se toma una decisión:

- Si cumple el criterio de salida, avanza.
- Si falla de forma corregible, se corrige y se repite la validación.
- Si presenta un riesgo no corregible, se reduce el alcance o se detiene el proyecto.
- Si cambia el modelo, el proveedor, las reglas clínicas o el tipo de entrada, se repiten las evaluaciones afectadas.

---

## 4. Estado general

| Fase | Resultado | Estado |
|---|---|---|
| 0. Alineación | Alcance de la versión 1 | Completada |
| 1. Casos de uso | Recorridos y criterios funcionales | Completada |
| 2. Seguridad clínica | Reglas aprobadas por un radiólogo | Pendiente |
| 3. Privacidad y regulación | Condiciones legales y de datos | Pendiente |
| 4. Diseño técnico | Arquitectura y decisiones de ingeniería | Pendiente |
| 5. Preparación del repositorio | Proyecto ejecutable con controles de calidad | Pendiente |
| 6. Dominio y contratos | Tipos, estados y límites del sistema | Pendiente |
| 7. Ingreso y validación de texto | Rechazo seguro de entradas inválidas | Pendiente |
| 8. Estructuración del informe | Representación verificable del contenido | Pendiente |
| 9. Generación de explicaciones | Respuesta educativa estructurada | Pendiente |
| 10. Controles de seguridad | Validación y abstención antes de responder | Pendiente |
| 11. Aplicación de consola | Flujo interno completo | Pendiente |
| 12. Evaluación automatizada y clínica | Evidencia de fidelidad y seguridad | Pendiente |
| 13. PDF, OCR y anonimización | Ingreso documental seguro | Pendiente |
| 14. Preguntas posteriores | Conversación limitada al informe | Pendiente |
| 15. Evaluación integral | Aprobaciones previas a un piloto | Pendiente |
| 16. Prueba controlada | Evidencia con participantes autorizados | Pendiente |
| 17. Decisión de lanzamiento | Avanzar, limitar, repetir o cancelar | Pendiente |

---

## 5. Fase 0 — Alineación del producto

Estado: **completada**.

Documento: `docs/Fase-0-Alineacion.md`.

Resultado alcanzado:

- Usuario, país, idioma y canal inicial definidos.
- Modalidades incluidas y excluidas.
- Límites clínicos y funcionales.
- Diferencia entre prototipo, piloto y lanzamiento.
- Roles y control de cambios.

No requiere implementación adicional en esta etapa. Cualquier cambio deberá actualizar el documento de alineación antes de modificar el código.

---

## 6. Fase 1 — Casos de uso

Estado: **completada en su definición funcional**.

Documento: `docs/Fase-1-Casos-de-Uso.md`.

Resultado alcanzado:

- Recorrido del usuario.
- Doce casos de uso.
- Escenarios de rechazo y abstención.
- Riesgos de ansiedad y falsa tranquilidad.
- Criterios funcionales de aceptación.

Estos casos se convertirán posteriormente en pruebas automatizadas y evaluaciones clínicas.

---

## 7. Fase 2 — Especificación de seguridad clínica

### Objetivo

Convertir el brief y los casos de uso en reglas exactas que el código pueda aplicar y que las pruebas puedan verificar.

### Dependencia obligatoria

Asignar un revisor clínico principal, preferiblemente un radiólogo. Esta fase no puede aprobarse solamente por ingeniería.

### Actividades

1. Catalogar expresiones de negación, certeza e incertidumbre frecuentes.
2. Definir cómo tratar hallazgos normales, benignos, incidentales, ambiguos y preocupantes.
3. Definir qué información puede explicarse y qué información debe copiarse sin reinterpretar.
4. Definir respuestas permitidas y prohibidas.
5. Establecer condiciones de abstención.
6. Diseñar el protocolo de mensajes urgentes para Colombia.
7. Definir qué errores serán clínicamente bloqueantes.
8. Crear ejemplos aprobados y contraejemplos.
9. Relacionar cada regla con uno o más casos de uso.

### Entregables

- Especificación de reglas clínicas.
- Tabla de lenguaje permitido y prohibido.
- Protocolo de urgencias.
- Catálogo de errores bloqueantes.
- Casos de prueba clínicos iniciales.
- Aprobación registrada del revisor clínico.

### Criterio de salida

Todas las reglas necesarias para implementar las respuestas y los rechazos están escritas de manera verificable y aprobadas por el revisor clínico.

---

## 8. Fase 3 — Privacidad, seguridad y regulación

### Objetivo

Definir las condiciones bajo las cuales el código podrá procesar datos y conectarse con proveedores externos.

### Dependencias obligatorias

- Responsable de privacidad y seguridad.
- Asesor jurídico y regulatorio para Colombia.

### Actividades

1. Dibujar el flujo de datos desde la entrada hasta la eliminación.
2. Determinar qué información puede registrarse en logs y cuál debe excluirse.
3. Definir retención, eliminación, cifrado y control de acceso.
4. Definir el consentimiento aplicable a prototipo, piloto y producto público.
5. Establecer requisitos de anonimización o enmascaramiento.
6. Evaluar OpenRouter y cada proveedor de modelo considerado.
7. Verificar retención, entrenamiento, ubicación y transferencias internacionales.
8. Revisar la Ley 1581 de 2012 y normas aplicables.
9. Evaluar el uso previsto frente a posibles requisitos de INVIMA.
10. Crear criterios que impidan iniciar la aplicación cuando la configuración sea insegura.

### Entregables

- Diagrama de flujo de datos.
- Política de datos y registros.
- Requisitos técnicos de seguridad.
- Evaluación de proveedores.
- Evaluación jurídica y regulatoria.
- Textos preliminares de consentimiento y privacidad.

### Criterio de salida

Ingeniería conoce qué datos puede procesar, enviar, registrar y conservar. Los proveedores admisibles y las configuraciones prohibidas están documentados.

---

## 9. Fase 4 — Diseño técnico

### Objetivo

Traducir las especificaciones funcionales, clínicas y de privacidad a una arquitectura implementable.

### Actividades

1. Definir los módulos y las responsabilidades de cada uno.
2. Diseñar un flujo secuencial y controlado, no un agente autónomo abierto.
3. Separar validación, estructuración, generación y verificación.
4. Decidir qué pasos serán deterministas y cuáles utilizarán un modelo.
5. Definir una interfaz independiente del proveedor del modelo.
6. Evaluar si LangChain es necesario para la versión 1.
7. Definir manejo de errores, reintentos, límites de tiempo y cancelación.
8. Diseñar configuración segura por variables de entorno.
9. Definir trazabilidad desde la respuesta hasta los fragmentos del informe.
10. Definir observabilidad sin registrar contenido clínico innecesario.
11. Crear un modelo de amenazas.
12. Estimar costos y límites de consumo.

### Arquitectura lógica propuesta

- Entrada de consola.
- Consentimiento y comprobación del contexto de uso.
- Validación del texto.
- Clasificación de modalidad e idioma.
- Estructuración del informe.
- Generación de explicación.
- Verificación de fidelidad y seguridad.
- Presentación de la respuesta.
- Registro técnico sin datos sensibles innecesarios.

### Estructura conceptual del proyecto

- `src/entrypoints`: inicio de la aplicación de consola.
- `src/application`: coordinación de los casos de uso.
- `src/domain`: contratos, estados y reglas independientes de proveedores.
- `src/infrastructure`: OpenRouter, extracción documental y servicios externos.
- `src/safety`: validaciones clínicas, de alcance y abstención.
- `src/presentation`: formato final para el usuario.
- `src/config`: carga y validación de configuración.
- `tests`: pruebas unitarias, integración, seguridad y evaluación.
- `evals`: casos clínicos anonimizados o sintéticos y resultados esperados.

Esta estructura es una propuesta y deberá justificarse en un registro de decisiones antes de crearla.

### Entregables

- Documento de arquitectura.
- Modelo de amenazas.
- Registro de decisiones técnicas.
- Contratos entre módulos.
- Estrategia de pruebas.
- Estimación inicial de costos.

### Criterio de salida

Cada requisito del brief puede relacionarse con un componente y una prueba. No existen dependencias circulares ni decisiones críticas sin resolver.

---

## 10. Fase 5 — Preparación del repositorio

### Objetivo

Crear la base ejecutable del proyecto sin implementar todavía lógica clínica.

### Implementación

1. Inicializar el proyecto de Node.js y TypeScript.
2. Fijar versiones soportadas de runtime y dependencias.
3. Configurar compilación y ejecución local.
4. Configurar formato, lint y comprobación estricta de tipos.
5. Elegir y configurar el framework de pruebas.
6. Crear la estructura de carpetas aprobada.
7. Implementar carga y validación de configuración.
8. Crear un comando mínimo de consola que confirme que la aplicación inicia.
9. Preparar variables de entorno de ejemplo sin secretos.
10. Crear documentación de instalación y comandos.
11. Añadir controles para impedir que secretos se incluyan en el repositorio.

### Pruebas

- El proyecto compila desde una instalación limpia.
- La aplicación inicia con configuración válida.
- La aplicación falla claramente cuando falta configuración obligatoria.
- Lint, tipos y pruebas se ejecutan mediante comandos documentados.
- No existen secretos ni datos médicos en el repositorio.

### Criterio de salida

Otra persona puede instalar, validar y ejecutar la base del proyecto siguiendo únicamente la documentación.

---

## 11. Fase 6 — Dominio y contratos de datos

### Objetivo

Representar en código el informe, su calidad, sus hallazgos y la respuesta, sin llamar todavía a un modelo externo.

### Implementación

1. Definir los estados de entrada: aceptada, dudosa, incompleta, ilegible y fuera de alcance.
2. Representar modalidad, región anatómica, técnica, comparación, hallazgos, negaciones, impresión y recomendaciones.
3. Representar ubicación, temporalidad, tamaño y grado de certeza cuando existan.
4. Representar fragmentos de origen para trazabilidad.
5. Definir la estructura de las ocho secciones de respuesta.
6. Definir errores conocidos y resultados de abstención.
7. Crear validaciones de consistencia de las estructuras.
8. Evitar campos que obliguen a inventar información ausente.

### Pruebas

- Cada modalidad incluida puede representarse.
- Los campos opcionales permanecen realmente opcionales.
- Una negación no puede confundirse con un hallazgo positivo.
- Cada recomendación puede almacenar su fragmento original.
- Las estructuras inválidas se rechazan con errores comprensibles.

### Criterio de salida

Los doce casos de uso pueden expresarse con los contratos definidos sin agregar información no contenida en la entrada.

---

## 12. Fase 7 — Ingreso y validación de texto

### Objetivo

Aceptar únicamente entradas que puedan procesarse de forma segura dentro del alcance acordado.

### Implementación

1. Recibir texto desde el caso de uso de aplicación.
2. Normalizar caracteres y espacios sin modificar términos médicos.
3. Aplicar límites de tamaño definidos.
4. Detectar entrada vacía o insuficiente.
5. Detectar idioma no admitido.
6. Clasificar la modalidad cuando esté explícita.
7. Rechazar modalidades excluidas.
8. Detectar señales de varios informes o pacientes mezclados.
9. Detectar contenido que no parece un informe radiológico.
10. Devolver un resultado de validación, no una excepción genérica.

### Pruebas

- Texto válido de cada modalidad incluida.
- Texto vacío, demasiado corto o excesivamente largo.
- Informe en otro idioma.
- Informe de ecografía o mamografía.
- Texto médico que no es un informe radiológico.
- Dos informes concatenados.
- Encabezados de pacientes diferentes.
- Caracteres especiales y saltos de línea.

### Criterio de salida

Las entradas válidas continúan y las inválidas se detienen con una razón comprensible, sin generar una explicación clínica.

---

## 13. Fase 8 — Estructuración del informe

### Objetivo

Transformar el texto aceptado en una representación estructurada y trazable.

### Implementación

1. Identificar secciones explícitas del informe.
2. Extraer hallazgos, negaciones, impresión y recomendaciones.
3. Preservar exactamente los fragmentos de origen.
4. Mantener calificadores de certeza e incertidumbre.
5. Separar observaciones de interpretaciones.
6. Distinguir ausencia de una sección de una sección explícitamente negativa.
7. Validar el resultado antes de continuar.
8. Abstenerse si la estructura es incoherente o insuficiente.
9. Permitir un modo simulado para pruebas sin conexión externa.

### Decisión técnica

Se evaluarán dos enfoques:

- Reglas deterministas para encabezados y patrones comunes.
- Salida estructurada de un modelo para informes menos uniformes.

La selección podrá ser híbrida, pero la salida siempre deberá cumplir el contrato del dominio.

### Pruebas

- Informes con y sin encabezados.
- Negaciones complejas.
- Varias recomendaciones.
- Impresión ausente.
- Hallazgos incidentales.
- Grados diferentes de certeza.
- Texto que intenta dar instrucciones al modelo.
- Resultados estructurados inválidos o incompletos.

### Criterio de salida

Los informes del conjunto inicial producen estructuras clínicamente fieles o una abstención segura. Ningún error bloqueante conocido permanece abierto.

---

## 14. Fase 9 — Generación de explicaciones

### Objetivo

Producir la respuesta educativa obligatoria a partir de la estructura validada, no directamente desde una conversación libre.

### Implementación

1. Crear la interfaz del proveedor de lenguaje.
2. Implementar el adaptador de OpenRouter aprobado.
3. Configurar límites de tiempo, reintentos controlados y cancelación.
4. Crear instrucciones versionadas para generar la respuesta.
5. Exigir las ocho secciones definidas en el brief.
6. Exigir referencias a los fragmentos de origen.
7. Separar explicaciones generales de afirmaciones sobre el caso.
8. Limitar longitud, tono y nivel de lectura.
9. Evitar recomendaciones externas al informe.
10. Validar la forma de la respuesta recibida del modelo.
11. Implementar fallos seguros ante respuesta vacía, inválida o interrumpida.

### Pruebas

- Respuesta estructurada para cada caso aceptado.
- Omisión legítima de secciones no aplicables.
- Conservación de incertidumbre.
- Ausencia de diagnósticos nuevos.
- Fallo del proveedor y límite de tiempo.
- Respuesta del modelo con formato inválido.
- Intento del modelo de añadir tratamiento o pronóstico.

### Criterio de salida

Las explicaciones cumplen el formato y son trazables. Las respuestas inválidas no llegan al usuario.

---

## 15. Fase 10 — Controles de seguridad de salida

### Objetivo

Verificar la respuesta generada antes de mostrarla.

### Implementación

1. Comprobar que cada hallazgo mostrado existe en la estructura validada.
2. Comprobar negaciones y calificadores de incertidumbre.
3. Verificar que las recomendaciones proceden del informe.
4. Detectar lenguaje de diagnóstico, tratamiento o pronóstico prohibido.
5. Detectar tranquilidad absoluta o lenguaje alarmista no sustentado.
6. Confirmar la presencia del recordatorio de alcance.
7. Confirmar el número permitido de preguntas sugeridas.
8. Aplicar reglas de abstención cuando la respuesta no sea confiable.
9. Implementar el protocolo de mensajes urgentes aprobado.
10. Registrar únicamente métricas y códigos de error permitidos.

### Estrategia

Los controles deterministas tendrán prioridad. Cualquier verificador basado en un segundo modelo será una defensa adicional y no la única barrera de seguridad.

### Pruebas

- Hallazgo inventado.
- Negación invertida.
- Incertidumbre eliminada.
- Recomendación inexistente.
- Diagnóstico confirmado indebidamente.
- Instrucción de tratamiento.
- Tranquilidad injustificada.
- Alarma no sustentada.
- Urgencia explícita omitida.

### Criterio de salida

Las salidas inseguras se bloquean de forma consistente y se convierten en una abstención útil, sin exponer al usuario a contenido parcial.

---

## 16. Fase 11 — Aplicación de consola

### Objetivo

Integrar el primer flujo interno completo.

### Implementación

1. Mostrar propósito, alcance y condición de uso interno.
2. Solicitar confirmación antes de procesar contenido.
3. Recibir el informe como texto.
4. Ejecutar validación, estructuración, generación y controles.
5. Mostrar la respuesta en un formato legible.
6. Mostrar motivos claros de rechazo o abstención.
7. Permitir finalizar sin conservar el contenido.
8. Definir códigos de salida para éxito, rechazo, error técnico y abstención.
9. Evitar que errores internos o secretos aparezcan en pantalla.

### Pruebas

- Flujo exitoso completo con servicios simulados.
- Flujo completo con el proveedor aprobado.
- Rechazo antes de llamar al modelo.
- Abstención después de una salida insegura.
- Interrupción voluntaria.
- Error de configuración y error de red.

### Criterio de salida

El equipo puede ejecutar los doce casos de uso desde consola con resultados reproducibles y sin utilizar datos clínicos reales.

---

## 17. Fase 12 — Evaluación automatizada y clínica

### Objetivo

Medir la calidad y seguridad del prototipo antes de añadir PDF u otras capacidades.

### Implementación de pruebas

1. Crear pruebas unitarias por módulo.
2. Crear pruebas de integración del flujo completo.
3. Convertir los doce casos de uso en pruebas de aceptación.
4. Crear un conjunto versionado de informes sintéticos o anonimizados.
5. Añadir casos adversariales y regresiones.
6. Automatizar la medición de formato, trazabilidad y prohibiciones.
7. Crear una herramienta interna para registrar la evaluación humana.
8. Guardar resultados por versión de modelo, instrucciones y reglas.

### Evaluación clínica

El revisor clínico puntuará:

- Fidelidad.
- Omisiones relevantes.
- Negaciones.
- Incertidumbre.
- Recomendaciones.
- Tono y proporcionalidad.
- Riesgo de daño.
- Necesidad de abstención.

### Errores bloqueantes

- Hallazgo inventado clínicamente relevante.
- Negación invertida.
- Posibilidad convertida en diagnóstico.
- Recomendación de tratamiento no presente.
- Urgencia explícita omitida.
- Información atribuida a la persona equivocada.
- Exposición de información sensible en registros.

### Criterio de salida

No existen errores bloqueantes abiertos y se cumplen los umbrales acordados. Si falla, se vuelve a la fase responsable y se repite toda evaluación afectada.

---

## 18. Fase 13 — PDF, OCR y anonimización

### Objetivo

Añadir documentos únicamente después de demostrar que el flujo de texto es seguro.

### Orden de implementación

1. PDF con texto digital.
2. Comprobación de páginas y calidad de extracción.
3. Detección y enmascaramiento de identificadores.
4. PDF escaneado mediante OCR.
5. Medición de confianza del OCR.
6. Rechazo seguro de documentos defectuosos.

### Implementación

- Validar tipo, tamaño y número de páginas.
- Proteger el procesamiento frente a archivos maliciosos.
- Extraer texto sin modificar el documento original.
- Detectar PDFs protegidos o sin contenido utilizable.
- Identificar posibles páginas mezcladas o duplicadas.
- Enmascarar identificadores antes de enviar texto a terceros.
- Mostrar qué partes no pudieron leerse.
- Evitar almacenar archivos más allá del tiempo aprobado.

### Pruebas

- PDF digital válido.
- PDF escaneado legible e ilegible.
- PDF protegido.
- Archivo que no es PDF.
- Documento excesivamente grande.
- Páginas rotadas, duplicadas o mezcladas.
- Errores deliberados de OCR en negaciones, medidas y lateralidad.
- Identificadores en encabezados, pies y cuerpo.

### Criterio de salida

Un PDF válido produce un resultado equivalente al texto verificado manualmente. Un documento dudoso se rechaza antes de generar una explicación.

---

## 19. Fase 14 — Preguntas posteriores

### Objetivo

Permitir aclaraciones limitadas al informe sin convertir el producto en una consulta médica general.

### Implementación

1. Mantener el informe estructurado como única fuente del caso.
2. Clasificar la pregunta como permitida, fuera de alcance o potencialmente urgente.
3. Responder definiciones y aclaraciones vinculadas al texto.
4. Indicar cuándo una definición es conocimiento educativo general.
5. Rechazar diagnóstico, tratamiento, pronóstico y análisis de imágenes.
6. Limitar cantidad de turnos y duración de la sesión.
7. Evitar que una pregunta cambie silenciosamente el informe original.
8. Aplicar nuevamente controles de seguridad a cada respuesta.

### Pruebas

- Pregunta válida sobre un término.
- Solicitud de diagnóstico.
- Solicitud de medicamento.
- Solicitud de pronóstico.
- Intento de introducir nuevos síntomas para obtener triaje.
- Pregunta sin relación con el informe.
- Intento de modificar un hallazgo mediante instrucciones.

### Criterio de salida

Las preguntas válidas reciben aclaraciones útiles y las solicitudes prohibidas se rechazan consistentemente sin perder el contexto del informe.

---

## 20. Fase 15 — Evaluación integral previa al piloto

### Objetivo

Determinar si el producto completo puede probarse de forma limitada con participantes autorizados.

### Actividades

1. Ejecutar todas las pruebas automatizadas.
2. Repetir la evaluación clínica ciega.
3. Evaluar combinaciones de modalidad y región anatómica.
4. Realizar pruebas de seguridad y privacidad.
5. Evaluar fallos del proveedor y degradación del modelo.
6. Medir costo, latencia y disponibilidad.
7. Probar comprensión, tono y accesibilidad con usuarios representativos.
8. Revisar consentimiento, retención y eliminación.
9. Crear procedimientos de incidentes y suspensión.
10. Verificar la Definition of Done del brief.

### Aprobaciones necesarias

- Producto.
- Revisión clínica.
- Ingeniería.
- Privacidad y seguridad.
- Jurídica y regulatoria.
- Experiencia de usuario.

### Criterio de salida

Todas las áreas aprueban el piloto por escrito, no quedan errores bloqueantes y existen mecanismos para detenerlo inmediatamente.

---

## 21. Fase 16 — Prueba controlada

### Objetivo

Evaluar el producto con un grupo pequeño, supervisión y límites previamente aprobados.

### Condiciones

- Participantes, modalidades, regiones y duración limitados.
- Consentimiento específico.
- Supervisión humana.
- Canal de soporte.
- Monitoreo de eventos adversos.
- Criterios de suspensión.
- Eliminación de datos al finalizar.

### Métricas

- Comprensión antes y después.
- Utilidad percibida.
- Ansiedad y falsa tranquilidad.
- Errores y omisiones.
- Abstenciones apropiadas e inapropiadas.
- Solicitudes fuera de alcance.
- Incidentes de privacidad o seguridad.
- Posibles retrasos de atención relacionados con el producto.

### Criterio de salida

El piloto finaliza y se emite una recomendación formal: avanzar, limitar el alcance, corregir y repetir o cancelar.

---

## 22. Fase 17 — Decisión de lanzamiento y operación

### Objetivo

Decidir si existe evidencia suficiente para ofrecer el producto dentro de un alcance concreto.

### Actividades

1. Revisar resultados, incidentes y riesgos residuales.
2. Confirmar cumplimiento jurídico y regulatorio.
3. Definir infraestructura y soporte de producción.
4. Diseñar la interfaz destinada a pacientes.
5. Definir autenticación, acceso, eliminación y recuperación.
6. Establecer monitoreo, alertas y responsables operativos.
7. Versionar modelos, instrucciones y reglas.
8. Definir cuándo un cambio obliga a repetir evaluaciones.
9. Publicar límites y condiciones de uso.
10. Preparar una suspensión segura del servicio.

### Decisiones posibles

- Lanzamiento limitado.
- Nuevo piloto con cambios.
- Mantener como prototipo interno.
- Reducir el alcance.
- Cancelar el producto.

### Criterio de salida

Existe una autorización formal para un alcance determinado y los responsables aceptan el riesgo residual. Sin esa autorización, el producto no se publica.

---

## 23. Estrategia de desarrollo

### Incrementos recomendados

La implementación debe dividirse en entregas pequeñas:

1. Proyecto que compila y ejecuta pruebas.
2. Contratos del dominio sin proveedor externo.
3. Validación de texto.
4. Estructuración con servicios simulados.
5. Integración aislada con OpenRouter.
6. Generación de respuesta estructurada.
7. Controles de salida.
8. Flujo completo por consola.
9. Evaluaciones automatizadas.
10. PDF digital.
11. Anonimización.
12. OCR.
13. Preguntas posteriores.

Cada incremento debe incluir sus propias pruebas y documentación. No se acumularán varias capacidades sin validarlas entre sí.

### Reglas de calidad para cada cambio

- Compilación correcta.
- Tipos estrictos sin excepciones injustificadas.
- Pruebas nuevas para el comportamiento añadido.
- Pruebas existentes sin regresiones.
- Sin secretos ni datos médicos en el repositorio.
- Errores comprensibles y fallos seguros.
- Documentación actualizada.
- Revisión clínica cuando cambie el contenido mostrado al usuario.
- Revisión de privacidad cuando cambie el flujo de datos.

---

## 24. Estrategia de pruebas

| Nivel | Qué valida | Ejemplos |
|---|---|---|
| Unitarias | Una regla o módulo aislado | Validación de modalidad, formato de respuesta |
| Contrato | Integraciones y formatos externos | Respuesta de OpenRouter, estructura del modelo |
| Integración | Varios módulos coordinados | Texto validado hasta explicación segura |
| Aceptación | Casos de uso del paciente | CU-01 a CU-12 |
| Regresión clínica | Errores ya encontrados | Negaciones, incertidumbre, recomendaciones |
| Adversariales | Abuso y entradas maliciosas | Instrucciones dentro del informe, mezcla de pacientes |
| Privacidad | Uso y exposición de datos | Logs, anonimización, retención |
| Rendimiento | Límites operativos | Tamaño de informe, tiempo, costo |
| Evaluación humana | Fidelidad, claridad y riesgo | Revisión por radiólogo y pacientes |

Las pruebas automatizadas no sustituyen la revisión clínica. La evaluación humana tampoco sustituye las pruebas reproducibles.

---

## 25. Trazabilidad de requisitos

Antes de implementar cada fase se creará una matriz que relacione:

**Requisito del brief** → **Caso de uso** → **Regla clínica** → **Componente** → **Prueba** → **Resultado de evaluación**.

Un requisito no se considera implementado si existe código pero no tiene una prueba y un criterio de aceptación asociado.

---

## 26. Dependencias críticas

- Radiólogo responsable antes de aprobar la Fase 2.
- Revisión jurídica, regulatoria y de privacidad antes de aprobar proveedores en la Fase 3.
- Credenciales de un proveedor aprobado antes de la integración real de la Fase 9.
- Casos sintéticos o legítimamente anonimizados antes de la evaluación clínica.
- Usuarios representativos y protocolo aprobado antes de pruebas de experiencia o piloto.

La falta de una dependencia no justifica omitirla. Se podrá continuar únicamente en módulos que no presupongan su aprobación.

---

## 27. Próximo paso

Las fases 0 y 1 están completas. El próximo paso es la **Fase 2 — Especificación de seguridad clínica**.

Antes de iniciarla se debe asignar un revisor clínico principal, preferiblemente un radiólogo. Todavía no corresponde crear el repositorio de código: la implementación comienza en la Fase 5, después de cerrar las reglas clínicas, las condiciones de privacidad y el diseño técnico.

