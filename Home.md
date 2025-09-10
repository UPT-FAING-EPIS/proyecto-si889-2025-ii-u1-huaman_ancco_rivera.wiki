# SIRESA Wiki

## Inicio

Bienvenido a la Wiki de **SIRESA** (Sistema de Inspección y Registro de Establecimientos de Salud y Alimentación).  
Este sistema permite la gestión, inspección y auditoría de establecimientos de comida y bebidas, facilitando la trazabilidad, transparencia y generación de reportes para autoridades y ciudadanos.

---

## Índice

- [Descripción General](#descripción-general)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Principales Funcionalidades](#principales-funcionalidades)
- [Instalación y Ejecución](#instalación-y-ejecución)
- [Documentación](#documentación)
- [Roadmap](#roadmap)
- [Equipo de Desarrollo](#equipo-de-desarrollo)

---

## Descripción General

SIRESA es una aplicación web que centraliza el registro y seguimiento de inspecciones sanitarias en establecimientos de expendio de alimentos y bebidas.  
Permite a administradores, inspectores y ciudadanos consultar información, realizar inspecciones, visualizar mapas y generar reportes detallados sobre el estado y cambios de los establecimientos.

---

## Estructura del Proyecto

```
PROYECTO_SIRESA/
├── build.xml                  # Script de construcción (Ant)
├── build/                     # Archivos generados
├── nbproject/                 # Configuración NetBeans
├── src/
│   ├── java/
│   │   ├── controlador/       # Servlets principales
│   │   ├── modelo/            # Entidades
│   │   ├── modeloDAO/         # DAOs para acceso a datos
│   │   ├── interfaces/        # Interfaces CRUD
│   │   └── util/              # Utilidades
│   └── ...
├── web/
│   ├── index.html             # Página de inicio
│   ├── *.jsp                  # Vistas JSP
│   └── media/                 # Imágenes y recursos estáticos
├── docs/                      # Documentación técnica y funcional
├── docs_md/                   # Documentación en Markdown
├── README.md                  # Descripción general
```

---

## Principales Funcionalidades

- **Gestión de Establecimientos:** Registro, edición, consulta y eliminación lógica.
- **Inspecciones:** Registro y seguimiento de inspecciones, generación de actas y notificaciones.
- **Reportes:** Gráficos y tablas por estado, periodo y resultados de inspección.
- **Historial de Cambios:** Auditoría de cambios de estado por establecimiento y global.
- **Mapa Interactivo:** Visualización geográfica de establecimientos según estado.
- **Roles de Usuario:** Administrador, Inspector y Ciudadano, con permisos diferenciados.

---

## Instalación y Ejecución

### Requisitos

- Java 8+
- Servidor de aplicaciones compatible con Jakarta EE (Tomcat, GlassFish)
- Base de datos configurada (ver documentación en [docs/](docs/))
- NetBeans (opcional, para desarrollo)

### Compilación

Ejecuta `ant build` o usa NetBeans para compilar el proyecto.

### Despliegue

Copia el contenido de `build/web/` al directorio webapps de tu servidor.  
Configura la base de datos en los archivos de conexión (`config/Conexion.java`).

### Acceso

Ingresa a la aplicación vía navegador en la URL configurada (ejemplo: `http://localhost:8080/PROYECTO_SIRESA/web/index.html`).

---

## Documentación

- Manual de usuario y técnico en [docs/](docs/)
- Diccionario de datos, estándares y microservicios en [docs/](docs/)
- Diagramas y especificaciones funcionales en [docs_md/](docs_md/)
- Documentación y estándares: Ver archivos en [docs/](docs/)

---

## Roadmap

### Fase 1: MVP y Estabilización
- CRUD de establecimientos y usuarios
- Registro y consulta de inspecciones
- Visualización de estado y historial de cambios
- Reportes básicos y gráficos

### Fase 2: Mejoras de Usabilidad y Seguridad
- Validaciones avanzadas en formularios
- Mejorar feedback de errores y mensajes al usuario
- Implementar control de sesiones y expiración segura
- Auditar y reforzar roles y permisos

### Fase 3: Integraciones y Automatización
- Integrar notificaciones por correo electrónico
- Exportar reportes a PDF/Excel
- API REST para consulta externa
- Automatización de backups y logs

### Fase 4: Escalabilidad y Nuevas Funcionalidades
- Soporte para múltiples municipios/regiones
- Dashboard analítico avanzado
- Integración con sistemas externos (RENIEC, SUNAT, etc.)
- Mobile-friendly y PWA

---

## Equipo de Desarrollo

- Bruno Ancco Suaña
- Roberto Huaman Rivera
- Augusto Rivera Muñoz
