## 🧪 Pruebas de Carga Teóricas (JMeter)

Como parte del Hito 5, se diseñaron tres pruebas de performance con Apache JMeter. A continuación se documentan dos pruebas adicionales de forma **teórica** (sin ejecución), explicando su propósito y los resultados esperados.

---

### 🔹 Prueba 2: `/fuentes/buscar_fuentes/` con carga prolongada

- **Endpoint:** `GET /fuentes/buscar_fuentes/`
- **URL completa:** `http://127.0.0.1:8000/fuentes/buscar_fuentes/`
- **Usuarios concurrentes:** 200
- **Duración:** 60 segundos
- **Ramp-up:** 5 segundos
- **Objetivo esperado:** que el tiempo promedio de respuesta se mantenga **por debajo de 500 ms**, incluso bajo doble carga.

📌 **Justificación**: Esta prueba busca evaluar la escalabilidad horizontal del endpoint más consultado, simulando un escenario de alta demanda, como una búsqueda masiva en hora punta.

📉 **Resultado esperado**: Respuestas 200 OK en al menos el 95% de las muestras. Tiempos elevados (>1000ms) en las últimas muestras podrían indicar necesidad de optimización del backend.

---

### 🔹 Prueba 3: `/fuentes/agregar_fuentes/` bajo estrés de escritura

- **Endpoint:** `POST /fuentes/agregar_fuentes/`
- **URL completa:** `http://127.0.0.1:8000/fuentes/agregar_fuentes/`
- **Usuarios concurrentes:** 30
- **Duración:** 20 segundos
- **Ramp-up:** 1 segundo
- **Cuerpo de la petición:** JSON con datos de prueba para simular creación de fuentes
- **Objetivo esperado:** El tiempo de respuesta no debería superar los 750 ms en promedio.

📌 **Justificación**: Este endpoint realiza operaciones de escritura y acceso a disco. La prueba evalúa su estabilidad cuando múltiples usuarios intentan agregar información simultáneamente.

📉 **Resultado esperado**: Bajo volumen de errores (menos del 5%), y tiempo promedio de escritura bajo. Si aparecen errores 500 o demoras >1s, se considerarían cuellos de botella en la lógica de guardado.

---

🔚 **Conclusión**: Estas pruebas teóricas complementan la evaluación práctica realizada sobre `/fuentes/buscar_fuentes/` y permiten proyectar el comportamiento del sistema bajo distintos escenarios de carga.
