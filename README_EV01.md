# Hair Care — GA8-220501096-AA1-EV01

## 1. Descripción
Hair Care es una aplicación web demostrativa para la consulta y compra de productos capilares. El proyecto integra módulos de navegación, catálogo, búsqueda, filtrado, detalle de productos, carrito, favoritos, registro, inicio de sesión, perfil y checkout.

## 2. Tecnologías
- HTML5
- CSS3
- JavaScript ES6+
- LocalStorage del navegador
- Visual Studio Code / Live Server para desarrollo
- Git y GitHub para control de versiones

## 3. Módulos implementados
1. Inicio y navegación.
2. Catálogo de productos.
3. Búsqueda de productos.
4. Filtrado por categoría.
5. Detalle de producto.
6. Carrito de compras: agregar, aumentar, disminuir, eliminar y vaciar.
7. Favoritos.
8. Registro de usuario de demostración.
9. Inicio de sesión de demostración.
10. Perfil de usuario.
11. Checkout y métodos de pago informativos.
12. Historial y seguimiento informativos.
13. Páginas informativas: nosotros, servicios, blog, FAQ, contacto, envíos y políticas.

## 4. Persistencia
El prototipo utiliza LocalStorage para conservar carrito, favoritos, usuarios de demostración, usuario actual y producto seleccionado.

## 5. Seguridad
La autenticación es únicamente demostrativa y funciona en el navegador. No se debe utilizar este mecanismo para producción. En un sistema real, las contraseñas deben gestionarse exclusivamente en un backend, almacenarse mediante algoritmos de hash seguros y utilizar sesiones o tokens con controles de acceso, HTTPS y validación del lado servidor.

## 6. Arquitectura
El proyecto se organiza de manera sencilla por responsabilidades:
- Presentación: archivos HTML y estilos CSS.
- Lógica de aplicación: `js/app.js`.
- Persistencia local: LocalStorage.
- Recursos: carpeta `img`.

## 7. Ejecución
1. Descomprimir el proyecto.
2. Abrir la carpeta `hair-care` en Visual Studio Code.
3. Ejecutar `index.html` con Live Server o abrirlo directamente en un navegador.
4. Probar los módulos desde el menú principal.

## 8. Pruebas funcionales sugeridas
- Navegación entre páginas.
- Búsqueda de productos.
- Filtrado por categoría.
- Visualización del detalle.
- Agregar productos al carrito.
- Modificar cantidades.
- Eliminar productos y vaciar carrito.
- Agregar y eliminar favoritos.
- Registrar un usuario.
- Iniciar sesión con el usuario registrado.
- Visualizar y actualizar perfil.
- Recorrer checkout.

## 9. Control de versiones
Comandos sugeridos:
```bash
git init
git add .
git commit -m "GA8 EV01 - integración de módulos Hair Care"
git branch -M main
git remote add origin URL_DEL_REPOSITORIO
git push -u origin main
```

## 10. Observación para la evidencia
Este proyecto es un prototipo frontend. La evidencia debe diferenciar claramente las funcionalidades implementadas en el navegador de las que requerirían un backend y una base de datos en un ambiente productivo.
