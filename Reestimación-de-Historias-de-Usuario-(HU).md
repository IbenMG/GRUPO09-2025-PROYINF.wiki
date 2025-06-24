
# Reestimación de Historias de Usuario (HU)

## Contexto
En el **Hito 2**, se estimaron 5 Historias de Usuario (HU), de las cuales 3 no se implementaron. Se solicita volver a estimar las 5 HU, usando el método **Planning Poker**, estableciendo una nueva escala de Story Points basada en la experiencia acumulada.

---

## Nueva Escala de Story Points
Se definió una escala revisada del 1 al 11 para reflejar mejor la variabilidad del esfuerzo observado en los hitos:

- **1**: Muy trivial
- **3**: Simple
- **5**: Moderado, alguna complejidad
- **7**: Complejidad notable
- **9**: Alto esfuerzo, varios criterios
- **11**: Muy alto, desarrollo + pruebas + UX + infraestructura

---

## Estimaciones Actuales

| Historia de Usuario | Estimación Original | Estimación Revisada | Justificación |
|---------------------|---------------------|----------------------|----------------|
| **HU01 - Integración con fuentes científicas** | 5 | **9** | Requirió integración con APIs externas, manejo de errores, validación de datos y sistema de notificación. Se subestimaron los problemas con autenticación y formatos de datos. |
| **HU02 - Clasificación automática de información** | 6 | **11** | Alta complejidad técnica: desarrollo del modelo de clasificación, entrenamiento, pruebas y adaptación a categorías dinámicas. |
| **HU03 - Editor visual para informes** | 5 | **9** | El desarrollo del editor resultó más complejo: compatibilidad de formatos, vista en tiempo real, formatos enriquecidos, UX. |
HU04 - Publicación automática en la web | 3 | 5 | Aunque la funcionalidad es clara, se subestimaron las tareas de garantizar responsividad multiplataforma, optimización de recursos y pruebas en diversos dispositivos. Complejidad moderada en implementación.
HU05 - Colaboración entre usuarios | 7 | 11 | Alta complejidad técnica: requiere infraestructura en tiempo real (WebSockets), manejo de conflictos de edición, UX para notificaciones y pruebas de estrés. Impacta múltiples capas del sistema.
HU06 - Inserción de gráficos y mapas | 6 | 9 | Integración compleja con bibliotecas externas, personalización de visualizaciones, manejo de datos dinámicos y requisitos de interactividad. UX crítico para la edición.

---

## Análisis Comparativo respecto a Hito 2

### Justificación de Cambios

- **HU01 y HU03**: La estimación inicial fue conservadora. Al enfrentarse a la implementación, se revelaron más dependencias técnicas, especialmente en temas de UI/UX y manejo de contenido dinámico.
- **HU02**: Se subestimó significativamente. No se contempló la complejidad de clasificación inteligente, ni la necesidad de adaptar el sistema a nuevas categorías.
- **HU04**: Se subestimó el esfuerzo de optimización de recursos (caché, compresión) y validación en entornos heterogéneos. La responsividad multiplataforma y pruebas en dispositivos añadieron complejidad no prevista.
- **HU05**: La infraestructura en tiempo real (WebSockets) y el manejo de conflictos de edición demandaron alto esfuerzo. No se consideraron tareas críticas como pruebas de estrés, UX para notificaciones y sincronización de estados.
- **HU06**: La integración con bibliotecas externas y el procesamiento de datos dinámicos revelaron complejidad técnica. Se omitió el esfuerzo de personalización visual y validación de interactividad en diferentes navegadores.

### Análisis de Precisión

- Se observó una desviación promedio del **+72%** en tiempo y esfuerzo respecto a lo estimado en Hito 2.
- Las causas fueron: falta de definición técnica profunda, subestimación de tareas secundarias, y ajustes durante el desarrollo.

---

Finalmente podemos decir que las estimaciones del Hito 2 fueron optimistas y que el uso de Planning Poker sigue siendo adecuado, pero requiere mejor preparación técnica previa.

