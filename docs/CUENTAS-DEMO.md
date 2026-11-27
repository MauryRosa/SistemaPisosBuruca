# Cuentas demo para la defensa

Cuentas de **demostración** definidas en `supabase/seed.sql`. Sirven solo para presentar el proyecto; **no son cuentas reales** y deben eliminarse (o cambiarles la contraseña) después de la defensa.

## Credenciales

Contraseña de las tres cuentas: `DemoPisos2026!`

| Usuario | Rol | Qué ve en el menú | Qué demostrar |
|---|---|---|---|
| `admin` | Administrador | Todo: Inicio, Stock, Pedidos, Entradas, Salidas, Traslados, Reservas, Conteos, Aprobaciones, Reportes, Bitácora, Catálogo, Proveedores, Ubicaciones, Usuarios | Aprobar la merma pendiente, reportes, bitácora y administración de usuarios |
| `bodega` | Jefe de bodega | Inicio, Stock, Entradas, Salidas, Traslados, Reservas, Conteos | Registrar una entrada, una salida y un traslado |
| `vendedora1` | Vendedora | Consulta de stock y Pedidos a proveedor | Buscar productos y filtrar por ubicación |

En el login se escribe solo el **usuario** (por ejemplo `admin`); la aplicación lo convierte en `admin@pisosburuca.local` con el valor de `VITE_AUTH_DOMAIN`.

## Cómo crearlas en el proyecto de Supabase alojado

Quien administre el proyecto (Mauricio) tiene dos opciones, una vez aplicadas las migraciones:

1. **Rápida:** ejecutar `supabase/seed.sql` en el *SQL Editor*. Crea las tres cuentas, las ubicaciones, proveedores, productos de ejemplo, saldos, dos ventas aprobadas, una merma pendiente de aprobación y una reserva activa. Es la opción más simple para la demo.
2. **Manual:** en *Authentication > Users > Add user*, crear `admin@pisosburuca.local`, `bodega@pisosburuca.local` y `vendedora1@pisosburuca.local` con la contraseña de arriba y *Auto Confirm User* activado. Luego insertar cada fila en `public.usuarios` con el mismo `id` de Auth, el nombre, el usuario y el rol (`administrador`, `jefe_bodega`, `vendedora`).

## Antes y después de la defensa

- Verificar que cada cuenta inicia sesión y ve el menú de su rol.
- Tener a mano la merma pendiente (MER) para que el administrador la apruebe en vivo.
- **Al terminar:** borrar las cuentas demo o cambiarles la contraseña, y crear las cuentas reales desde la pantalla *Usuarios*. La contraseña de este archivo es pública en el repositorio.
