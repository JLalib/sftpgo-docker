# 🚀 SFTPGo Docker - Servidor Multi-Protocolo de Transferencia de Archivos

[![GitHub Stars](https://img.shields.io/github/stars/drakkan/sftpgo?style=for-the-badge&logo=github)](https://github.com/drakkan/sftpgo)
[![Docker Pulls](https://img.shields.io/docker/pulls/drakkan/sftpgo?style=for-the-badge&logo=docker)](https://hub.docker.com/r/drakkan/sftpgo)
[![License](https://img.shields.io/badge/License-AGPL--3.0-orange?style=for-the-badge)](https://www.gnu.org/licenses/agpl-3.0.html)
[![Go Version](https://img.shields.io/badge/Go-1.27-00ADD8?style=for-the-badge&logo=go)](https://golang.org)
[![Debian](https://img.shields.io/badge/Base-Debian%20trixie--slim-A81D33?style=for-the-badge&logo=debian)](https://www.debian.org)

## 📋 Descripción general

**SFTPGo** es un servidor de transferencia de archivos orientado a eventos, desarrollado en Go, que implementa de forma nativa los protocolos **SFTP, HTTP/S, FTP/S y WebDAV** en una única instancia. Permite utilizar backends de almacenamiento locales (sistema de archivos estándar y cifrado) y en la nube (S3 compatible, Google Cloud Storage, Azure Blob Storage, otros servidores SFTP).

Incluye interfaces de administración web (**WebAdmin**) y cliente web (**WebClient**) para gestión de usuarios, configuración y operación de archivos desde el navegador. El proyecto se distribuye bajo licencia **AGPL-3.0** y ofrece una edición Community de código abierto y una edición Enterprise con características avanzadas, soporte comercial y certificación ISO 27001.

Este repositorio proporciona la configuración Docker Compose lista para producción para desplegar SFTPGo de forma sencilla y segura.

## ✨ Características principales

- 🔄 **Múltiples protocolos**: SFTP, HTTP/S, FTP/S y WebDAV en una sola instancia
- ☁️ **Backends versátiles**: Local, Local cifrado, S3, Google Cloud Storage, Azure Blob, SFTP remoto
- 🖥️ **WebAdmin**: Panel de control basado en navegador para gestión completa
- 🌐 **WebClient**: Interfaz de usuario final para operaciones de archivos sin cliente de escritorio
- 🔐 **Autenticación multifactor**: TOTP (Google Authenticator, Authy) y WebAuthn (FIDO2, Windows Hello, Touch ID)
- 🔒 **Cifrado en reposo**: Backend de sistema de archivos cifrado transparente
- 📊 **Métricas Prometheus**: Exportador integrado para monitorización
- 🌍 **Proxy Protocol**: Soporte v1 y v2 para preservar IP cliente detrás de balanceadores
- 🌐 **Internacionalización**: Traducciones gestionadas vía Crowdin
- ⚡ **Arquitectura orientada a eventos**: Hooks para lógica personalizada pre/post operaciones

## 📋 Requisitos del sistema

- Docker Engine 20.10+ o Docker Compose v2
- Sistema operativo Linux (imagen base Debian trixie-slim)
- Mínimo 512 MB RAM recomendados para instancia básica
- Puertos de red disponibles:
  - `22` (SFTP)
  - `80/443` (HTTP/S)
  - `21/990` (FTP/S)
  - `8080` (WebAdmin/WebClient por defecto)
- Volúmenes persistentes para:
  - Datos: `/srv/sftpgo/data`
  - Backups: `/srv/sftpgo/backups`
  - Configuración: `/etc/sftpgo`
  - Librería: `/var/lib/sftpgo`

## 🐳 Instalación

### Despliegue con Docker Compose (recomendado)

Crea un archivo `docker-compose.yml` con el siguiente contenido. Ajusta puertos, volúmenes y variables de entorno según tu entorno.

```yaml
version: "3.8"

services:
  sftpgo:
    image: ghcr.io/drakkan/sftpgo:latest
    container_name: sftpgo
    restart: unless-stopped
    ports:
      - "22:22"     # SFTP
      - "80:80"     # HTTP
      - "443:443"   # HTTPS
      - "21:21"     # FTP
      - "990:990"   # FTPS
      - "8080:8080" # WebAdmin / WebClient
    volumes:
      - sftpgo_data:/srv/sftpgo/data
      - sftpgo_backups:/srv/sftpgo/backups
      - sftpgo_config:/etc/sftpgo
      - sftpgo_lib:/var/lib/sftpgo
    environment:
      - SFTPGO_LOG_FILE_PATH=  # Logs a stdout para docker logs
    user: "1000:1000"

volumes:
  sftpgo_data:
  sftpgo_backups:
  sftpgo_config:
  sftpgo_lib:
```

Inicia el servicio:

```bash
docker compose up -d
```

### Construcción de imagen personalizada (opcional)

Si necesitas compilar tu propia imagen (por ejemplo, deshabilitando características S3/GCS), usa los argumentos de build `FEATURES` y `DOWNLOAD_PLUGINS` definidos en el Dockerfile oficial.

```bash
docker build \
  --build-arg FEATURES=nos3,nogcs \
  --build-arg DOWNLOAD_PLUGINS=true \
  -t mi-sftpgo:custom .
```

## ⚙️ Configuración

1. **Accede a WebAdmin**: Abre `http://IP_HOST:8080/admin` en tu navegador
2. **Crea usuario administrador**: El primer acceso requiere crear un usuario admin mediante CLI o variables de entorno (ver documentación oficial)
3. **Configura almacenamiento**: Define backends (local, S3, GCS, Azure, SFTP remoto) en la sección "Data Providers"
4. **Crea usuarios y grupos**: Asigna permisos, cuotas, directorios home y protocolos permitidos
5. **Configura certificados**: Gestiona certificados TLS para HTTPS/FTPS desde la interfaz o montando archivos
6. **Define eventos y hooks**: Configura webhooks, scripts o acciones personalizadas pre/post operaciones
7. **Ajusta métricas**: Habilita endpoint Prometheus en `/metrics` para monitorización
8. **Configura Proxy Protocol**: Si usas balanceador de carga, habilita v1/v2 en listeners correspondientes

## 🚀 Primeros pasos

1. **Clona o descarga** este repositorio con la configuración Docker Compose
2. **Crea los directorios** de volúmenes en el host (opcional, Docker los crea automáticamente):
   ```bash
   mkdir -p /srv/sftpgo/{data,backups,config,lib}
   ```
3. **Ajusta permisos** si usas usuario no root (UID/GID 1000:1000):
   ```bash
   chown -R 1000:1000 /srv/sftpgo
   ```
4. **Levanta el contenedor**:
   ```bash
   docker compose up -d
   ```
5. **Verifica logs**:
   ```bash
   docker logs -f sftpgo
   ```
6. **Accede a WebAdmin** en `http://IP_HOST:8080/admin` y crea tu usuario administrador:
   ```bash
   docker exec -it sftpgo sftpgo admin user add --username admin --password "clave_segura" --permissions "*"
   ```
7. **Configura tu primer backend de almacenamiento** y usuarios finales desde WebAdmin

## 💡 Casos de uso

- 🔄 **Sustitución de servidores FTP/SFTP legacy** manteniendo compatibilidad con clientes existentes
- ☁️ **Puerta de enlace unificada** para exponer almacenamiento en la nube (S3, GCS, Azure Blob) mediante protocolos estándar
- 🤝 **Intercambio seguro con socios comerciales** usando SFTP/FTPS con autenticación multifactor
- 🌐 **Portal de archivos web** para usuarios internos/externos sin instalar software cliente
- ⚙️ **Integración en pipelines CI/CD** para artefactos y transferencias automatizadas vía API REST
- 🔐 **Cumplimiento de cifrado en reposo** y auditoría de accesos con logs detallados

## 🔒 Acceso remoto seguro

Para exponer SFTPGo a Internet de forma segura:

1. **Usa un reverse proxy** (Traefik, Nginx Proxy Manager, Caddy) con terminación TLS
2. **Restringe puertos** expuestos: solo 80/443 para HTTP/S/WebDAV y 22 para SFTP si es estrictamente necesario
3. **Habilita MFA obligatorio** para todos los usuarios administrativos y preferiblemente para usuarios finales
4. **Configura fail2ban** o similar para proteger contra fuerza bruta en puerto SFTP
5. **Usa claves SSH** en lugar de contraseñas para accesos SFTP automatizados
6. **Aísla en red Docker** separada y usa firewall de host para limitar acceso a puertos de gestión

## 🛠️ Gestión y mantenimiento

### Actualización de versión

```bash
docker compose pull
docker compose up -d
```
Los datos persisten en volúmenes nombrados.

### Backup de configuración y base de datos

Los backups automáticos se guardan en `/srv/sftpgo/backups` (volumen `sftpgo_backups`). Incluyen configuración, base de datos de usuarios y claves. Programa copias externas de este volumen.

### Rotación de logs

Los logs salen por stdout (configurado con `SFTPGO_LOG_FILE_PATH=""`). Gestiona rotación con el driver de logging de Docker (`json-file`, `journald`, `syslog`, etc.).

### Comandos CLI útiles

```bash
# Ayuda general
docker exec -it sftpgo sftpgo --help

# Crear usuario administrador
docker exec -it sftpgo sftpgo admin user add --username admin --password "clave_segura" --permissions "*"

# Verificar configuración
docker exec -it sftpgo sftpgo config check

# Ejecutar migraciones de BD
docker exec -it sftpgo sftpgo migrate

# Acceder a shell del contenedor
docker exec -it sftpgo /bin/bash
```

## 📝 Licencia

Este proyecto se distribuye bajo licencia **AGPL-3.0**. Consulta el archivo [LICENSE](https://www.gnu.org/licenses/agpl-3.0.html) para más detalles.

SFTPGo ofrece edición **Community** (código abierto, AGPL-3.0) y edición **Enterprise** (características avanzadas, soporte comercial, certificación ISO 27001).

---

> 📖 **Artículo original**: [SFTPGo: Servidor de transferencia de archivos multi-protocolo con soporte para almacenamiento en la nube](https://genbyte.blogspot.com/2026/11/sftpgo-servidor-de-transferencia-de.html)  
> 🎥 **Vídeo tutorial**: [Canal GENBYTE en YouTube](https://www.youtube.com/@GENBYTE)  
> 📚 **Documentación oficial**: [docs.sftpgo.com](https://docs.sftpgo.com/latest/)  
> 💬 **Soporte comunitario**: [GitHub Discussions](https://github.com/drakkan/sftpgo/discussions)