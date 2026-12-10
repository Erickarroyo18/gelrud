# DI04_TE01_2627 · Informes de restaurantes

La aplicación Ionic permite cargar restaurantes de Euskadi, buscarlos, filtrarlos y ordenarlos. El botón **Informe PDF** exporta las filas de la selección actual con una portada, una tabla y cuatro gráficos. Funciona desde las vistas **Tabla** y **Gráficos**.

## Instalación y arranque

Se probó con Node.js 24, npm 11 y Chromium 156. El frontend usa Angular 20, Ionic 8, Firebase y Chart.js 4. El servidor usa TypeScript, Express y Puppeteer 24.

Desde la raíz del proyecto:

```bash
npm ci
npm ci --prefix server
```

En una terminal, inicia el servidor de informes en el puerto 3000:

```bash
cd server
npm start
```

Si utilizas un Chromium instalado en Linux, puedes evitar la descarga de Puppeteer con `PUPPETEER_SKIP_DOWNLOAD=true npm ci --prefix server` desde la raíz. Después, ejecuta `PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium npm start` desde `server/`. En Codex Cloud se usó el Chromium del sistema y la ejecución aprobada de los comandos de navegador para conservar el sandbox de Chromium.

En otra terminal, desde la raíz, inicia Angular y abre `http://localhost:4200/home`:

```bash
npm start
```

La URL base de la API se configura en `src/environments/environment.ts`. Si cambias el puerto del servidor con `PORT`, actualiza también esa URL.

### Firebase

La aplicación utiliza Firebase Authentication con correo y contraseña y consulta la colección `restaurantesColeccion` en Cloud Firestore. Para usar otro proyecto, configura su aplicación web en `src/environments/environment.ts` y usa una cuenta de prueba autorizada según las reglas de ese proyecto. Mantén las credenciales privadas fuera del control de versiones. En Cloud, la red debe permitir `identitytoolkit.googleapis.com`, `securetoken.googleapis.com` y `firestore.googleapis.com`.

## Generación del informe

1. Pulsa **Cargar** para leer los restaurantes de Firestore.
2. Aplica la búsqueda y los filtros de territorio o localidad que quieras. Ordena la tabla pulsando sus encabezados.
3. Pulsa **Informe PDF**. Al terminar, la aplicación descarga `informe_restaurantes_AAAA-MM-DD.pdf` y muestra un aviso.

`HomePage` toma una copia de las filas filtradas y ordenadas junto con los filtros activos. `RestauranteService` conserva el acceso a Firestore. `GraficosInformeService` dibuja los cuatro gráficos en canvas temporales, los convierte a PNG Base64 y libera las instancias de Chart.js. `InformeHtmlService` escapa los valores dinámicos y compone el HTML con sus estilos de impresión. `InformeService` envía el HTML a `POST /api/informe`, valida el PDF y descarga el Blob.

Express reutiliza un Chromium, abre una página por petición y la cierra al terminar. Puppeteer genera páginas A4 con cabecera y numeración. La página de impresión ejecuta el HTML con JavaScript deshabilitado y admite imágenes PNG embebidas.

## Comprobaciones

```bash
npm run build
npm test -- --watch=false --browsers=ChromeHeadless --progress=false
npm run typecheck --prefix server
```

Si Karma requiere la ruta del navegador, añade `CHROME_BIN=/usr/bin/chromium` al comando de pruebas. Para comprobar la validación del servidor en ejecución:

```bash
curl -i -H 'Content-Type: application/json' --data '{}' http://localhost:3000/api/informe
```

La compilación de producción y la comprobación de tipos del servidor pasaron. Karma ejecutó tres pruebas con éxito. Express respondió con HTTP 400 para un campo `html` ausente, nulo, numérico o en blanco.

En Chromium se descargaron informes con los 591 registros sin filtro, con 182 registros de Bizkaia ordenados por nombre descendente y con 3 registros de Bilbao al buscar «serantes». Se comprobó la descarga desde ambas vistas, los cuatro PNG, los recuentos, las distinciones y la numeración de las 29 páginas del informe completo. También se verificaron las exportaciones consecutivas, la lista vacía y el aviso al simular una conexión rechazada.

Firebase no fue accesible en Cloud. Las pruebas de navegador sustituyeron únicamente la lectura remota por los registros del JSON original de la plantilla durante la ejecución. Para comprobar la integración con Firebase desde tu ordenador, sigue los pasos de generación con una cuenta autorizada y verifica el total y los filtros del documento.

[PDF generado desde la aplicación](entrega/informe_restaurantes_2026-12-10.pdf)

## Revisión final de la exportación

| Criterio | Implementación |
| --- | --- |
| Obtener la selección y los filtros activos al pulsar **Informe PDF** | [HomePage](src/app/home/home.page.ts) copia `restaurantesFiltrados()`, obtiene las imágenes y pasa filas, imágenes y filtros a `InformeService`. Muestra el aviso de éxito tras iniciar la descarga. |
| Cuatro gráficos y conversión a PNG Base64 | [GraficosInformeService](src/app/services/graficos-informe.service.ts) prepara las barras verticales por territorio, las líneas de distinciones, las barras horizontales por tipo y el gráfico circular de localidades. Reutiliza el contador y destruye las instancias de Chart.js. |
| Documento HTML autónomo | [InformeHtmlService](src/app/services/informe-html.service.ts) genera la portada, el resumen de filtros, la tabla, los títulos y las figuras con estilos de impresión propios. |
| Petición y descarga | [InformeService](src/app/services/informe.service.ts) hace `POST /api/informe` con `responseType: 'blob'`, inicia la descarga con una URL temporal y después la revoca. |
| PDF A4 | [Servidor Express](server/index.ts) abre una página con Puppeteer, carga el HTML y llama a `page.pdf()` con fondos, márgenes y plantillas de cabecera y pie en `div`. El pie muestra la página actual y el total. |
