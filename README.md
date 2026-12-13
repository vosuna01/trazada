# Trazada — rutas en moto

Prototipo web para planificar y navegar rutas en moto.

- Cada tramo con su propio modo: autopista, sin autopista o curvas.
- Dibujar la ruta a mano: el trazo se ajusta a carreteras reales.
- Recomendaciones de tramos con más curvas.
- Navegación con GPS real o simulada: si te sales de la ruta o te saltas un punto de paso, te devuelve a la línea por delante, sin obligarte a volver atrás. Las paradas obligatorias sí se respetan.
- Avisos por voz y exportación a GPX.

Abre `index.html` desde un servidor (o GitHub Pages). El GPS del navegador necesita https.

Datos: mapa © OpenStreetMap; rutas con Valhalla (servidor público de FOSSGIS); búsqueda con Nominatim. Son servicios gratuitos de uso limitado, pensados para pruebas.
