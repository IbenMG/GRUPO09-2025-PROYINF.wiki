## Endpoints seleccionados para pruebas unitarias en el Hito 3

### 1. Endpoint: `detalle_pdf`

- **Ruta:** `/gestor_pdfs/detalle_pdf/<pdf_id>/`
- **Funcionalidad:** Muestra los detalles de un PDF publicado específico, filtrando para que solo sean accesibles los PDFs que están marcados como publicados.
- **Justificación:**
  - Es un endpoint fundamental para la HU04, ya que representa la funcionalidad de acceso a un boletín o PDF finalizado y disponible en la web.
  - Verifica la correcta publicación automática y accesibilidad del contenido, asegurando que solo documentos publicados sean visibles, cumpliendo con el requisito de accesibilidad y seguridad.
  - Tiene un comportamiento claro: retorna `200 OK` si el documento existe y está publicado, o `404 Not Found` si no es así, permitiendo un testeo efectivo con casos positivos y negativos.

### 2. Endpoint: `buscar_fuentes`

- **Ruta:** `/buscador_fuentes/buscar_fuentes/?query=<texto>&etiqueta=<etiqueta>`
- **Funcionalidad:** Permite buscar recursos (fuentes) por nombre o etiquetas, mostrando resultados filtrados.
- **Justificación:**
  - Es un endpoint que representa una funcionalidad clave de interacción del usuario con el sistema: la búsqueda y filtrado de contenidos relevantes.
  - Testear este endpoint ayuda a validar que el sistema maneje correctamente distintas entradas (búsqueda por nombre, por etiquetas, combinaciones, o búsqueda vacía), cubriendo casos funcionales y de borde.
  - Garantiza que los usuarios accedan a información útil y filtrada, mejorando la experiencia y cumpliendo con requerimientos funcionales de la plataforma.

![](https://github.com/IbenMG/GRUPO09-2025-PROYINF/blob/main/images/test1.png)

![](https://github.com/IbenMG/GRUPO09-2025-PROYINF/blob/main/images/test2.png)






### Justificación endpoints 
- **Cobertura funcional importante:** Ambos endpoints cubren funcionalidades esenciales del sistema: acceso controlado a contenido publicado y búsqueda filtrada de recursos.
- **Escenarios positivos y negativos claros:** Permiten diseñar pruebas con casos de éxito y manejo de errores, crucial para verificar robustez y calidad.
- **Representatividad:** Son representativos de distintos tipos de interacciones: consulta detallada (`detalle_pdf`) y búsqueda/listado (`buscar_fuentes`), mostrando diversidad en los tests.
- **Facilidad para aplicar clases de equivalencia y valores frontera:** Por ejemplo, en el `detalle_pdf`: documento existe o no, publicado o no; en búsqueda: término válido, término vacío, término inexistente.