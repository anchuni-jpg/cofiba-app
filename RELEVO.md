# Relevo del proyecto Cofiba (para retomar el trabajo)

Este documento permite que otro bot o persona retome el trabajo sin contexto previo.

## 1. Qué es
- **Cofiba visor de pedidos**: PWA (React + Vite) que deja a clientes de Cofiba Distribuciones consultar el catálogo, buscar, escanear códigos de barras, ver su histórico de compras, y enviar pedidos a cofiba.es.
- **Servidor**: Node/Express en `server/`. Hace de intermediario con cofiba.es (login por cuenta del cliente, scraping del catálogo y del histórico, carrito y envío de pedidos).
- **Versión actual**: 1.0 (etiqueta git `v1.0`, commit `2b29678`). Trabajo posterior sin etiqueta (ver §5).
- **Producción**: https://cofiba-visor.onrender.com (Render, plan gratuito). Se despliega con `git push` a `origin/master`.
- **Idioma de trabajo y de respuestas**: español.

## 2. Estructura del repositorio
- `client/` → app móvil/tablet (React). Pantallas en `client/src/screens/` (Categorias, Productos, Busqueda, Historico, Carrito, Login). Componentes en `client/src/components/` (FichaProducto, VisorFoto, BarcodeScanner, TutorialViewer, InstalarApp, Resaltar).
- `client/src/styles.css` → todos los estilos (secciones marcadas por comentarios).
- `client/index.html` → incluye el script que ajusta el viewport para tablets (ver §4).
- `client/public/tutorial/` → las 15 capturas de las instrucciones (no tocar sin que el usuario lo pida).
- `server/src/` → `index.js` (rutas API), `cofibaClient.js` (scraping cofiba.es), `indiceStore.js` (índice del catálogo y búsqueda), `historicoStore.js`, `compradosStore.js`, `credentialStore.js` (credenciales cifradas), `imagenStore.js`, `pedidosStore.js`, `cargarEnv.js` (lee `.env`).
- `server/catalog-seed/` → semillas del índice e imágenes (necesarias al arrancar).
- `hosting/` → paquete para subir a cualquier hosting Node: `crear-paquete.mjs` (genera `hosting/salida/cofiba-hosting.zip`) y `plantillas/` (LEEME-HOSTING.md, Dockerfile, app.cjs, .env.ejemplo, etc.).
- `desktop/` → app de escritorio antigua (no es el foco actual).
- Archivos sueltos sin versionar (`barcode-test.html`, `barcodes-prueba*.pdf`, `codigos-prueba/`): son códigos de prueba, no forman parte de la app.

## 3. Cómo arrancar en local
- Servidor: `cd server && npm run dev` (puerto 4000).
- Cliente: `cd client && npm run dev` (puerto 5173, hace proxy de `/api`).
- Configuración opcional en `.env` (ver `hosting/plantillas/.env.ejemplo`): `PORT`, `NODE_ENV`, `DATA_DIR`, `ADMIN_TOKEN`.
- Datos locales (sesiones, histórico, credenciales cifradas) en `server/.data/`. **No subir ni compartir**: contiene credenciales cifradas y su clave (`key.bin`).
- Compilar cliente: `cd client && npx vite build`. Comprobar sintaxis del servidor: `node --check server/src/index.js`.

## 4. Decisiones y reglas importantes
- **Instrucciones y capturas**: no tocar hasta que el usuario lo pida expresamente (está en memoria del proyecto).
- **Nunca enviar un pedido real** a cofiba.es sin confirmación explícita del usuario. Para capturas, el aviso de «Pedido enviado» se reproduce inyectando el DOM, no enviando nada.
- **Credenciales**: nunca escribir la contraseña de cofiba.es en el chat ni en archivos del repo. El usuario inicia sesión él mismo en el panel del navegador.
- **Tablets**: se escala la app con el viewport del navegador (`width=480` escalado a pantalla completa), no con `zoom` CSS (el zoom descuadraba las ventanas fijas y dejaba márgenes). El script en `client/index.html` aplica esto solo en dispositivos táctiles de pantalla grande (lado corto ≥ 600 px) y restaura el viewport normal en móvil/ordenador.
- **Ficha ampliada** (`FichaProducto.jsx`): tamaño fijo (foto ajustada, panel de alto constante, apaisado lado a lado). Los arrastres no pasan a la lista de detrás (`touch-action: none`). Al cerrar, la lista vuelve al artículo visto (`volverAlArticulo`).
- **Botón «Ver más»** por artículo: clase `.ver-mas-cat`, verde con letra negra. Cuidado: no añadir `className` duplicado (se anulan clases).
- **Búsqueda**: el servidor responde al momento con el índice; la búsqueda en la web de Cofiba corre aparte. Mientras se escribe se usa `web=0` (solo índice).
- **Escáner**: prueba con cámara simulada posible (ver §6).
- **Deploy en Render**: `git push` y esperar ~1-3 min; comprobar con `curl https://cofiba-visor.onrender.com/api/health` (debe responder `{"ok":true}`).

## 5. Estado actual (último commit `e98d3b9`)
Hecho y publicado en producción:
- Búsqueda en vivo, cabecera flotante, animación de números, versión 1.0 (`2b29678`).
- Paquete para hosting universal (`1bead85`).
- Tablets: categorías y rejilla en varias columnas, referencia en rejilla, zoom/viewport y ajuste nativo (`07ab5ac` → `3cdda97`).
- Ficha de tamaño fijo, sin arrastres indeseados, vuelta al artículo al cerrar, «Ver más» verde (`3d2faec`).
- 15 capturas de instrucciones rehechas con la app actual (`e98d3b9`).
- Paquete `cofiba-hosting.zip` regenerado y copiado al escritorio del usuario (`C:\Users\Alfonso\Desktop\cofiba-hosting.zip`).

Pendiente / a confirmar por el usuario:
- Comprobar en la tablet real del usuario el ajuste de escala (los pruebas se hicieron a 480×768 emulado; la escala real no se pudo reproducir).
- Si el usuario vuelve a pedir ajustes de tamaño, se cambia el valor `BASE = 480` en `client/index.html`.

## 6. Pruebas y herramientas
- Navegador de pruebas: panel «Claude Browser» (tab `tab-1`, `http://localhost:5173`). Emular móvil: `resize_window` a 430×800 o 480×768.
- Login: lo hace el usuario en el panel. No escribir su contraseña.
- Cámara simulada para el escáner: función `__camara` en un script temporal (`client/public/__foto.js`, **borrado** tras usarlo; se recrea si hace falta). Dibuja un EAN-13 en canvas y devuelve un `captureStream` en `getUserMedia`. Hay que llamar a `getUserMedia` de nuevo cada vez (si no, la pista aparece cerrada).
- Capturas de instrucciones: `slide.py` (scratchpad) recorta la captura a 454×845.
- Recorte/validación de cambios: comprobar `overflowX` (no debe haber desbordamiento horizontal) y `scrollY` del listado y la ficha.

## 7. Historial relevante (commits)
- `antes-cabecera-flotante` → estado antes de la cabecera flotante del listado (por si hay que volver atrás).
- `v1.0` → versión 1.0.
- Ver `git log --oneline` para el detalle completo.

## 8. Lo que el usuario valora
- Que la app sea «estilo app»: sin scroll donde no debe, todo proporcionado, botones fáciles de pulsar.
- Que se conserve el comportamiento existente (ficha, histórico, carrito) al cambiar cosas.
- Respuestas claras, en español, con los pasos de prueba explicados y capturas cuando ayuden.
