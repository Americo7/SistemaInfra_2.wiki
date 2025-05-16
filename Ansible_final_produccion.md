# 📦 Proyecto Ansible: Despliegue Automático de Sistema RedwoodJS

Este proyecto Ansible automatiza el despliegue de una aplicación **RedwoodJS** sobre una arquitectura que incluye:

- ✅ Node.js y PM2 para backend
- ✅ PostgreSQL como base de datos (ya existente)
- ✅ NGINX para el frontend
- ✅ Gestión modular mediante roles Ansible

---

## 📁 Estructura del Proyecto

```
ansible_redwood_full/
├── site.yml                  # Playbook principal
├── inventory.ini             # Hosts destino (IP/hostname)
├── vars.yml                  # Variables globales del sistema
├── templates/
│   ├── env.j2                # Variables de entorno para la app
│   └── nginx.config.j2       # Plantilla de configuración NGINX
└── roles/
    ├── common/               # Tareas base comunes a todos los nodos
    ├── node/                 # Instalación y configuración de Node.js
    ├── pm2/                  # Configuración de PM2
    ├── nginx/                # Reverse proxy para la app
    ├── postgresql/           # Conexión a PostgreSQL (base ya existente)
    └── app/                  # Despliegue de la aplicación RedwoodJS
```

---

## ⚙️ Descripción de Roles

### 🔧 `common`
- Actualiza el sistema operativo
- Instala paquetes base como `curl`, `git`, `build-essential`

### 🖥️ `node`
- Instala Node.js (versión específica desde NodeSource)
- Verifica su instalación correcta

### 🚀 `pm2`
- Instala `pm2` globalmente
- Configura `pm2` para iniciar la app en background
- Agrega startup automático con `pm2 startup`

### 🌐 `nginx`
- Copia y habilita configuración desde `nginx.config.j2`
- Redirige tráfico HTTP al backend RedwoodJS
- Reinicia servicio NGINX

### 🗄️ `postgresql`
- Verifica acceso a una base de datos ya existente
- NO crea usuarios ni esquemas nuevos
- Usa credenciales desde `vars.yml`

### 🧩 `app`
- Clona el repositorio de la app
- Instala dependencias con `yarn install`
- Compila con `yarn build`
- Configura `.env` desde plantilla
- Ejecuta la app con PM2

---

## 🔁 Flujo de Ejecución

1. El operador configura los **hosts** en `inventory.ini`
2. Define variables en `vars.yml` (como dominio, credenciales, puertos)
3. Ejecuta el comando:

```bash
ansible-playbook -i inventory.ini site.yml
```

4. Ansible ejecuta los roles en orden para cada host destino
5. Resultado: la aplicación RedwoodJS queda desplegada y corriendo

---

## 🧠 Ventajas de esta Automatización

- 🚀 **Despliegue rápido y repetible**
- 🔒 **Menos errores humanos**
- 🛠️ **Fácil adaptación a staging o producción**
- 📜 **Documentación viva del entorno**
- 🔁 **Idempotencia**: puedes ejecutar múltiples veces sin efectos colaterales

---

## 📌 Recomendaciones

- Usar claves SSH con `ansible_user` definido en `inventory.ini`
- Mantener `vars.yml` fuera del repositorio para evitar exponer secretos
- Usar tags de Ansible si se desea ejecutar roles individuales

---

## ✅ Estado Final Esperado

- App accesible desde el dominio configurado
- Proceso gestionado por PM2
- Reverse proxy asegurado por NGINX

---


\
![image](https://github.com/user-attachments/assets/256730f4-bf0a-4fb2-86ff-9a2746232116)

