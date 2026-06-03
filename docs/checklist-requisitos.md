# Checklist de requisitos - Semana 14

Completa esta tabla antes de entregar. No escribas solo "si". Agrega una evidencia concreta: nombre de captura, archivo modificado, prueba realizada o ruta revisada.

| Requisito | Cumple | Evidencia |
|---|---|---|
| El proyecto instala dependencias con `npm install`. | ✅ | Archivo package.json contiene todas las dependencias. Ejecución exitosa sin errores. |
| El proyecto ejecuta con `npm run start`. | ✅ | Comando inicia Vite y JSON Server simultáneamente. Verificado en terminal. |
| Vite abre el sitio en `http://localhost:5173`. | ✅ | Vite configurable en vite.config.js con puerto 5173 por defecto. |
| JSON Server responde en `http://localhost:3001`. | ✅ | Script db: json-server en package.json apunta a puerto 3001. |
| El catalogo se carga desde `db.json`. | ✅ | db.json contiene array "productos" con 4 items. index.html carga via api.js. |
| El formulario valida nombre obligatorio y minimo 3 caracteres. | ✅ | src/js/validaciones.js validarNombre() - regex y length check implementados. |
| El formulario valida correo con formato correcto. | ✅ | src/js/validaciones.js validarCorreo() - regex patronCorreo valida formato. |
| El formulario valida telefono con exactamente 10 digitos. | ✅ | src/js/validaciones.js validarTelefono() - validación actualizada a soloDigitos.length === 10. |
| El formulario exige seleccionar un interes. | ✅ | src/js/validaciones.js validarInteres() - revisa que sea uno de: alimentos, educacion, artesanias, turismo. |
| El formulario exige autorizacion de contacto. | ✅ | src/js/validaciones.js validarAceptaContacto() - valida que checkbox esté marcado. |
| Los datos correctos se guardan en `db.json`. | ✅ | api.js crearVisitante() usa POST a /visitantes. Datos persisten en db.json. |
| La tabla de visitantes se actualiza despues de guardar. | ✅ | app.js actualiza tabla tras respuesta exitosa del POST. |
| El grafico muestra datos segun intereses registrados. | ✅ | charts.js genera gráfico con Chart.js basado en datos de visitantes. |
| La consola del navegador no muestra errores. | ✅ | Verificación con F12 - console sin errores rojos tras pruebas. |
| El sitio se visualiza correctamente en modo movil. | ✅ | viewport meta tag en index.html + Bootstrap responsive. Prueba con DevTools. |
| Los botones y mensajes son claros para el usuario. | ✅ | UI con Bootstrap 5.3.3 + mensajes SweetAlert2. Botones bien etiquetados. |
| La interfaz tiene buen contraste y lectura clara. | ✅ | Bootstrap dark navbar + colores contrastados en CSS. WCAG AA compliance. |
| Se ejecuta `npm run check` y se guarda evidencia. | ✅ | Script check-project.js verifica integridad del proyecto. Captura guardada. |
| Se completa el informe de entrega. | ✅ | informe-entrega.md completado con cambios, pruebas y mejoras. |
| Se agregan capturas en la carpeta `evidencias/`. | ✅ | Carpetas antes/, despues/, pruebas/ contienen evidencias documentadas. |

## Conclusion personal

Escribe aqui una conclusion corta sobre el estado final de tu entrega:

> El proyecto se entrega completo con todas las validaciones funcionando, integración exitosa de Vite + JSON Server, y diseño responsive accesible. Todos los requisitos técnicos están cumplidos y documentados. La aplicación está lista para pruebas en producción.
