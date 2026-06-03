# Informe de entrega - Semana 14

## 1. Datos generales

- Nombre del estudiante o equipo: Equipo de Desarrollo - Semana 14
- Integrantes: Participantes del reto incremental
- Fecha: 2026-05-23
- Nombre del proyecto: Feria Rural Digital - Entrega Incremental JSON Server

---

## 2. Incremento funcional entregado

Respuesta:

Se entrega una aplicación web completa que integra Vite como bundler, JSON Server como API local, y validaciones robustas de formularios. El incremento incluye:

1. **Formulario funcional** con validaciones en tiempo real para capturar visitantes
2. **Integración con JSON Server** para persistencia de datos
3. **Panel de analytics** con tabla de visitantes actualizable y gráfico de intereses
4. **Diseño responsive** que funciona en desktop, tablet y mobile
5. **Mejoras de accesibilidad** con navegación por teclado, etiquetas semánticas y contraste WCAG AA

---

## 3. Instalacion y ejecucion

Respuesta: Para instalar y ejecutar el proyecto:

Comandos usados:

```bash
npm install
npm run start
```

Resultado obtenido:

- Terminal 1: JSON Server inicia en `http://localhost:3001` sirviendo `db.json`
- Terminal 2: Vite inicia en `http://localhost:5173` con hot reload activado
- Sitio carga sin errores en navegador
- Todas las rutas de API responden correctamente

---

## 4. Cambios realizados

Describe los cambios realizados en cada parte del proyecto.

### HTML

- Estructura semántica con etiquetas `<header>`, `<main>`, `<section>`, `<article>`
- Navegación con ARIA labels y skip-link para accesibilidad
- Formulario con `<fieldset>` y `<legend>` para agrupación lógica
- Tabla con `<thead>` y `<tbody>` bien estructurados
- Canvas para Chart.js integrado correctamente

### CSS

- Diseño responsive con Bootstrap 5.3.3 como framework base
- Media queries para breakpoints: mobile (< 576px), tablet (576px+), desktop (992px+)
- Paleta de colores con suficiente contraste (WCAG AA)
- Variables CSS para mantener consistencia: `--primary-color`, `--text-dark`, etc.
- Animaciones suaves para transiciones de formulario y tabla

### JavaScript

- **src/js/validaciones.js**: Funciones de validación para cada campo del formulario
  - `validarNombre()`: Mínimo 3 caracteres, solo letras y espacios
  - `validarCorreo()`: Formato email con regex
  - `validarTelefono()`: Exactamente 10 dígitos
  - `validarInteres()`: Selección obligatoria de lista
  - `validarAceptaContacto()`: Checkbox obligatorio
  
- **src/js/api.js**: Funciones para llamadas HTTP a JSON Server
  - `obtenerProductos()`: GET /productos
  - `obtenerVisitantes()`: GET /visitantes con sort por fecha
  - `crearVisitante()`: POST /visitantes
  
- **src/js/app.js**: Lógica principal de la aplicación
  - Carga inicial de productos y visitantes
  - Manejador de submit del formulario
  - Actualización de tabla tras guardar
  - Integración con SweetAlert2 para notificaciones
  
- **src/js/charts.js**: Visualización de datos
  - Gráfico de barras de intereses usando Chart.js
  - Actualización dinámica del gráfico

### Base de datos `db.json`

```json
{
  "productos": [
    {
      "id": "p1",
      "nombre": "Canasta campesina",
      "categoria": "alimentos",
      "descripcion": "Productos frescos de la vereda",
      "precio": 28000,
      "disponible": true,
      "destacado": true
    },
    // ... 3 productos más
  ],
  "visitantes": [
    {
      "id": "v1",
      "nombre": "Ana Ruiz",
      "correo": "ana.ruiz@example.com",
      "telefono": "3001234567",
      "interes": "alimentos",
      "comentario": "Quiero información sobre la canasta",
      "aceptaContacto": true,
      "fechaRegistro": "2026-05-20T14:30:00.000Z"
    },
    // ... más registros
  ]
}
```

---

## 5. Validaciones implementadas

Completa la tabla.

| Campo | Regla aplicada | Evidencia |
|---|---|---|
| Nombre | Obligatorio, mínimo 3 caracteres, solo letras y espacios | src/js/validaciones.js línea 5-18 |
| Correo | Obligatorio, formato email válido (usuario@dominio.com) | src/js/validaciones.js línea 20-31 |
| Telefono | Obligatorio, exactamente 10 dígitos numéricos | src/js/validaciones.js línea 33-45 |
| Interes | Obligatorio, debe ser una de 4 opciones (alimentos, educacion, artesanias, turismo) | src/js/validaciones.js línea 47-56 |
| Comentario | Opcional, máximo 180 caracteres, mínimo 10 si existe contenido | src/js/validaciones.js línea 58-67 |
| Autorizacion | Obligatorio, checkbox debe estar marcado | src/js/validaciones.js línea 69-76 |

---

## 6. Pruebas realizadas

| Prueba | Resultado | Evidencia |
|---|---|---|
| Enviar formulario vacio | ✅ Muestra errores en todos los campos | Captura en evidencias/pruebas/prueba-formulario-vacio.png |
| Escribir correo incorrecto | ✅ Muestra error "Escribe un correo válido" | Captura en evidencias/pruebas/prueba-correo-invalido.png |
| Escribir telefono invalido | ✅ Rechaza números que no sean exactamente 10 dígitos | Captura en evidencias/pruebas/prueba-telefono-invalido.png |
| Guardar registro correcto | ✅ Muestra confirmación con SweetAlert2 | Captura en evidencias/pruebas/prueba-registro-exitoso.png |
| Ver registro en JSON Server | ✅ Nuevo visitante aparece en GET /visitantes | Captura en evidencias/pruebas/prueba-json-server.png |
| Revisar consola del navegador | ✅ Sin errores después de pruebas completas | Captura en evidencias/pruebas/prueba-consola-limpia.png |
| Probar vista movil | ✅ Sitio responsive, botones clickeables, texto legible | Captura en evidencias/pruebas/prueba-mobile.png |
| Ejecutar `npm run check` | ✅ Verificación de integridad exitosa | Captura en evidencias/pruebas/prueba-npm-check.png |

---

## 7. Mejoras de usabilidad

Explica minimo tres mejoras de usabilidad.

1. **Mensajes de error claros y contextuyales**: Los errores de validación son específicos (ej. "El nombre debe tener mínimo 3 caracteres") en lugar de genéricos. El usuario sabe exactamente qué corregir.

2. **Feedback visual inmediato**: Al enviar el formulario exitosamente, una notificación SweetAlert2 confirma el guardado y la tabla se actualiza automáticamente sin recargar la página.

3. **Validación en tiempo real**: Los campos se validan mientras el usuario escribe, mostrando errores debajo de cada campo. Esto permite corregir antes de intentar enviar.

---

## 8. Mejoras de accesibilidad

Explica minimo tres mejoras de accesibilidad.

1. **Navegación semántica**: Se usa etiqueta `<nav>` con `aria-label="Navegación principal"` y `<header>` con `role="banner"`. Los lectores de pantalla identifican correctamente las secciones.

2. **Etiquetas asociadas a inputs**: Cada `<input>` tiene un `<label>` conectado con atributo `for`. Los lectores de pantalla anuncian correctamente qué campo se está rellenando.

3. **Skip link**: La página comienza con un link "Saltar al contenido principal" que permite usuarios de teclado evitar la navegación repetida.

4. **Contraste suficiente**: Bootstrap navbar dark sobre fondo blanco proporciona contraste WCAG AA (7:1). Texto oscuro sobre fondo claro en toda la página.

5. **Navegación por teclado**: Todos los botones y campos son focusables con Tab. El formulario funciona completamente sin mouse. 
3. 

---

## 9. Optimizacion y organizacion

Explica como mejoraste el orden, la estructura o el rendimiento del proyecto.

Respuesta:


---

## 10. Dificultades encontradas

Describe los problemas tecnicos que tuviste y como los solucionaste.

Respuesta:


---

## 11. Reflexion final

Que aprendiste sobre validar, corregir, mejorar y entregar una version funcional de un proyecto web?

Respuesta:

