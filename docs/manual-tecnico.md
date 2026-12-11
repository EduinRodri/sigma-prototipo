# Manual técnico de SIGMA

Sistema web para controlar el efectivo y los gastos de mantenimiento de una flota de camiones.

## Tecnología

| Componente | Herramienta | Para qué sirve |
|---|---|---|
| Lenguaje | Python 3.13 (orientado a objetos) | Todo el código del servidor |
| Framework web | Django 5.2 | Rutas, formularios, usuarios y acceso a datos |
| Base de datos | SQLite en local, PostgreSQL (Neon) en el servidor | Guardar la información |
| Publicación | Render y Gunicorn | Dejar el sistema disponible en internet |
| Archivos estáticos | WhiteNoise | Entregar estilos e imágenes |
| Dependencias | uv | Instalar las mismas versiones en cualquier equipo |

## Arquitectura

Django separa el sistema en capas (patrón modelo, vista, plantilla):

1. El navegador pide una dirección y `urls.py` decide qué función la atiende.
2. La **vista** (`views.py`) recibe los datos y llama al modelo.
3. El **modelo** (`models.py`) aplica las reglas del negocio y guarda en la base de datos.
4. La **plantilla** (`templates/`) arma la pantalla que ve el usuario.

Las reglas viven en los modelos y no en las pantallas. Así se cumplen sin importar desde dónde se haga la operación.

## Estructura de carpetas

| Ruta | Contenido |
|---|---|
| `config/` | Configuración general y rutas principales |
| `nucleo/models.py` | Clases del negocio y sus reglas |
| `nucleo/roles.py` | Los tres roles y la comprobación de permisos |
| `nucleo/views.py` | Pantallas de fondo, anticipos, gastos, flota y reportes |
| `nucleo/catalogos.py` | Pantallas de los catálogos |
| `nucleo/forms.py` | Formularios y validación de lo que se escribe |
| `nucleo/urls.py` | Direcciones de cada pantalla |
| `nucleo/templates/` y `nucleo/static/` | Diseño de la interfaz |
| `nucleo/tests.py` | Pruebas automáticas |

## Clases principales

| Clase | Responsabilidad | Métodos importantes |
|---|---|---|
| `Catalogo` | Clase base abstracta con nombre y estado activo | `__str__` |
| `Conductor`, `Proveedor`, `Categoria` | Heredan de `Catalogo` | Los heredados |
| `Camion` | Vehículo de la flota | `foto` |
| `RecargaFondo` | Dinero que entra al fondo | `registrar` |
| `Fondo` | Calcula el saldo, no guarda datos | `saldo`, `en_descubierto` |
| `Anticipo` | Efectivo entregado a un técnico | `entregar`, `disponible`, `registrar_gasto`, `cerrar` |
| `Gasto` | Reparación pagada con un anticipo | `aprobar`, `rechazar`, `anular` |
| `Soporte` | Factura o foto de un gasto | `validar` |
| `Rol` | Nombres de los tres roles | `tiene_rol`, `exigir_rol` (funciones del módulo) |
| `ReglaDeNegocio`, `SinPermiso` | Errores propios del sistema | Heredan de `Exception` |

## Modelo de datos

| Relación | Tipo |
|---|---|
| Un técnico recibe muchos anticipos | Uno a muchos |
| Un anticipo tiene muchos gastos | Uno a muchos |
| Cada gasto pertenece a un camión, una categoría y un proveedor | Muchos a uno |
| Cada gasto tiene un soporte | Uno a uno |
| Un gasto puede reemplazar a un gasto anulado | Uno a uno |

El saldo del fondo no se guarda en ninguna tabla. Se calcula cada vez: `recargas - anticipos entregados + sobrantes devueltos`.

## Reglas de negocio

1. Un anticipo se puede entregar aunque el fondo no alcance. El saldo queda negativo y se muestra una alerta.
2. Un gasto descuenta del anticipo desde que se registra, aunque siga pendiente. No puede superar lo disponible.
3. Un gasto aprobado no se edita ni se borra. Si tiene un error, gerencia lo anula con un motivo y el técnico registra el correcto.
4. Nadie aprueba un gasto que registró él mismo.
5. Todo gasto lleva soporte en PDF, JPG o PNG de máximo 2 MB.
6. Un anticipo solo se cierra cuando no tiene gastos pendientes. El sobrante vuelve al fondo.

## Roles

| Rol | Puede |
|---|---|
| Dirección (gerencia) | Aprobar, rechazar y anular gastos; entregar anticipos; ver reportes |
| Administrativa | Registrar recargas, entregar y cerrar anticipos, manejar catálogos |
| Técnico | Registrar gastos de sus anticipos y ver solo lo propio |

## Instalación

Requisitos: Python 3.13 y uv.

```bash
git clone https://github.com/EduinRodri/sigma-prototipo.git
cd sigma-prototipo
uv sync
uv run python manage.py migrate
uv run python manage.py datos_ejemplo
uv run python manage.py runserver
```

Abrir http://localhost:8000. Los usuarios de prueba están en el `README.md`.

## Pruebas

```bash
uv run python manage.py test
```

El proyecto tiene 60 pruebas automáticas que revisan las reglas de negocio, los permisos y las pantallas.

## Publicación

Render ejecuta `build.sh` en cada despliegue: instala las dependencias, reúne los archivos estáticos, aplica las migraciones y carga los datos de ejemplo.

| Variable de entorno | Uso |
|---|---|
| `SECRET_KEY` | Llave secreta de Django |
| `DEBUG` | `0` en el servidor |
| `ALLOWED_HOSTS` | Dominios permitidos |
| `DATABASE_URL` | Conexión a PostgreSQL |
| `SIGMA_CLAVE_DEMO` | Contraseña de los usuarios de prueba |

## Seguridad

- Las contraseñas se guardan cifradas con el sistema de usuarios de Django.
- Cada operación comprueba el rol antes de ejecutarse.
- El tipo de un soporte se revisa por el contenido del archivo y no por su nombre.
- Al registrar un gasto se bloquea el anticipo, para que dos registros simultáneos no superen lo disponible.
- Las claves se leen de variables de entorno y no están en el código.

## Limitaciones

- El servidor gratuito se suspende por inactividad: la primera visita puede tardar.
- No hay notificaciones por correo ni aplicación móvil nativa. Quedaron fuera del alcance.
