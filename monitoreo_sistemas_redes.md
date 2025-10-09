# 🖥️ Monitoreo de Sistemas y Redes - Guía Completa

## 📊 1. Análisis de Herramientas de Monitoreo del Sistema

### **htop - Monitor de Procesos Interactivo**

**Significado de la información en htop:**

| Componente | Descripción |
|-------------|-------------|
| **Barra de CPU** | Muestra el uso de cada núcleo del procesador en tiempo real |
| **Memoria (RAM)** | Uso actual de memoria física disponible y utilizada |
| **Swap** | Espacio de intercambio utilizado cuando la RAM se llena |
| **Load Average** | Promedio de carga del sistema (1, 5, 15 minutos) |
| **Tasks** | Número total de procesos (running, sleeping, zombie) |
| **Uptime** | Tiempo que el sistema ha estado funcionando sin reiniciar |
| **Lista de Procesos** | PID, usuario, prioridad, %CPU, %MEM, comando |

---

### **Complemento con otras herramientas**

| Herramienta | Función Principal | Complemento con htop |
|--------------|------------------|----------------------|
| **glances** | Monitor integral del sistema | Proporciona métricas adicionales de red, discos, temperaturas y más detalle en recursos |
| **ifconfig** | Configuración de interfaces de red | Muestra estado de red que htop no incluye (IPs, tráfico, interfaces) |
| **nmap** | Escáner de seguridad de red | Detecta puertos abiertos y servicios ejecutándose en el sistema |
| **lynis** | Auditoría de seguridad | Identifica vulnerabilidades en la configuración del sistema que afectan seguridad |

---

## 🌐 2. Protocolos de Red IPv4 e IPv6

### **IPv4 (Internet Protocol version 4)**

**Características principales:**

- Direcciones de 32 bits (ejemplo: `192.168.1.1`)
- 4.3 mil millones de direcciones posibles
- Notación decimal separada por puntos
- Limitación principal: agotamiento de direcciones disponibles
- Subredes: uso de máscaras de red para segmentación

---

### **IPv6 (Internet Protocol version 6)**

**Características principales:**

- Direcciones de 128 bits (ejemplo: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`)
- 3.4×10³⁸ direcciones posibles (prácticamente ilimitadas)
- Notación hexadecimal separada por dos puntos
- Ventajas: mayor seguridad nativa (IPsec), autoconfiguración, mejor eficiencia en routing

---

### **Comandos en Ubuntu para explorar direcciones**

#### 🔹 Comandos para IPv4

```bash
# Mostrar todas las interfaces y direcciones IPv4
ip addr show
ip -4 addr show

# Formato clásico (puede requerir instalación)
ifconfig

# Solo las direcciones IP asignadas
hostname -I

# Información detallada de routing
ip route show
```

#### 🔹 Comandos para IPv6

```bash
# Mostrar direcciones IPv6
ip -6 addr show

# Formato clásico con filtro IPv6
ifconfig | grep inet6

# Probar conectividad IPv6
ping6 [dirección-ipv6]

# Tabla de rutas IPv6
ip -6 route show
```

#### 🔹 Comandos para ambos protocolos

```bash
# Mostrar todas las direcciones (IPv4 e IPv6)
ip a
ip addr

# Ver conexiones de red activas
ss -tuln
netstat -tuln

# Información de interfaz específica
ip addr show [interfaz]
```

---

## 🐧 3. Instalación y Proceso en Arch Linux

### **Proceso de instalación paso a paso**

#### **Paso 1: Actualizar el sistema**

```bash
# Sincronizar repositorios y actualizar todos los paquetes
sudo pacman -Syu
```

#### **Paso 2: Instalar las herramientas individualmente**

```bash
# Instalar htop - monitor de procesos
sudo pacman -S htop

# Instalar glances - monitor integral del sistema
sudo pacman -S glances

# Instalar net-tools (para ifconfig)
sudo pacman -S net-tools

# Instalar nmap - escáner de red
sudo pacman -S nmap

# Instalar lynis - auditor de seguridad
sudo pacman -S lynis
```

#### **Paso 3: Verificar las instalaciones**

```bash
# Verificar que todos los comandos están disponibles
which htop glances ifconfig nmap lynis

# Verificar versiones instaladas
htop --version
glances --version
nmap --version
lynis --version
```

---

### **Explicación detallada del proceso**

#### **Actualización del sistema (`pacman -Syu`)**
- Sincroniza los repositorios con los servidores oficiales de Arch Linux
- Actualiza todos los paquetes instalados a sus últimas versiones
- Garantiza compatibilidad entre paquetes y evita conflictos de dependencias

#### **Instalación individual de paquetes**
- Cada comando `pacman -S [paquete]` descarga e instala desde los repositorios oficiales
- Resolución automática de dependencias
- Los binarios se instalan en `/usr/bin/`
- Los archivos de configuración se ubican en `/etc/` según la herramienta

---

### **Configuración adicional recomendada**

```bash
# Verificar permisos de ejecución (generalmente no es necesario)
sudo chmod +x /usr/bin/lynis

# Probar funcionamiento básico de cada herramienta
htop
glances --version
ifconfig -a
nmap localhost
sudo lynis audit system --quick
```

---

### **Uso básico de cada herramienta instalada**

#### **htop**
```bash
# Ejecutar htop
htop
```

**Atajos útiles en htop:**
- F1 - Ayuda
- F2 - Configuración
- F3 - Buscar proceso
- F9 - Terminar proceso
- F10 - Salir

---

#### **glances**
```bash
# Ejecutar glances
glances

# Modo web (accesible desde navegador)
glances -w
```

---

#### **ifconfig**
```bash
# Ver todas las interfaces
ifconfig -a

# Ver interfaz específica
ifconfig eth0
```

---

#### **nmap**
```bash
# Escanear puertos locales
nmap localhost

# Escanear red local
nmap 192.168.1.0/24
```

---

#### **lynis**
```bash
# Auditoría completa del sistema
sudo lynis audit system

# Auditoría rápida
sudo lynis audit system --quick
```

---

## 📋 Notas Importantes

- **Arch Linux vs Ubuntu:** Arch utiliza `pacman`, mientras Ubuntu usa `apt`.
- **Nombres de paquetes:** Pueden variar ligeramente entre distribuciones.
- **Permisos:** Algunas herramientas como `lynis` y `nmap` requieren permisos de superusuario.
- **Actualizaciones:** Mantén las herramientas actualizadas para máxima seguridad y funcionalidad.

---

## 🔗 Recursos Adicionales

- [📘 Documentación oficial de htop](https://htop.dev/)
- [📗 Manual de glances](https://nicolargo.github.io/glances/)
- [📙 Guía de nmap](https://nmap.org/book/)
- [📕 Documentación de lynis](https://cisofy.com/lynis/)
