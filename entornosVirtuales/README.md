# 🧑‍💻 Sistema de Usuarios

Sistema modular en Python para gestión de usuarios por consola, con soporte de variables de entorno mediante `python-dotenv`.

---

## Estructura del Proyecto

```
sistema_usuarios/
│── app/
│   │── __init__.py
│   │── images/
│   │   │── ejem1.png
│   │   └── ... (hasta ejem10.png)
│   │── usuarios/
│   │   │── __init__.py
│   │   │── gestor.py
│   │   └── validaciones.py
│   └── config/
│       │── __init__.py
│       └── settings.py
│── venv/
│── .env
│── .env.example
│── main.py
│── requirements.txt
└── README.md
```

---

## Crear el Entorno Virtual

```bash
# Windows
python -m venv venv

# macOS / Linux
python3 -m venv venv
```

Activarlo:

```bash
# Windows (CMD)
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

---

## Instalar Dependencias

```bash
pip install -r requirements.txt
```

`requirements.txt`:

```
python-dotenv==1.2.2
```

---

## Ejecución del Proyecto

```bash
python main.py
```

Salida esperada en consola:

```
[CONFIG] Archivo .env cargado correctamente.
[CONFIG] Proceso de inicialización finalizado.

--- Mi App | Admin: root ---
1. Agregar usuario
2. Listar usuarios
3. Eliminar usuario
4. Salir
```

---

## Variables de Entorno

Copia el archivo de ejemplo y edítalo:

```bash
cp .env.example .env
```

Contenido del `.env.example`:

```env
APP_NAME="Nombre de tu Aplicación"
VERSION="1.0.0"
ADMIN_USER="TuUsuarioAquí"
```

| Variable      | Descripción                     | Valor por defecto |
|---------------|---------------------------------|-------------------|
| `APP_NAME`    | Nombre que aparece en el menú   | `Sistema Base`    |
| `VERSION`     | Versión del sistema             | `1.0.0`           |
| `ADMIN_USER`  | Usuario administrador mostrado  | `Invitado`        |

> ⚠️ El archivo `.env` está en `.gitignore` y **no debe subirse al repositorio**.

---

## Módulos y Paquetes

### `main.py`
Punto de entrada. La función `menu()` arranca la configuración, presenta el menú en bucle y maneja excepciones (`ValueError`, `IndexError`) para entradas inválidas.

---

### `app/config/settings.py`
Clase `Config` con método estático `cargar_configuracion()` que carga el `.env` con `load_dotenv()` y asigna los valores con `os.getenv()`. Si no encuentra el archivo, usa valores por defecto.

```python
from app.config.settings import Config
Config.cargar_configuracion()
print(Config.APP_NAME)  # → valor del .env o "Sistema Base"
```

---

### `app/usuarios/gestor.py`

| Función                           | Descripción                                    |
|-----------------------------------|------------------------------------------------|
| `registrar_usuario(nombre, edad)` | Agrega un dict `{nombre, edad}` a la lista     |
| `listar_usuarios()`               | Retorna todos los usuarios formateados         |
| `eliminar_usuario(indice)`        | Elimina por índice, lanza `IndexError` si falla|

---

### `app/usuarios/validaciones.py`

| Función                  | Regla                                       |
|--------------------------|---------------------------------------------|
| `validar_nombre(nombre)` | Mínimo 3 caracteres                         |
| `validar_edad(edad_str)` | Entero entre 0 y 110                        |

---

## Arquitectura Modular

```
Entrada de usuario (main.py)
        │
        ├──▶ Configuración (app/config/settings.py)
        │        └─ Lee variables de entorno con python-dotenv
        │
        └──▶ Lógica de negocio (app/usuarios/)
                 ├─ gestor.py       → operaciones CRUD
                 └─ validaciones.py → reglas de validación
```

Cada carpeta es un **paquete Python** con su `__init__.py`, lo que permite importaciones limpias y escalar el proyecto fácilmente:

```python
from app.config.settings import Config
from app.usuarios import gestor
from app.usuarios.validaciones import validar_nombre, validar_edad
```

---

## Capturas del Proyecto

![Captura 1](app/images/ejem2.png)
![Captura 2](app/images/ejem3.png)
![Captura 3](app/images/ejem4.png)
![Captura 4](app/images/ejem6.png)

---

## Reflexión

Trabajar en este proyecto me ayudó a entender la importancia de organizar el código desde el inicio. Tener `gestor.py`, `validaciones.py` y `settings.py` en módulos separados hace que cada archivo tenga una sola responsabilidad, lo que facilita encontrar errores y modificar partes del sistema sin romper las demás.

El uso de `python-dotenv` me pareció una práctica esencial: poder cambiar el nombre de la app, la versión o el usuario administrador sin tocar el código fuente demuestra lo importante que es separar la configuración del comportamiento. Además, aprendí que un buen `.env.example` documenta implícitamente qué necesita el proyecto para funcionar.

Finalmente, entender los **paquetes Python** (`__init__.py`) me dio una base sólida para proyectos más grandes, donde la estructura modular no es opcional sino necesaria para que el equipo pueda trabajar en paralelo sin conflictos.

---

## Sustentación

- **Enlace al video (Loom):**