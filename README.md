# 🚛 Sistema de Recolección de Basura · Salina Cruz

> 🏆 **3er lugar** en el hackatón del **Tecnológico de Salina Cruz (ITSAL)**, 2025.

Prototipo de un sistema web para **administrar el servicio de recolección de basura** de Salina Cruz, Oaxaca: rutas, camiones, colonias, incidencias en el camino, avisos al personal y la bitácora diaria.

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

<!-- Agrega aquí una captura del panel de control:
![Panel de control](docs/panel.png)
-->

## 🧩 Módulos

| Módulo | Qué muestra |
|---|---|
| **Panel de control** | Totales de usuarios, rutas activas, camiones e incidencias, y acceso a cada módulo |
| **Usuarios** | Personal del servicio con su rol: administrador, chofer o ayudante |
| **Camiones** | Unidades, placas y estado de cada camión |
| **Colonias** | Colonias atendidas, tipo de zona y nivel de prioridad |
| **Rutas** | Recorridos por fecha y turno (mañana o noche), con camión y chofer asignados |
| **Incidencias** | Problemas en la ruta: falla mecánica, bloqueo, accidente, calle inaccesible u otro |
| **Avisos** | Mensajes para el personal, con estado de leído |
| **Bitácora** | Resumen diario de cada ruta |

## 🗄️ Base de datos

El archivo [`recoleccion_basura.sql`](recoleccion_basura.sql) crea la base de datos completa en MySQL/MariaDB:

- **9 tablas**: `usuarios`, `camiones`, `colonias`, `rutas`, `ruta_colonias`, `planificacion_colonias`, `incidencias`, `avisos` y `bitacora_diaria`.
- **Llaves foráneas** que relacionan rutas con camiones, choferes y colonias, e incidencias con su ruta y colonia.
- Campos `ENUM` para estados y tipos (turno, estado de la ruta, tipo de incidencia, rol).
- Una vista, `vista_rutas_completas`, que reúne la información de cada ruta.

## 🛠️ Tecnologías

- **Frontend:** HTML, CSS, Bootstrap 5, Font Awesome y JavaScript (`fetch`)
- **Backend:** PHP con `mysqli` y consultas preparadas
- **Base de datos:** MySQL / MariaDB

## ▶️ Cómo ejecutarlo

1. Instala [XAMPP](https://www.apachefriends.org/) (Apache + MariaDB) o un entorno similar.
2. Importa `recoleccion_basura.sql` desde phpMyAdmin.
3. Ajusta los datos de conexión en `config.php/config.php`.
4. Copia el proyecto dentro de `htdocs` y abre `http://localhost/<carpeta-del-proyecto>/`.

## 🚧 Estado del proyecto

Es el **prototipo presentado en el hackatón**. El frontend y la base de datos están completos; los módulos consultan sus datos a una API en `http://localhost:8000` (ver `JS/main.js`), que **no está incluida en este repositorio**.

Siguientes pasos:
- [ ] Agregar la API que alimenta los módulos
- [ ] Guardar las contraseñas cifradas (`password_hash`)
- [ ] Inicio de sesión y permisos por rol
- [ ] Altas, ediciones y bajas desde cada módulo

## 📁 Estructura

```
├── index.html               # Panel de control
├── pages/                   # Un archivo por módulo
├── JS/main.js               # Llamadas a la API y tablas
├── Usuarios/usuarios.php    # Registro y listado de usuarios (PHP)
├── config.php/config.php    # Conexión a la base de datos
├── interfaz/css/styles.css  # Estilos
└── recoleccion_basura.sql   # Base de datos
```

---

Hecho por **Bani Rafael Juárez Barza** · [LinkedIn](https://www.linkedin.com/in/bani-rafael-juarez-barza-67711b2b2/)
