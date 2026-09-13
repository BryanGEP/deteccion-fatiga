# Detección de Fatiga y Somnolencia

Aplicación de visión computacional que analiza el rostro de una persona, localiza los **ojos** y la **boca**, y detecta señales de fatiga o somnolencia, como **bostezos** o los **ojos cerrándose**.

Instituto Tecnológico de Jiquilpan (TecNM) — Ingeniería en Sistemas Computacionales.

## ¿Cómo funciona?

A partir de la imagen del rostro, se detecta la cara y los ojos con clasificadores Haar de OpenCV, y un modelo de red neuronal clasifica el estado para determinar si la persona muestra signos de fatiga (bostezando o quedándose dormida).

## Estructura

- **main.py** — Backend en FastAPI que expone el endpoint de detección.
- **Dockerfile** — Imagen para desplegar la aplicación en contenedor.
- **requirements.txt** — Dependencias del proyecto.
- **frontend/index.html** — Interfaz web.
- **model/modelo_fatiga.keras** — Modelo entrenado para la detección de fatiga.
- **model/modelo_fatiga_metadata.json** — Metadatos del modelo (clases y configuración).
- **model/cascades/** — Clasificadores Haar de OpenCV para detección de rostro y ojos.

## Cómo ejecutar

Con Docker instalado, desde la raíz del proyecto:

```bash
docker build -t deteccion-fatiga .
docker run -p 8080:8080 deteccion-fatiga
```

Luego abre el navegador en `http://localhost:8080` (ajusta el puerto al que exponga tu `Dockerfile` si es distinto).

## Tecnologías

- Python · FastAPI
- OpenCV (clasificadores Haar)
- TensorFlow / Keras
- HTML · JavaScript
- Docker

## Autor

**Bryan Gael Esquivel Pérez** — [@BryanGEP](https://github.com/BryanGEP)
