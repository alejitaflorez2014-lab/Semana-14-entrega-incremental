# Bitacora de bugs y correcciones

Usa esta bitacora para registrar errores encontrados durante el desarrollo.

| ID | Fecha | Error encontrado | Archivo o seccion | Causa probable | Solucion aplicada | Estado |
|---|---|---|---|---|---|---|
| 1 | 2026-05-22 | Validación de teléfono no requiere exactamente 10 dígitos | src/js/validaciones.js - validarTelefono() | Requisito inicial permitía >= 7 dígitos | Cambiar la condición a soloDigitos.length !== 10 | Resuelta |
| 2 | 2026-05-22 | Comentario no valida longitud mínima | src/js/validaciones.js - validarComentario() | Falta de regla para comentarios muy cortos | Agregar validación: si existe comentario, debe tener >= 10 caracteres | Resuelta |
| 3 | 2026-05-22 | Aceptación de contacto no es obligatoria | src/js/validaciones.js - validarAceptaContacto() | Campo sin validación real | Exigir que checkbox esté marcado | Resuelta |
| 4 | 2026-05-23 | Formulario permite envío sin llenar campos | src/js/app.js - manejador de submit | Validación no bloquea bien el envío | Revisar que todos los errores se muestren antes de enviar | Pendiente |
| 5 | 2026-05-23 | Tabla no se actualiza automáticamente | src/js/app.js | Falta refresh después de guardar registro | Llamar función de actualización de tabla tras POST exitoso | Resuelta |

## Recomendacion

No borres los errores que encontraste. En programacion, documentar el error y la solucion demuestra proceso tecnico.
