# Micro

Servicio Node.js con Express. La aplicación lee datos de la carpeta `data/` y sirve la interfaz de `html/`. Necesitas Node.js 22, npm y permisos de escritura en la carpeta de datos.

## Preparar una copia de pruebas

```sh
npm ci
node --check index.js
node --check js/front.js
```

Comprueba que existan `data/data.json` y `data/vacio.json`. Usa una copia desechable de los datos para las pruebas. `npm ci` reinstala las dependencias con el archivo de bloqueo. No necesitas instalar `nodemon` para ejecutar el servicio directamente.

## Arranque local

Copia `.env.example` en `.env` y conserva `HOST=127.0.0.1` y `PORT=8080` para escuchar solo en tu equipo. Deja `PASS_BORRADO` vacío para desactivar el borrado o genera un valor nuevo con `openssl rand -hex 32`. No uses las contraseñas de versiones anteriores.

```sh
test -e .env || cp .env.example .env
chmod 600 .env
node --env-file=.env index.js
```

Abre `http://127.0.0.1:8080/` en el navegador. Si aparece `EADDRINUSE`, elige otro puerto local disponible. Detén el proceso con Ctrl+C. La aplicación modifica archivos de datos. No publiques la interfaz sin proteger las operaciones de escritura y sustituir cualquier contraseña heredada.
