# Termómetro emocional

Un check-in de una sola pantalla: eliges el clima que representa cómo llegaste hoy,
escribes **una palabra** y listo. Sin justificación.

Funciona en el teléfono, no necesita servidor y guarda tus registros anteriores
en el propio dispositivo.

## Publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `termometro-emocional`).
2. Sube el archivo `index.html` a la raíz del repositorio.
3. Entra en **Settings → Pages**.
4. En **Source**, elige la rama `main` y la carpeta `/ (root)`. Guarda.
5. Espera ~1 minuto. GitHub te dará una URL del tipo:
   `https://tu-usuario.github.io/termometro-emocional/`
6. Abre esa URL en el teléfono. Puedes añadirla a la pantalla de inicio
   ("Agregar a inicio") para que se abra como una app.

## Probarlo antes en tu computadora

Solo abre `index.html` con doble clic, o sirve la carpeta:

```bash
python3 -m http.server 8000
# luego abre http://localhost:8000
```

## Personalizar

- **Climas, colores y atmósfera:** edita el arreglo `WEATHERS` dentro de `index.html`.
- **La pregunta y los textos:** están en el HTML (`<section class="ask">`).
- **El historial local:** se guarda con la clave `termometro-emocional`. Borrar los
  datos del sitio en el navegador lo reinicia.
