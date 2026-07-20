# Fase 0 — Alineación y cierre del alcance

## 1. Resultado de la fase

Este documento establece el alcance de la primera versión del asistente educativo para informes radiológicos. Su objetivo es evitar que el producto crezca hacia diagnóstico, tratamiento, interpretación de imágenes o atención médica general.

La primera versión será un prototipo interno en español, operado desde consola y evaluado exclusivamente con informes sintéticos o debidamente anonimizados.

Estado de la fase: **completada**.

La aprobación de esta fase no autoriza el uso con pacientes, información clínica real ni un lanzamiento público.

---

## 2. Declaración de alcance de la versión 1

### Propósito

La versión 1 recibirá el texto de un informe radiológico final y producirá una explicación educativa en español que:

- Resuma el contenido en palabras sencillas.
- Explique los hallazgos descritos por el radiólogo.
- Preserve negaciones y expresiones de incertidumbre.
- Diferencie el informe radiológico de un diagnóstico clínico definitivo.
- Reproduzca únicamente las recomendaciones escritas en el informe.
- Proponga preguntas para conversar con el profesional tratante.
- Permita relacionar las explicaciones relevantes con el texto original.
- Se abstenga de responder cuando el contenido sea insuficiente, incoherente o esté fuera del alcance.

### Usuario inicial

El usuario previsto es un paciente adulto en Colombia que busca comprender su propio informe radiológico.

Durante el prototipo interno, el sistema será utilizado únicamente por integrantes autorizados del proyecto y revisores designados. No estará disponible directamente para pacientes.

### Mercado e idioma

- País inicial: Colombia.
- Idioma de la interfaz y las respuestas: español.
- Idioma aceptado para el informe en la versión 1: español.
- Un informe total o parcialmente escrito en otro idioma será rechazado con una explicación clara. La traducción de informes queda para una versión posterior.

### Canal inicial

El prototipo funcionará mediante consola para evaluación interna. La interfaz para pacientes se diseñará después de validar el comportamiento básico y las políticas de seguridad.

### Tipo de entrada inicial

- La versión inicial recibirá texto copiado o suministrado como caso de prueba.
- La carga de PDF, la extracción automática y el OCR no forman parte de esta fase inicial de desarrollo.
- El soporte para PDF se considerará únicamente después de validar el prototipo basado en texto.
- No se recibirán ni procesarán imágenes médicas o archivos DICOM.

### Modalidades radiológicas incluidas

La versión 1 se limitará a informes escritos de:

- Radiografía convencional.
- Tomografía computarizada.
- Resonancia magnética.

Esta selección permite evaluar diferentes estilos y niveles de complejidad sin abarcar desde el comienzo todas las especialidades de imágenes diagnósticas.

Quedan para versiones posteriores la ecografía, mamografía, densitometría, medicina nuclear, PET, radiología intervencionista y demás modalidades no enumeradas.

### Regiones anatómicas

No se limitarán regiones anatómicas en el prototipo interno, pero el conjunto de evaluación deberá identificar claramente cuáles fueron probadas. Una región no representada en dicho conjunto no podrá considerarse validada para una prueba con usuarios.

---

## 3. Elementos fuera del alcance

La versión 1 no incluirá:

- Diagnóstico, confirmación o descarte de enfermedades.
- Interpretación directa de imágenes médicas.
- Análisis de archivos DICOM.
- Recomendaciones de medicamentos, tratamientos, cirugías o cambios de manejo.
- Cálculo de pronóstico, gravedad, supervivencia o probabilidad de cáncer.
- Triaje médico general.
- Integración con historias clínicas, aseguradoras, hospitales o portales de pacientes.
- Procesamiento de informes en idiomas diferentes al español.
- Uso autónomo por menores de edad.
- Uso por cuidadores o familiares en nombre del paciente.
- Explicación de informes de terceras personas.
- Conservación permanente de documentos o conversaciones.
- Entrenamiento de modelos con información aportada por los usuarios.
- Acceso público o uso clínico rutinario.
- Sustitución de la consulta con el profesional tratante.

Si durante el proyecto se propone incorporar uno de estos elementos, deberá registrarse como cambio de alcance y revisarse su impacto clínico, jurídico, de privacidad, seguridad y regulación antes de aceptarlo.

---

## 4. Decisión sobre cuidadores autorizados

Los cuidadores autorizados no estarán incluidos en la versión 1.

La razón es que su inclusión requiere definir cómo se verifica la autorización del paciente, cómo se informa el consentimiento y qué responsabilidades existen al explicar datos de salud a un tercero.

Esta funcionalidad podrá evaluarse después de la revisión jurídica y de privacidad, sin modificar retrospectivamente el alcance de la versión 1.

---

## 5. Niveles de madurez del producto

### Prototipo interno

Herramienta utilizada exclusivamente por el equipo y revisores autorizados para comprobar comportamiento, seguridad y calidad.

Condiciones:

- Funciona inicialmente por consola.
- Utiliza datos sintéticos o debidamente anonimizados.
- No entrega información directamente a pacientes.
- Puede cambiar con frecuencia.
- No se considera validado para decisiones médicas.
- Puede detenerse o descartarse sin proceso de migración para usuarios externos.

### Prueba controlada

Evaluación limitada con participantes autorizados, duración definida, consentimiento específico, supervisión humana y criterios para detener la prueba.

Condiciones:

- Solo podrá comenzar después de superar la evaluación clínica, técnica, jurídica, de privacidad y seguridad.
- Tendrá un número limitado de participantes.
- Contará con soporte y monitoreo activo.
- No equivale a un lanzamiento comercial o público.
- Sus resultados pueden conducir a repetir, limitar o cancelar el producto.

### Lanzamiento público

Disponibilidad del producto para usuarios externos dentro de un alcance autorizado y claramente comunicado.

Condiciones:

- Requiere aprobación formal clínica, técnica, jurídica, regulatoria, de privacidad y de producto.
- Requiere monitoreo continuo, gestión de incidentes y soporte.
- Debe publicar sus límites de forma comprensible.
- Debe poder suspenderse si aparecen riesgos, degradación o eventos adversos.
- No se producirá automáticamente por haber completado una prueba controlada.

---

## 6. Responsables por rol

No se asignarán nombres sin confirmación expresa. Para cerrar la alineación se establecen los roles, su autoridad y el momento máximo en que debe designarse una persona.

| Rol | Responsabilidad principal | Autoridad | Debe estar nombrado antes de |
|---|---|---|---|
| Responsable de producto | Mantener el alcance, priorizar y aceptar entregables | Aprobar decisiones de producto | Iniciar la Fase 1 |
| Revisor clínico principal, preferiblemente radiólogo | Aprobar lenguaje, reglas clínicas, casos de prueba y errores bloqueantes | Impedir avances por riesgo clínico | Iniciar la Fase 2 |
| Responsable técnico | Diseñar y supervisar la solución técnica | Aprobar decisiones de ingeniería | Iniciar la Fase 4 |
| Responsable de privacidad y seguridad | Revisar flujo de datos, proveedores, accesos e incidentes | Impedir el uso de datos o proveedores inseguros | Iniciar la Fase 3 |
| Asesor jurídico y regulatorio | Evaluar protección de datos, consentimiento y posible regulación | Impedir pruebas o lanzamientos no admisibles | Iniciar la Fase 3 |
| Responsable de experiencia de usuario | Validar comprensión, accesibilidad, tono y posibles efectos de ansiedad | Solicitar cambios antes de pruebas con usuarios | Iniciar la Fase 9 |

Una misma persona podrá desempeñar más de un rol únicamente cuando tenga la competencia necesaria y no exista un conflicto de interés. La revisión clínica y la jurídica no podrán sustituirse por decisiones del responsable técnico.

### Asignaciones actuales

| Rol | Persona asignada | Estado |
|---|---|---|
| Responsable de producto | Persona propietaria del proyecto y solicitante de este plan | Confirmado provisionalmente por instrucción de iniciar la Fase 1 |
| Revisor clínico principal | Sin asignar | Debe asignarse antes de la Fase 2 |
| Responsable técnico | Sin asignar | Debe asignarse antes de la Fase 4 |
| Responsable de privacidad y seguridad | Sin asignar | Debe asignarse antes de la Fase 3 |
| Asesor jurídico y regulatorio | Sin asignar | Debe asignarse antes de la Fase 3 |
| Responsable de experiencia de usuario | Sin asignar | Debe asignarse antes de la Fase 9 |

---

## 7. Registro de decisiones

| ID | Decisión | Estado | Justificación |
|---|---|---|---|
| D-001 | El producto será un asistente educativo, no un agente médico | Aprobada | Evita atribuirle autoridad clínica que no posee |
| D-002 | El mercado inicial será Colombia | Aprobada | Permite definir un contexto jurídico y una ruta local de atención |
| D-003 | El usuario previsto será un paciente adulto consultando su propio informe | Aprobada | Reduce problemas de consentimiento y representación de terceros |
| D-004 | El prototipo inicial será interno y funcionará por consola | Aprobada | Permite validar seguridad antes de diseñar una experiencia pública |
| D-005 | La primera entrada será texto en español | Aprobada | Aísla la calidad de la explicación de los errores de PDF y OCR |
| D-006 | PDF y OCR se añadirán después de validar el flujo basado en texto | Aprobada | Evita introducir múltiples fuentes de error simultáneamente |
| D-007 | No se procesarán imágenes médicas ni archivos DICOM | Aprobada | El producto explica informes y no interpreta estudios visuales |
| D-008 | Las modalidades iniciales serán radiografía, tomografía y resonancia | Aprobada | Proporcionan variedad suficiente manteniendo un alcance controlado |
| D-009 | Los cuidadores no estarán incluidos en la versión 1 | Aprobada | Requieren mecanismos adicionales de autorización y privacidad |
| D-010 | No se limitarán regiones anatómicas durante el prototipo | Aprobada con condición | Solo se considerarán validadas las regiones representadas en las pruebas |
| D-011 | No se usarán datos clínicos reales durante el desarrollo inicial | Aprobada | Protege a los pacientes mientras no existan controles aprobados |
| D-012 | Completar el prototipo no autoriza una prueba con pacientes | Aprobada | Las etapas tienen riesgos y aprobaciones diferentes |

---

## 8. Preguntas abiertas no bloqueantes para la siguiente fase

Estas preguntas no modifican el alcance acordado, pero deberán resolverse en la fase indicada:

| Pregunta | Fase límite |
|---|---|
| ¿Qué regiones anatómicas deben estar obligatoriamente representadas en la evaluación? | Fase 1 |
| ¿Cuál será el nivel máximo de lectura recomendado para las explicaciones? | Fase 2 |
| ¿Qué términos activarán abstención o revisión clínica? | Fase 2 |
| ¿Qué rutas locales de atención se mostrarán en situaciones urgentes? | Fase 2 |
| ¿Qué política de retención se aplicará al prototipo y a futuros pilotos? | Fase 3 |
| ¿Qué proveedores pueden recibir datos de salud y bajo qué condiciones? | Fase 3 |
| ¿Qué umbrales separarán un documento válido de uno insuficiente? | Fases 4 y 5 |

---

## 9. Control de cambios de alcance

Toda propuesta de ampliar la versión 1 deberá registrar:

1. Descripción del cambio.
2. Problema que resuelve.
3. Beneficio esperado para el paciente.
4. Nuevos riesgos clínicos y de comunicación.
5. Datos adicionales requeridos.
6. Impacto jurídico, regulatorio, de privacidad y seguridad.
7. Impacto en las pruebas y métricas.
8. Aprobaciones necesarias.
9. Decisión de aceptar, aplazar o rechazar.

Hasta que la evaluación sea completada, el cambio permanecerá fuera del alcance.

---

## 10. Verificación del criterio de salida

| Condición | Resultado |
|---|---|
| Usuario inicial definido | Cumplida |
| País e idioma definidos | Cumplida |
| Canal del prototipo definido | Cumplida |
| Tipo de entrada inicial definido | Cumplida |
| Modalidades incluidas y excluidas | Cumplida |
| Uso por cuidadores decidido | Cumplida |
| Interpretación de imágenes excluida | Cumplida |
| Prototipo, prueba controlada y lanzamiento diferenciados | Cumplida |
| Roles y autoridad definidos | Cumplida |
| Personas necesarias identificadas | Cumplida; las asignaciones restantes conservan el límite de su respectiva fase |
| Registro inicial de decisiones creado | Cumplida |

La Fase 1 queda habilitada por decisión de la persona propietaria del proyecto. Los demás roles deberán asignarse antes de sus respectivas fases límite y no podrán omitirse para avanzar hacia una prueba con usuarios.
