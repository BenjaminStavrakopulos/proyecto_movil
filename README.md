# TearsInteractive

Prototipo de wiki móvil sobre *The Legend of Zelda: Tears of the Kingdom*, hecho con Ionic y Angular.

## Qué incluye

- Pantallas de inicio, armas y jefes, con ventanas de detalle y animaciones de Ionic.
- Formularios de inicio de sesión y recuperación de contraseña con validación de campos.
- Navegación con menú lateral y carga diferida de módulos.

## Estado

Es un prototipo de interfaz. El inicio de sesión y el envío de correos son simulados, y la protección de rutas quedó pendiente: `AuthGuard` siempre redirige a la pantalla de acceso. Para recorrer las pantallas internas en local, haz que `canActivate()` use `authService.isLoggedIn()`.

## Tecnologías

Ionic 8, Angular 18, TypeScript y Capacitor 6.

## Ejecución local

Requiere Node.js y npm.

```bash
git clone https://github.com/BenjaminStavrakopulos/proyecto_movil.git
cd proyecto_movil
npm install
npm start
```

La aplicación queda en `http://localhost:4200`.

## Autores

[Benjamín Stavrakopulos](https://github.com/BenjaminStavrakopulos) y [Bastián Lazo](https://github.com/BastianLazo).

Proyecto educativo sin relación con Nintendo.
