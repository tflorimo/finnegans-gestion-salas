# 🏢 Finnegans - Gestor de Eventos y Salas In-Situ

<div align="center">

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

Sistema integral para la gestión y reserva de salas de reuniones con sincronización de Google Calendar y pronósticos de uso mediante Machine Learning.

[Instalación](#-instalación-rápida) •
[Documentación](#-documentación) •
[Arquitectura](#-arquitectura)

</div>

---

## 📋 Descripción

Finnegans es una aplicación empresarial diseñada para optimizar la gestión de salas de reuniones. Permite:

- 📅 **Sincronización automática** con Google Calendar
- ✅ **Check-in** de reuniones para confirmar asistencia
- 📊 **Pronósticos de uso** mediante Prophet (ML)
- 🔐 **Autenticación segura** con Google OAuth 2.0
- 📧 **Notificaciones** por correo electrónico
- 📈 **Auditoría completa** de acciones del sistema

---

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                         DOCKER COMPOSE                          │
├────────────────┬────────────────┬────────────────┬──────────────┤
│     MySQL      │    Backend     │    Frontend    │   Prophet    │
│    (Base de    │   (API REST)   │    (React +    │    (ML -     │
│     Datos)     │   Node.js/TS   │     Nginx)     │   Python)    │
│     :3306      │     :3000      │      :80       │  (cron job)  │
└────────────────┴────────────────┴────────────────┴──────────────┘
```

### Tecnologías Utilizadas

| Capa | Tecnología |
|------|------------|
| **Frontend** | React, TypeScript, Vite, Material UI |
| **Backend** | Node.js, Express, TypeScript, Sequelize |
| **Base de Datos** | MySQL 8.0 |
| **ML/Pronósticos** | Python 3, Prophet (Meta) |
| **Infraestructura** | Docker, Docker Compose, Nginx |

---

## ⚡ Instalación Rápida

### Prerrequisitos

- Docker 20.10+
- Docker Compose 2.0+
- Credenciales de Google Cloud (ver Manual del Producto, *entregado a la empresa)*

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/tflorimo/finnegans.git
cd finnegans

# 2. Configurar variables de entorno
cp .env.example .env
# Editar .env con sus valores

# 3. Agregar credenciales de Google
Recuerde que service_account_key.json se obtiene siguiendo el Manual de Producto, apartado 3, "Configuracion de Google Workspace y Google Cloud".
# - Copiar service_account_key.json a backend/auth/

# 4. Armar el .env.production para Vite correspondientemente, teniendo .env.production.example como ejemplo.
cp .env.production.example .env.production

# 5. Construir y ejecutar
docker compose up -d --build

# 6. Verificar el estado
docker ps
```

Ahora puede acceder a la aplicación en `http://localhost:5173`

---

## 📁 Estructura resumida del proyecto

```
Finnegans-App/
├── 📄 docker-compose.yml    # Orquestación de contenedores
├── 📄 .env.example          # Plantilla de variables de entorno
├── 📂 backend/              # API REST (Node.js + TypeScript)
│   ├── 📂 src/
│   │   ├── 📂 controllers/  # Controladores de rutas
│   │   ├── 📂 services/     # Lógica de negocio
│   │   ├── 📂 models/       # Modelos de Sequelize
│   │   ├── 📂 routes/       # Definición de endpoints
│   │   └── 📂 middleware/   # Autenticación y manejo de errores
│   └── 📄 Dockerfile
├── 📂 frontend/             # Aplicación React
│   ├── 📂 src/
│   │   ├── 📂 components/   # Componentes reutilizables
│   │   ├── 📂 pages/        # Vistas principales
│   │   ├── 📂 services/     # Llamadas a API
│   │   └── 📂 context/      # Estado global
│   └── 📄 Dockerfile
├── 📂 prophet/              # Servicio de pronósticos (Python)
│   ├── 📄 finn_prophet.py   # Script de predicción
│   └── 📄 Dockerfile
└── 📂 init/                 # Scripts de inicialización DB
    └── 📄 init.sql
```
> ⚠️ Docker inyectará sus variables de entorno definidas en el archivo YAML al proyecto del backend, por ende no es necesario que backend/ tenga un .env.
---

## ⚙️ Configuración

### Vista general de variables de entorno

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `MYSQL_ROOT_PASSWORD` | Contraseña root de MySQL | `secure_password` |
| `MYSQL_DATABASE` | Nombre de la base de datos | `finnegans_db` |
| `JWT_SECRET` | Clave secreta para tokens | `min_32_chars_secret` |
| `GOOGLE_CLIENT_ID` | ID de cliente OAuth | `xxx.apps.googleusercontent.com` |
| `GOOGLE_CLIENT_SECRET` | Secreto de cliente OAuth | `GOCSPX-xxx` |

> 📖 Ver `.env.example` para la lista completa de variables.

### Configuración de Prophet (Cron)

El servicio de pronósticos debe ejecutarse semanalmente:

```bash
# Editar crontab
crontab -e

# Agregar línea (domingos a las 18:00)
0 18 * * 0 cd /ruta/al/proyecto && docker compose run --rm finnegans_prophet
```
> ⚠️ Ajustar según sistema operativo (Ubuntu Server, Debian, Redhat, etc).


---

## 🔧 Comandos Útiles

```bash
# Ver logs en tiempo real
docker compose logs -f

# Reiniciar un servicio
docker compose restart backend

# Ejecutar Prophet manualmente
docker compose run --rm finnegans_prophet

# Acceder a la base de datos
docker compose exec mysql mysql -u root -p

# Reconstruir sin caché
docker compose build --no-cache

# Detener y eliminar contenedores
docker compose down

# Detener y eliminar incluyendo volúmenes
docker compose down -v
```

---

## 📚 Documentación de referencia

| Documento | Descripción |
|-----------|-------------|
| Manual de Despliegue | Guía completa de instalación *(entregado a la empresa)* |
| Manual del Producto | Configuración de Google Cloud *(entregado a la empresa)* |

---

## 🔒 Seguridad

- ⚠️ **No commitear** el archivo `.env` ni credenciales
- 🔐 Las credenciales de Google deben mantenerse seguras
- 🔄 Rotar JWT_SECRET periódicamente en producción
- 📝 El archivo `.gitignore` excluye archivos sensibles

---

## 📄 Licencia

Este proyecto es propiedad de **Finnegans**. Todos los derechos reservados.

---

## 👥 Equipo de Desarrollo

Desarrollado por el Grupo 9 de Proyecto Final - 2025 2C

---

<div align="center">

**[⬆ Volver arriba](#-finnegans---sistema-de-gestión-de-salas-de-reuniones)**

</div>