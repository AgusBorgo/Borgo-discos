# BORGO Discos

Disquería online de CDs de rock nacional, hecha con **ASP.NET Core MVC (.NET 8)**, **Entity Framework Core** y **SQL Server**.

🔗 **Ver online:** https://borgodiscos.runasp.net

Empezó como trabajo práctico de la carrera de Analista en Sistemas (ORT) y la fui convirtiendo en un proyecto de portfolio: rediseño completo, seguridad en el login y un panel de administración.

## Capturas

### Inicio

<img width="1891" height="883" alt="Portada de la tienda" src="https://github.com/user-attachments/assets/b82a7ab2-abcf-4abe-82db-bc5c6cab5988" />
<img width="1886" height="873" alt="Discos destacados" src="https://github.com/user-attachments/assets/8a1cb803-2ce2-45a4-93fd-8d6a042455e3" />
<img width="1892" height="872" alt="Exploración por género" src="https://github.com/user-attachments/assets/644f6d8d-333c-4b7a-926f-ceaa43cf1575" />

### Catálogo

<img width="1893" height="885" alt="Catálogo de discos" src="https://github.com/user-attachments/assets/8ab3c079-3fa2-46e8-95a4-6d94ec18411b" />

### Detalle de disco

<img width="1891" height="902" alt="Detalle de un disco" src="https://github.com/user-attachments/assets/46dc3f1b-3ae7-4622-8147-91b255bfdd7c" />

El stock es de ejemplo, para poder probar la compra.

### Carrito

<img width="1881" height="887" alt="Carrito de compras" src="https://github.com/user-attachments/assets/48e6a481-c7a6-41da-9c27-485f55bbb971" />

## Qué se puede hacer

**Como cliente**
- Recorrer el catálogo filtrando por género, buscar por título o artista y paginar resultados.
- Ver el detalle de cada disco con discos relacionados del mismo artista o género.
- Armar un carrito (guardado en una cookie, funciona sin iniciar sesión) que respeta el stock disponible.
- Crear una cuenta, iniciar sesión, confirmar la compra y ver el historial y el detalle de cada pedido.
- Editar sus datos personales.

**Como administrador**
- Panel con métricas: discos, faltantes de stock, pedidos, clientes y total vendido.
- Alta, edición y baja de discos con vista previa de la tapa. Si un disco ya se vendió, se oculta en lugar de borrarse para no romper el historial.
- Gestión de géneros (no permite borrar uno que todavía tiene discos).
- Consulta de pedidos y usuarios, y cambio de rol.

## Decisiones técnicas

- **Autenticación con cookies** y **autorización por roles** (`[Authorize(Policy = "AdminOnly")]`). Las páginas de cuenta están cerradas por defecto y solo se abren las públicas con `[AllowAnonymous]`.
- **Contraseñas hasheadas** con `PasswordHasher<T>` (incluye *salt*). El login muestra el mismo mensaje si falla el email o la contraseña, para no revelar qué emails existen.
- **ViewModels** para los formularios (registro, login, perfil): separan lo que llega del formulario de la entidad que se guarda y evitan el *overposting*. El rol siempre lo asigna el servidor.
- **Protección CSRF** con `[ValidateAntiForgeryToken]` en todas las acciones POST.
- **Seeding** al iniciar la app (`Data/DatosIniciales.cs`): crea los roles y, si no hay ninguno, un usuario administrador tomado de la configuración.
- **Servicios con interfaces** (`IProductoServices`, `ICategoriaServices`) inyectados por dependencia.
- La compra descuenta stock y crea el pedido en un único `SaveChanges`. El precio se guarda en cada línea del pedido para que el historial no cambie si después se modifica el precio.
- Diseño propio sin plantillas: CSS con variables (`wwwroot/css/site.css`), tipografías Anton, Archivo e IBM Plex Mono, responsive y con foco visible para navegar con teclado.

## Cómo correrlo

Requisitos: Visual Studio 2022 con la carga de trabajo **Desarrollo de ASP.NET y web** (incluye .NET 8 y SQL Server LocalDB).

1. Clonar el repo y abrir `PaginaWeb.sln`.
2. En *Herramientas → Administrador de paquetes NuGet → Consola del Administrador de paquetes*:
   ```
   Update-Database
   ```
3. Definir el administrador inicial con *User Secrets*, para que la clave nunca quede en el repositorio. Clic derecho en el proyecto → **Administrar secretos de usuario** y pegar:
   ```json
   {
     "AdminInicial": {
       "Email": "tu-email",
       "Contrasena": "tu-clave"
     }
   }
   ```
4. Ejecutar con **F5**.
5. Entrar con ese usuario, crear un género desde *Administración → Géneros* y cargar discos.

> El usuario administrador inicial solo se crea si la base todavía no tiene ningún administrador. En producción, esos datos se configuran con variables de entorno.

## Estructura

```
Controllers/   Tienda (Home, Carrito, Account) y administración (Dashboard, Productoes, Categorias, Pedidoes, Clientes)
Models/        Entidades de la base y ViewModels de los formularios
Services/      Consultas del catálogo
Data/          Datos iniciales (roles y administrador)
Helpers/       Formato de precios y fechas para Argentina
Views/         Vistas Razor
wwwroot/css/   Estilos del sitio
```

## Próximos pasos

- Subir las tapas como archivos en lugar de usar URLs.
- Estados de pedido (pendiente, enviado, entregado) gestionados desde el panel.
- Tests automatizados de los controladores.

---

Hecho por **Agustina Borgoña**.
