# 📊 Pulse Monitoring Proxmox con Docker Compose: Monitoriza tus servidores PROXMOX con Pulse en Docker

[![GitHub](https://img.shields.io/badge/GitHub-Repositorio-blue)](https://github.com/JLalib/pulse-monitoring-docker)
[![Docker](https://img.shields.io/badge/Docker-Imagen-blue)](https://hub.docker.com/r/rcourtman/pulse)
[![License](https://img.shields.io/badge/Licencia-MIT-green)](https://github.com/JLalib/pulse-monitoring-docker/blob/main/LICENSE)

## 📋 Descripción general

Este proyecto despliega [Pulse](https://github.com/rcourtman/pulse), una herramienta de monitorización ligera y unificada para clústeres Proxmox VE y otras plataformas (Docker, Kubernetes, TrueNAS, vSphere). Con Pulse podrás visualizar de manera centralizada el estado de tus nodos, máquinas virtuales, contenedores y almacenamiento desde una interfaz web moderna y responsiva.

Pulse combina métricas, alertas inteligentes, patrullajes de salud automatizados y herramientas de investigación para ofrecer una solución de monitoring completa sin la complejidad de los stacks empresariales tradicionales.

## ✨ Características principales

- **Monitoreo unificado**: Vista única de Proxmox, Docker, Kubernetes, TrueNAS y vSphere en un mismo workspace.
- **Alertas inteligentes**: Umbrales adaptativos basados en histéresis que reducen falsos positivos y notifican vía Discord, Slack, Telegram, Email y más.
- **Pulse Patrol**: Verificaciones de salud programadas (cada 10 minutos a 7 días) que detectan fallos silenciosos como trabajos de backup fallidos, pools de almacenamiento casi llenos o VMs en bucle de reinicio.
- **Investigación y solución segura** (Pro/hosted Cloud): Análisis de causa raíz con aplicación opcional de remediación bajo políticas de seguridad y trazabilidad de auditoría.
- **Asistente de chat BYOK**: Interactúa con tu infraestructura usando lenguaje natural y tu propio modelo de IA.
- **Trae tu propio agente (MCP)**: Integra agentes personalizados como Claude Code o OpenCode mediante un servidor MCP expuesto por Pulse.
- **Seguimiento de costos**: Monitoriza el uso y gastos por proveedor/modelo de IA.
- **Descubrimiento automático**: Encuentra automáticamente nodos Proxmox en tu red.
- **Historial de métricas persistente**: Almacenamiento configurable de métricas para análisis de tendencias.
- **Vistas de recuperación**: Acceso al historial de backups, snapshots y tareas de replicación para cada plataforma soportada.
- **Seguridad por diseño**: Credenciales cifradas en reposo, alcance estricto de API y agentes deshabilitación**: Acceso al historial de backups, snapshots y tareas de replicación para cada plataforma soportada.
- **Seguridad por diseño**: Credenciales cifradas en reposo, alcance estricto de API y agentes deshabilitados por defecto.
- **Actualizaciones con un clic**: Proceso sencillo para mantener tu instancia al día.
- **SSO/OIDC/SAML**: Inicio de sesión único con múltiples proveedores.
- **Acceso móvil remoto**: Acceso seguro desde clientes Pulse Mobile con cifrado de extremo a extremo.

## 📋 Requisitos del sistema

- Docker y Docker Compose instalados
- Un host con acceso a tu clúster Proxmox VE (u otras plataformas que desees monitorizar)
- Puerto libre **7655** para acceder a la interfaz web (puede modificarse en el compose)
- Aproximadamente 512 MB de RAM y 200 MB de espacio en disco para la aplicación (más espacio para almacenamiento de métricas y configuración según uso)

## 🐳 Instalación

### Docker Compose (Método recomendado)

1. Clona este repositorio o copia los archivos `docker-compose.yml` y `README.md` en un directorio dedicado:
   ```bash
   mkdir pulse-monitoring && cd pulse-monitoring
   # Copia aquí el contenido del repositorio
   ```

2. Asegúrate de tener el siguiente `docker-compose.yml` (ya incluido en este repositorio):
   ```yaml
   version: '3'
   services:
     pulse:
       image: rcourtman/pulse:latest
       container_name: pulse
       volumes:
         - ./data:/data
       ports:
         - "7655:7655"
       restart: unless-stopped
   ```

3. Inicia el servicio:
   ```bash
   docker compose up -d
   ```

4. Abre tu navegador y visita `http://tu-host:7655` para acceder a la interfaz web de Pulse.

## ⚙️ Configuración

La primera vez que accedas a la interfaz, Pulse te guiará para realizar la configuración inicial:

1. **Agregar fuentes de datos**: Configura los nodos Proxmox que deseas monitorizar (dirección IP o hostname, y credenciales de API token o usuario/contraseña).
2. **Configurar notificaciones**: Define los canales donde deseas recibir alertas (Discord, Slack, Telegram, Email, etc.) y sus respectivos webhooks o credenciales.
3. **Ajustar Patrol y Alertas**: Personaliza la frecuencia de las verificaciones de salud y los umbrales de alerta según tus necesidades.
4. **Explorar funcionalidades adicionales**: Prueba el asistente de chat, el seguimiento de costos, las vistas de recuperación y más.

> **Nota Importante**: Toda la configuración (credenciales, fuentes de datos, preferencias de alertas, etc.) se almacena en el directorio `./data` (mapeado como volumen en el compose). Este directorio debe respaldarse periódicamente para evitar pérdida de configuración.

## 🚀 Primeros pasos

1. Después de iniciar el contenedor, accede a `http://tu-host:7655`.
2. Completa el asistente de configuración inicial para agregar tu primer nodo Proxmox.
3. Explora el panel principal para ver el resumen de tu infraestructura.
4. Navega a la sección **Patrol** para ver las verificaciones de salud programadas.
5. Visita **Alertas** para configurar notificaciones según tus umbrales deseados.
6. Prueba el **Asistente de chat** (si tienes una licencia Pro o configuraste un modelo externo) para consultar tu infraestructura en lenguaje natural.

## 💡 Casos de uso

- **Monitoreo de homelabs y pequeñas infraestructuras**: Obtén visibilidad completa de tu entorno Proxmox y cargas de trabajo asociadas sin necesidad de agentes pesados.
- **Monitoreo de entornos híbridos**: Supervisa simultáneamente servidores bare metal, máquinas virtuales, contenedores y almacenamiento desde una única interfaz.
- **Detección proactiva de problemas**: Aprovecha Pulse Patrol para identificar situaciones como trabajos de backup fallidos, casi llenos de almacenamiento o VMs inestables antes de que afecten a los usuarios.
- **Gestión centralizada de alertas**: Consolidar notificaciones de múltiples sistemas en canales de comunicación estándar para una respuesta rápida.
- **Auditoría e investigación**: Utiliza las herramientas de investigación para analizar incidentes históricos y aplicar acciones correctivas verificadas.
- **Optimización de costos**: Monitorea el consumo de recursos de IA y otros servicios para ajustar licencias y uso según sea necesario.
- **Acceso remoto seguro**: Accede a tu panel de monitoreo desde fuera de tu red local mediante una VPN o un proxy inverso con autenticación fuerte.

## 🔒 Acceso remoto seguro (opcional)

Si deseas acceder a Pulse desde fuera de tu red local de forma segura, se recomienda usar un proxy inverso como Caddy o Nginx para terminar TLS con un certificado gratuito de Let's Encrypt.

### Ejemplo de Caddyfile
```caddy
pulse.tudominio.com {
    reverse_proxy localhost:7655
    encode gzip
    header {
        # Seguridad básica de headers HTTP
        Strict-Transport-Security "max-age=31536000; includeSubDomains" ;
        X-Content-Type-Options "nosniff"
        X-Frame-Options "DENY"
        Referrer-Policy "no-referrer-when-downgrade"
    }
}
```

> **⚠️ Importante**: Asegúrate de que tu puerto 7655 no esté expuesto directamente a internet sin autenticación. El proxy inverso añade una capa de autenticación y cifrado TLS.

### Pasos para acceso remoto seguro
1. Configura un dominio o subdominio que apunte a la IP pública de tu servidor.
2. Instala y configura Caddy o Nginx con el ejemplo anterior (ajustando el dominio y la ruta).
3. Obtén automáticamente un certificado de Let's Encrypt (Caddy lo hace automáticamente).
4. Accede a `https://pulse.tudominio.com` para usar la interfaz de forma segura.

## 🛠️ Gestión y mantenimiento

### Ver registros
```bash
docker compose logs -f pulse
```

### Actualizar a la última versión
```bash
docker compose pull
docker compose up -d
```

### Reiniciar servicios
```bash
docker compose restart
```

### Ver estado de salud
```bash
docker compose ps
```

### Limpiar y comenzar desde cero
> **Advertencia**: Este comando eliminará todos los contenedores, redes, volúmenes y datos almacenados (incluida la configuración y el historial de métricas).
```bash
docker compose down -v
# Luego, si deseas comenzar de nuevo:
docker compose up -d
```

## 📝 Licencia

La configuración de Docker Compose, la documentación y los archivos adicionales proporcionados en este repositorio están bajo la [Licencia MIT](https://github.com/JLalib/pulse-monitoring-docker/blob/main/LICENSE).

El software **Pulse** en sí mismo se distribuye bajo su propia licencia (consulta el [repositorio oficial](https://github.com/rcourtman/pulse) para detalles). Esta integración solo proporciona la forma de ejecutar Pulse mediante Docker Compose y no redistribuye el binario de Pulse.

---

> ✨ **Nota**: Este repositorio contiene la configuración Docker y documentación extraída del tutorial de Genbyte: [Pulse Monitoring Proxmox con Docker Compose | Monitoriza tus servidores PROXMOX con Pulse en Docker](https://genbyte.blogspot.com/2025/09/pulse-monitoring-proxmox-con-docker.html)