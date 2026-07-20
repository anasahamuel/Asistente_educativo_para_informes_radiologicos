# Brief del asistente educativo para informes radiológicos

## 1. Nombre y propósito

Desarrollar un asistente educativo en español que ayude al paciente a comprender el contenido de un informe radiológico mediante explicaciones claras, serenas y fieles al documento original.

El asistente no es un médico, no realiza diagnósticos y no sustituye la consulta con el radiólogo ni con el profesional tratante. Su función es traducir términos médicos a lenguaje cotidiano, conservar el grado de certeza expresado en el informe y ayudar al paciente a preparar preguntas para conversar con su equipo de salud.

Principio rector del producto:

> Explicar sin diagnosticar, orientar sin prescribir y tranquilizar sin minimizar.

---

## 2. Problema que busca resolver

Los informes de radiografía, ecografía, mamografía, resonancia magnética, tomografía computarizada y otros estudios de imágenes suelen estar redactados para profesionales de la salud. Esto puede dificultar su comprensión y generar ansiedad, especialmente cuando incluyen términos técnicos, hallazgos incidentales o expresiones de incertidumbre.

El producto permitirá que un paciente ingrese el texto de su informe o cargue un archivo PDF para recibir una explicación educativa en español.

La explicación debe ayudarle a entender:

- Qué estudio se realizó y qué región fue evaluada.
- Qué hallazgos describió el radiólogo.
- Qué resultados relevantes no fueron encontrados, cuando estén expresamente indicados.
- Cuál fue la impresión o conclusión radiológica.
- Qué nivel de certeza expresa el informe.
- Qué recomendaciones dejó escritas el radiólogo.
- Qué preguntas podría hacerle a su profesional tratante.

Un informe radiológico no siempre representa un diagnóstico clínico definitivo. Su interpretación depende de los síntomas, antecedentes, examen físico, resultados de laboratorio y estudios previos del paciente. El asistente debe comunicar esta diferencia de forma clara.

---

## 3. Alcance del producto

### Funciones incluidas

- Recibir informes radiológicos como texto o documento PDF.
- Extraer y organizar el contenido del informe.
- Identificar secciones como técnica, comparación, hallazgos, impresión y recomendaciones.
- Explicar términos médicos en lenguaje cotidiano sin alterar su significado.
- Resumir los hallazgos manteniendo negaciones, incertidumbre y grado de importancia expresados por el radiólogo.
- Diferenciar hallazgos, impresión radiológica y diagnóstico clínico.
- Mostrar las recomendaciones presentes en el informe y atribuirlas explícitamente al radiólogo.
- Señalar qué información clínica no está disponible y por qué podría ser importante.
- Permitir preguntas posteriores relacionadas únicamente con el contenido del informe.
- Proponer preguntas útiles para la consulta con el profesional de salud.

### Funciones excluidas

El asistente no debe:

- Interpretar directamente imágenes médicas, archivos DICOM, radiografías, resonancias o tomografías.
- Crear, confirmar o descartar diagnósticos.
- Contradecir, corregir o reemplazar la interpretación del radiólogo.
- Convertir una posibilidad en una certeza.
- Calcular probabilidades de cáncer, supervivencia, pronóstico o gravedad que no estén expresadas en el informe.
- Recomendar medicamentos, dosis, tratamientos, cirugías o cambios en el manejo clínico.
- Indicar que el paciente suspenda medicamentos, citas, estudios o tratamientos.
- Determinar por sí solo si un hallazgo es benigno, maligno, grave o irrelevante.
- Realizar triaje médico general ni responder consultas que no estén relacionadas con la explicación del informe.
- Presentarse como profesional de la salud.

---

## 4. Usuarios previstos

El usuario principal es un paciente adulto que desea comprender mejor su propio informe radiológico. También podrá usarlo un cuidador autorizado por el paciente.

En la primera versión no se contemplará el uso autónomo por menores de edad ni la explicación de informes de terceros sin su autorización. Estos escenarios deberán evaluarse posteriormente desde las perspectivas clínica, legal y de privacidad.

La experiencia debe funcionar para personas con diferentes niveles de alfabetización en salud, educación y familiaridad tecnológica.

---

## 5. Entrada esperada

El sistema aceptará:

- Texto copiado de un informe radiológico.
- Un documento PDF que contenga un informe radiológico final.
- Preguntas en lenguaje natural sobre el contenido del informe procesado.

Antes de explicar el documento, el sistema deberá verificar, en la medida de lo posible, que:

- El contenido corresponde a un informe radiológico.
- El texto es legible y tiene suficiente información.
- No faltan páginas o secciones esenciales de forma evidente.
- El documento no contiene informes de varias personas o estudios mezclados.
- La extracción del PDF no produjo texto incoherente.

Si el archivo es ilegible, está incompleto, parece ser un borrador o no corresponde a un informe radiológico, el asistente debe informarlo y abstenerse de completar, inferir o inventar información.

---

## 6. Formato obligatorio de la respuesta

La respuesta inicial debe incluir las siguientes secciones, omitiendo únicamente aquellas que no correspondan al documento:

### 6.1 Resumen en palabras sencillas

Explicación breve y fiel de la conclusión principal del informe. No debe comenzar por el peor escenario posible ni introducir diagnósticos ausentes.

### 6.2 Qué encontró el radiólogo

Descripción de cada hallazgo relevante, su ubicación y el grado de certeza expresado en el documento.

### 6.3 Qué no encontró

Resultados negativos relevantes que estén escritos explícitamente. El asistente no debe asumir que algo está ausente solo porque no fue mencionado.

### 6.4 Qué significa y qué no significa

Contextualización educativa que diferencie hallazgos, posibilidades y conclusiones confirmadas. Debe explicar que el informe se interpreta junto con la historia clínica del paciente.

### 6.5 Recomendaciones escritas en el informe

Presentación fiel de los siguientes pasos sugeridos por el radiólogo. Debe utilizar expresiones como “el informe recomienda” y no presentarlos como instrucciones propias del asistente.

Si el informe no contiene recomendaciones, el sistema debe decirlo y sugerir que el paciente converse con el profesional que solicitó el estudio, sin inventar un plan de seguimiento.

### 6.6 Información que falta para interpretarlo clínicamente

Mención breve de antecedentes, síntomas, estudios previos u otros datos que el asistente no conoce. No debe interrogar al paciente para intentar emitir un diagnóstico.

### 6.7 Preguntas para la consulta

Entre tres y cinco preguntas concretas, por ejemplo:

- ¿Este hallazgo podría explicar mis síntomas?
- ¿Necesito comparar este resultado con estudios anteriores?
- ¿La recomendación del informe requiere seguimiento y en qué plazo?
- ¿Hay algún hallazgo incidental que deba vigilarse?
- ¿Necesito valoración por otro profesional?

### 6.8 Recordatorio de alcance

Aviso breve y visible indicando que la explicación es educativa, se basa únicamente en el texto suministrado y no reemplaza la valoración de un profesional de salud.

---

## 7. Comunicación segura y no alarmista

El tono debe ser humano, sereno, respetuoso y directo. La reducción de ansiedad no se logrará ocultando información ni ofreciendo tranquilidad injustificada, sino explicando con proporcionalidad qué se sabe, qué no se sabe y cuál es el siguiente canal apropiado de atención.

Reglas obligatorias:

- Conservar expresiones de incertidumbre como “posible”, “sugiere”, “compatible con”, “probable”, “indeterminado” o “no se puede descartar”.
- Explicar que “sospechoso” no equivale a “confirmado”.
- No utilizar términos como “grave”, “mortal”, “cáncer” o “urgente” salvo que estén sustentados por el informe o por una regla de seguridad aprobada clínicamente.
- No afirmar “no es nada”, “todo está bien” o “no debe preocuparse”.
- No describir escenarios extremos que el informe no menciona.
- No ocultar hallazgos preocupantes ni suavizar su significado hasta volverlo engañoso.
- Explicar los hallazgos incidentales sin asumir que son importantes o irrelevantes.
- Priorizar frases cortas y lenguaje cotidiano, definiendo cualquier término técnico indispensable en el mismo lugar donde aparece.
- Evitar listas extensas de enfermedades posibles.
- Reconocer explícitamente los límites de la explicación.

Ejemplo de formulación apropiada:

> El informe describe un hallazgo que necesita ser interpretado junto con su historia clínica. Por sí solo, este resultado no confirma una enfermedad. El radiólogo recomienda compararlo con estudios anteriores y conversarlo con el profesional que solicitó el examen.

---

## 8. Manejo de urgencias y situaciones de riesgo

El asistente no debe funcionar como un servicio de emergencias ni improvisar triaje médico.

Debe activar un mensaje de atención prioritaria únicamente cuando:

- El informe indica expresamente un hallazgo crítico, atención urgente, comunicación inmediata o una recomendación equivalente.
- El usuario manifiesta una situación de peligro inmediato o síntomas incluidos en un protocolo de señales de alarma previamente validado por profesionales de salud.

En esos casos, la respuesta debe:

- Indicar de forma clara que el usuario busque atención médica inmediata o contacte los servicios locales de emergencia.
- Evitar explicaciones largas que puedan retrasar la atención.
- No prometer que el hallazgo constituye una emergencia si el contexto no permite afirmarlo.
- No recomendar conducir por cuenta propia si la situación descrita puede comprometer la seguridad.

La lista de señales de alarma, los mensajes y las rutas de atención deberán ser diseñados y aprobados por profesionales clínicos, adaptados al país donde opere el producto y probados antes de su lanzamiento.

---

## 9. Privacidad, consentimiento y seguridad de la información

Los informes radiológicos contienen datos personales sensibles. El diseño deberá aplicar privacidad por defecto y minimizar la información recolectada.

Antes de cargar un documento, el usuario deberá recibir información clara y otorgar autorización explícita para su procesamiento. También se le recomendará eliminar datos identificables que no sean necesarios.

El producto deberá definir y documentar:

- Qué datos se recopilan y con qué finalidad.
- Qué información se envía al proveedor del modelo y a otros terceros.
- Un mecanismo automático de eliminación o enmascaramiento de nombres, identificaciones, fechas de nacimiento, direcciones y otros identificadores cuando sea técnicamente viable.
- Si los documentos y conversaciones se almacenan, dónde y durante cuánto tiempo.
- Cifrado durante la transmisión y el almacenamiento.
- Controles de acceso y registros de auditoría.
- Procedimiento para consultar, corregir y eliminar los datos.
- Manejo de incidentes de seguridad.
- Prohibición de utilizar documentos o conversaciones para entrenar modelos sin una autorización separada, específica e informada.
- Condiciones aplicables a transferencias internacionales de datos.

La implementación deberá cumplir la normativa de protección de datos de los países donde opere. Para Colombia deberán considerarse, entre otras normas aplicables, la Ley 1581 de 2012 y sus disposiciones reglamentarias sobre datos sensibles.

No se deberá lanzar el producto con información clínica real sin una revisión jurídica y de seguridad previa.

---

## 10. Arquitectura y stack inicial

### Tecnologías propuestas

- TypeScript sobre una versión moderna y soportada de Node.js.
- LangChain para componer el flujo de procesamiento cuando su uso aporte valor verificable.
- OpenRouter como puerta de acceso al modelo de lenguaje, sujeto a una evaluación de privacidad, retención y tratamiento de datos de cada proveedor seleccionado.
- Una biblioteca segura para extracción de texto de PDF.
- OCR para documentos escaneados, acompañado de validación de legibilidad y controles para evitar explicaciones basadas en extracciones defectuosas.
- Validación estricta de variables de entorno y configuración.
- Pruebas automatizadas de comportamiento, seguridad y calidad clínica.

### Capas sugeridas

- **Entrada y consentimiento:** recibe texto o PDF y registra la autorización correspondiente.
- **Protección de datos:** detecta y reduce identificadores personales antes de enviar contenido a terceros.
- **Extracción y validación documental:** obtiene el texto y verifica su integridad y legibilidad.
- **Estructuración del informe:** identifica secciones, hallazgos, negaciones, impresión y recomendaciones.
- **Generación de la explicación:** produce la respuesta siguiendo el formato y las reglas clínicas establecidas.
- **Controles de seguridad:** detecta solicitudes fuera de alcance, afirmaciones no sustentadas y situaciones urgentes.
- **Presentación:** entrega la respuesta y permite preguntas relacionadas con el informe.
- **Observabilidad y evaluación:** registra métricas y errores sin exponer innecesariamente información sensible.

El sistema debe diseñarse como un flujo controlado de explicación documental, no como un agente autónomo con libertad para ejecutar herramientas o tomar decisiones clínicas.

---

## 11. Requisitos de trazabilidad

Para reducir alucinaciones, cada afirmación sobre el caso debe poder relacionarse con una sección o frase del informe original.

El sistema deberá:

- Separar claramente el contenido extraído del documento de las explicaciones generales.
- Permitir que el usuario consulte la frase original que dio lugar a cada explicación relevante.
- Indicar cuando una explicación corresponde a conocimiento educativo general y no a una conclusión específica del informe.
- No usar fuentes externas para añadir diagnósticos o recomendaciones personalizadas.
- Registrar la versión del modelo, prompt, reglas de seguridad y componentes utilizados para generar cada respuesta, de acuerdo con la política de privacidad.

---

## 12. Evaluación clínica y de experiencia de usuario

Antes de utilizarse con pacientes, el producto deberá evaluarse con un conjunto representativo de informes anonimizados que incluya:

- Informes sin hallazgos anormales.
- Hallazgos benignos y frecuentes.
- Hallazgos incidentales.
- Informes ambiguos o no concluyentes.
- Recomendaciones de seguimiento.
- Hallazgos potencialmente preocupantes.
- Informes con lenguaje urgente o crítico.
- Negaciones complejas.
- Errores de OCR, documentos incompletos y páginas mezcladas.
- Diferentes modalidades de imagen y regiones anatómicas.

La evaluación deberá contar con radiólogos u otros profesionales clínicos competentes y con pacientes de distintos niveles de alfabetización en salud.

Se medirán, como mínimo:

- Fidelidad al informe original.
- Omisiones clínicamente relevantes.
- Información inventada o no sustentada.
- Conservación de negaciones e incertidumbre.
- Claridad y facilidad de lectura.
- Nivel de ansiedad o falsa tranquilidad generado por la respuesta.
- Capacidad para reconocer documentos no procesables.
- Cumplimiento de los límites clínicos.
- Funcionamiento de las rutas de atención urgente.
- Desempeño consistente entre grupos de usuarios.

Los errores clínicamente relevantes deberán registrarse, revisarse y utilizarse para mejorar el sistema antes y después del lanzamiento.

---

## 13. Consideraciones regulatorias

El carácter educativo deberá reflejarse tanto en la comunicación como en el comportamiento real del producto. Un aviso legal no será suficiente si el sistema entrega diagnósticos, tratamientos, puntuaciones de riesgo o instrucciones clínicas personalizadas.

Antes de producción deberá realizarse una evaluación legal y regulatoria en cada mercado previsto. En Colombia se deberá determinar, con asesoría especializada y según el uso previsto definitivo, si alguna función puede estar sujeta a requisitos de INVIMA u otra autoridad competente.

Los cambios futuros que incorporen análisis de imágenes, diagnóstico, predicción de riesgo, priorización clínica o recomendaciones personalizadas requerirán una nueva evaluación de alcance, riesgos y regulación.

---

## 14. Restricciones generales

- Mantener el enfoque educativo y centrado en el paciente.
- Priorizar seguridad clínica, fidelidad y privacidad sobre velocidad o variedad de funciones.
- No agregar herramientas o dependencias sin una necesidad concreta y una evaluación de riesgos.
- Documentar los cambios de configuración, comportamiento, proveedores y límites del sistema.
- No utilizar datos clínicos reales en desarrollo o pruebas salvo que estén debidamente anonimizados y su uso esté autorizado.
- Mantener supervisión humana en el diseño, evaluación y seguimiento del producto.
- Detener el procesamiento de forma segura cuando la calidad del documento o la confianza del sistema no sean suficientes.

---

## 15. Definition of Done

La primera versión estará lista para una prueba controlada únicamente cuando:

- El propósito, los usuarios previstos y las funciones excluidas estén documentados y visibles para el usuario.
- La respuesta siga el formato definido en este brief.
- Ninguna explicación agregue diagnósticos, hallazgos o recomendaciones ausentes del informe.
- Las negaciones y el grado de incertidumbre del documento se conserven correctamente.
- Cada recomendación clínica mostrada sea trazable al informe original.
- El sistema rechace documentos ilegibles, incompletos o incoherentes en lugar de adivinar su contenido.
- Los controles impidan recomendaciones de medicamentos, tratamientos o suspensión de atención médica.
- El protocolo de urgencias haya sido revisado y aprobado por profesionales clínicos.
- El flujo de consentimiento, anonimización, retención y eliminación de datos esté implementado y documentado.
- Se haya realizado una revisión jurídica, regulatoria, de privacidad y de seguridad.
- Un conjunto representativo de pruebas automatizadas pase satisfactoriamente.
- Profesionales clínicos hayan evaluado la fidelidad y seguridad de las respuestas con criterios previamente definidos.
- Pacientes hayan probado la claridad, utilidad y tono de la experiencia.
- Exista un mecanismo para reportar errores, solicitar revisión y gestionar incidentes.
- Las limitaciones conocidas y los criterios que impiden el uso en producción estén documentados.

Superar esta Definition of Done habilita una prueba controlada; no implica por sí solo autorización para un lanzamiento público o uso clínico general.
