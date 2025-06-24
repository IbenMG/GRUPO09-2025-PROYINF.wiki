## 🧪 Pruebas de Carga Teóricas (JMeter)

Como parte del Hito 5, se diseñaron tres pruebas de performance con Apache JMeter. A continuación se documentan dos pruebas adicionales de forma **teórica** (sin ejecución), explicando su propósito y los resultados esperados.

---

### 🔹 Prueba 1: `/fuentes/buscar_fuentes/` con carga prolongada

- **Endpoint:** `GET /fuentes/buscar_fuentes/`
- **URL completa:** `http://127.0.0.1:8000/fuentes/buscar_fuentes/`
- **Usuarios concurrentes:** 100
- **Duración:** 60 segundos
- **Ramp-up:** 1 segundo
- **Objetivo esperado:** que el tiempo promedio de respuesta se mantenga **por debajo de 500 ms**, incluso bajo doble carga.



📌 **Justificación**: Esta prueba busca evaluar la escalabilidad horizontal del endpoint más consultado, simulando un escenario de alta demanda, como una búsqueda masiva en hora punta.

📉 **Resultado esperado**: Respuestas 200 OK en al menos el 95% de las muestras. Tiempos elevados (>1000ms) en las últimas muestras podrían indicar necesidad de optimización del backend.

| Imagen | Descripción |
|--------|-------------|
|![Jmeter1](https://github.com/user-attachments/assets/f31cf98d-ec65-4606-a476-862ee7d5801b)|📊 La prueba simula 100 usuarios accediendo al endpoint `/fuentes/buscar_fuentes/` durante 30 segundos. Se obtuvo un tiempo promedio de respuesta de **136 ms**, sin errores, con un rendimiento estable de **87.2 peticiones por segundo**. El sistema se comportó correctamente bajo carga moderada.
|
|![Jmeter2](https://github.com/user-attachments/assets/f7523161-2823-4f75-ab94-79ea401ec538)|📈 Gráfico que muestra los tiempos de respuesta promedio, mediana, desviación y throughput durante la prueba de carga.
|

---

### 🔹 Prueba 2: `/fuentes/agregar_fuentes/` bajo estrés de escritura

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
### 🔹 Prueba 3: `/pdfs/buscar/` - Carga concurrente sobre búsqueda de documentos PDF

- **Endpoint:** `GET /pdfs/buscar/`
- **URL completa:** `http://127.0.0.1:8000/pdfs/buscar/`
- **Usuarios concurrentes:** 150
- **Duración:** 45 segundos
- **Ramp-up:** 3 segundos
- **Objetivo esperado:** mantener un tiempo promedio de respuesta por debajo de 600 ms

📌 **Justificación**: Este endpoint permite realizar búsquedas entre documentos PDF almacenados en el sistema. Dado que podría acceder a estructuras de datos más pesadas o a búsquedas por contenido, es importante verificar su comportamiento bajo presión de múltiples consultas simultáneas.

📉 **Resultado esperado**: 
- Tasa de éxito mayor al 95% con respuestas 200 OK
- Picos de hasta 1000 ms aceptables bajo momentos de concurrencia máxima
- Estabilidad del sistema sin errores 500 ni desconexiones
