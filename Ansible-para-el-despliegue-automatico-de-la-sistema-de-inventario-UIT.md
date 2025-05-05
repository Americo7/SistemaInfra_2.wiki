# Despliegue Automatizado de una Aplicación RedwoodJS con Ansible

Este repositorio contiene un *playbook* de Ansible para el **despliegue automatizado** de una aplicación **RedwoodJS**. El playbook (`deploy.yml`) realiza tareas como la instalación de dependencias, configuración del entorno, despliegue del código, y puesta en marcha del sistema con Nginx y PM2.

---

## Requisitos previos

- **Sistema Operativo**: Debian/Ubuntu en servidores destino.
- **Máquina de control** con Ansible instalado.
- **Acceso SSH** al usuario `agetic` con permisos sudo.
- **Dependencias** como Python 3, Ansible, conexión a internet en los servidores, acceso a la base de datos PostgreSQL.

---

## Estructura del proyecto

```
ansible3/
├── inventory.ini
├── deploy.yml
├── vars.yml
└── templates/
    ├── nginx.config.j2
    └── env.j2
```

### Archivos clave

- `inventory.ini`: Define los servidores donde se desplegará la app.
- `vars.yml`: Variables globales como rutas, versiones, DB, nombre del repositorio, etc.
- `deploy.yml`: Playbook principal de Ansible.
- `templates/nginx.config.j2`: Plantilla de configuración para Nginx.
- `templates/env.j2`: Plantilla del archivo `.env` para conexión a PostgreSQL.

---

## Instrucciones paso a paso

1. **Clonar este repositorio**:

   ```bash
   git clone https://github.com/Americo7/SistemaInfra_2
   cd SistemaInfra_2
   cd ansible3
   ```

2. **Configurar `inventory.ini`** con las IPs y claves SSH adecuadas.

3. **Revisar y ajustar `vars.yml`** según tu entorno:

   - `app_repo`, `app_dir`, `postgresql_host`, etc.

4. **Instalar Ansible** (si no está instalado):

   ```bash
   sudo apt update && sudo apt install -y ansible
   ```

5. **Ejecutar el playbook**:

   ```bash
   ansible-playbook -i inventory.ini deploy.yml
   ```

   Si necesitas contraseña sudo:

   ```bash
   ansible-playbook -i inventory.ini deploy.yml -K
   ```

6. **Verifica el despliegue**:

   - `pm2 list` debe mostrar `redwood-api` en ejecución.
   - `systemctl status nginx` debe indicar que está activo.
   - Revisa que el sitio esté disponible en el navegador.

---

## Detalles del Playbook

- Instala NVM, Node.js, Yarn, PM2.
- Clona el repositorio.
- Instala dependencias con `yarn install`.
- Ejecuta `yarn rw build`.
- Usa PM2 para levantar el backend (`yarn rw serve api`).
- Usa Nginx como proxy reverso y para servir archivos estáticos.

---

## Ejemplo de salida

```bash
$ ansible-playbook -i inventory.ini deploy.yml

PLAY [Despliegue Automatizado de RedwoodJS] ****************************************

TASK [Actualizar paquetes del sistema] ********************************************
ok: [192.168.24.58]

TASK [Instalar paquetes requeridos] ***********************************************
changed: [192.168.24.58]

... (más tareas ejecutándose) ...

TASK [Mostrar estado de Nginx] *****************************************************
ok: [192.168.24.58]
```

---
