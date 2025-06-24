## Mejoramiento de HU


Durante el análisis con **SonarQube**, se detectó un problema de alta **complejidad cognitiva** en la función, La complejidad cognitiva mide qué tan difícil resulta para una persona comprender el flujo de una función. En este caso, el análisis detectó que había demasiados niveles de condicionales (if, for, etc.), una lógica fuertemente entrelazada que dificultaba el mantenimiento, y se superó el umbral permitido por SonarQube. Como solución, se aplicó una refactorización de la función, enfocándose en separar responsabilidades, reducir condicionales anidados y mejorar la legibilidad general del código.

Además, Se identificó una mala práctica de seguridad en el código fuente, donde la clave secreta del proyecto (`SECRET_KEY`) estaba escrita directamente en el archivo. Para mitigar este riesgo, se implementó una mejora migrando dicha clave a una **variable de entorno**, evitando así su exposición en el repositorio. Esta gestión segura se realizó utilizando la librería `python-decouple`, que permite acceder a configuraciones externas sin comprometer la seguridad del código. Gracias a este cambio, el proyecto ahora cumple con buenas prácticas de protección de datos sensibles.



#### 🛠 Código refactorizado:

```python
@staticmethod
def modificar_fuente(nombre, nuevo_nombre=None, nuevo_link=None, nuevas_etiquetas=None):
    fuentes_por_etiqueta = GestorFuentes.cargar_etiquetas()
    fuente_original = None
    etiqueta_origen = None

    # Buscar la fuente y su etiqueta original
    for etiqueta, fuentes in fuentes_por_etiqueta.items():
        for fuente in fuentes:
            if fuente["nombre"] == nombre:
                fuente_original = fuente
                etiqueta_origen = etiqueta
                break
        if fuente_original:
            break

    if not fuente_original:
        return  # Fuente no encontrada, no hacer nada

    # Actualizar datos si no se cambiarán las etiquetas
    if not nuevas_etiquetas:
        if nuevo_nombre:
            fuente_original["nombre"] = nuevo_nombre
        if nuevo_link:
            fuente_original["link"] = nuevo_link
        GestorFuentes.guardar_etiquetas(fuentes_por_etiqueta)
    else:
        # Si se cambian las etiquetas, se elimina y se vuelve a agregar
        GestorFuentes.eliminar_fuente(nombre)
        GestorFuentes.agregar_fuente(
            nuevo_nombre or nombre,
            nuevo_link or fuente_original.get("link"),
            nuevas_etiquetas
        )


```python
# Código inseguro
SECRET_KEY = 'django-insecure-4(g6tlk%e@o3c6qm^+i8iq*b&7rf0&2dwcv7opr+7=%!yo3$ax'

### Solución aplicada
Se migró la clave secreta a una **variable de entorno**, eliminándola del código fuente.

Para ello se utilizó la librería [`python-decouple`](https://pypi.org/project/python-decouple/), que permite gestionar configuraciones sensibles de forma segura.

```python
# Código corregido en settings.py
from decouple import config

SECRET_KEY = config('SECRET_KEY')

