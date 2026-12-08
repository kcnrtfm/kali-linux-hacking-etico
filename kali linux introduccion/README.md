# Introducción a Kali Linux

Stream completo en https://www.youtube.com/watch?v=9K3GJNeTA00

## ¿Qué es Kali Linux?

Kali Linux es una distribución GNU/Linux basada en Debian, desarrollada y mantenida por OffSec, orientada a la seguridad informática.

Su principal característica es la integración de herramientas especializadas para realizar auditorías de seguridad, pruebas de penetración, análisis de vulnerabilidades e investigaciones forenses.

## ¿Para qué se utiliza?

- Auditorías de seguridad informática.
- Pruebas de penetración (pentesting).
- Análisis de vulnerabilidades.
- Seguridad de redes cableadas e inalámbricas.
- Análisis forense digital.
- Ingeniería inversa.
- Recolección de información (OSINT).
- Investigación y experimentación en ciberseguridad.
- Monitorización y detección de amenazas.

Kali Linux no es un sistema operativo que por sí mismo permita vulnerar otros sistemas, sino una plataforma que reúne herramientas, librerías y configuraciones destinadas al estudio y la evaluación de la seguridad informática.

## Versiones, variantes y formas de instalación de Kali Linux

Kali Linux se distribuye de distintas maneras según el tipo de actualización, el objetivo de uso y la plataforma donde se ejecutará.

### Versionado

#### Kali Rolling

Kali utiliza un modelo **Rolling Release**. El sistema se mantiene en actualización continua mediante sus repositorios, sin necesidad de reinstalar una nueva versión para acceder a las últimas actualizaciones.

La rama `kali-rolling` se construye a partir de **Debian Testing**, combinada con los paquetes propios de Kali. Antes de llegar a esta rama, los paquetes se verifican para asegurar que sean instalables, aunque no se realizan pruebas funcionales.

#### Point Releases

Cada trimestre se publican imágenes oficiales numeradas de Kali Linux (por ejemplo, 2026.3).

Estas versiones funcionan como fotografías del estado de Kali Rolling en un momento determinado. Son imágenes probadas antes de su publicación y se anuncian en el blog oficial.

https://www.kali.org/releases/

#### Weekly Builds

También existen imágenes generadas semanalmente a partir del estado más reciente de Kali Rolling. A diferencia de las point releases, no son imágenes probadas.

https://cdimage.kali.org/kali-weekly/

#### ¿Cuál elegir?

La recomendación oficial para la mayoría de los usuarios es utilizar la última point release. Las weekly builds convienen solo cuando se necesita una corrección puntual que todavía no está incluida en la última point release.

#### Ramas (branches)

Una vez instalado, el sistema se actualiza desde una rama de repositorios. Las ramas principales son:

| Rama                 | Uso                                                          |
| -------------------- | ------------------------------------------------------------ |
| `kali-rolling`       | Rama por defecto, la que debería usar la mayoría. Se actualiza continuamente. |
| `kali-last-snapshot` | Se congela en cada point release y solo cambia con la siguiente. Es la opción más estable. |

Se usa una u otra, no las dos a la vez.

Existen además ramas parciales que se agregan *junto a* `kali-rolling` y no están pensadas para el usuario común:

- `kali-experimental`: paquetes en desarrollo.
- `kali-bleeding-edge`: paquetes actualizados automáticamente desde los repositorios de origen. Puede ser muy inestable.

La rama `kali-dev` es de desarrollo y no debe usarse en equipos de usuario, ya que se rompe con frecuencia.

https://www.kali.org/docs/general-use/kali-branches/

### Variantes

#### Kali Linux

Es la distribución principal, orientada a auditoría de sistemas, análisis de vulnerabilidades, pruebas de penetración, análisis forense, ingeniería inversa y otras tareas relacionadas con seguridad informática.

https://www.kali.org/get-kali/

#### Kali Purple

Kali Purple incorpora herramientas y configuraciones orientadas principalmente a seguridad defensiva, Blue Team, detección, monitoreo y respuesta ante incidentes.

Se distribuye como imagen de instalación propia, tanto en point release como en weekly build.

https://gitlab.com/kalilinux/kali-purple/documentation/-/wikis/home

#### Kali NetHunter

Kali NetHunter es una plataforma de pruebas de penetración para dispositivos Android basada en Kali Linux. Existen tres ediciones, según el nivel de acceso al dispositivo:

| Edición            | Requisitos                                       | Qué agrega                                                   |
| ------------------ | ------------------------------------------------ | ------------------------------------------------------------ |
| NetHunter Rootless | Sin root, dispositivo sin modificar              | Núcleo de NetHunter: contenedor de Kali, tienda de aplicaciones y KeX (escritorio de Kali) |
| NetHunter Lite     | Con root, sin kernel personalizado               | Aplicación NetHunter y Metasploit con base de datos          |
| NetHunter          | Con root y kernel específico para el dispositivo | Inyección Wi-Fi, ataques HID, Bluetooth Arsenal, CARsenal, EvilTwin |

Solo la edición completa está limitada a dispositivos soportados. Rootless y Lite pueden instalarse en casi cualquier Android.

https://www.kali.org/docs/nethunter/

#### Kali NetHunter Pro

Kali NetHunter Pro es la compilación oficial de Kali Linux para dispositivos móviles que no utilizan Android, como el Pine64 PinePhone y PinePhone Pro.

https://www.kali.org/docs/nethunter-pro/

### Formas de instalación y ejecución

#### Comparación general

| Plataforma              | Ventajas                                                     | Limitaciones                                                 |
| ----------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Instalación (Installer) | Acceso directo al hardware, kernel de Kali, sin sobrecarga   | Requiere instalar sobre disco                                |
| Máquina virtual         | Snapshots, entorno aislado, no modifica el sistema anfitrión | Acceso limitado al hardware, mayores requisitos              |
| Live                    | No modifica el sistema anfitrión, acceso directo al hardware | Menor rendimiento con mucho uso de disco                     |
| ARM                     | Funciona en equipos baratos y de bajo consumo                | Algunos paquetes no están disponibles para la arquitectura   |
| Cloud                   | Despliegue rápido, recursos del proveedor                    | Puede resultar costoso                                       |
| Contenedores            | Muy poca sobrecarga                                          | Solo espacio de usuario, sin kernel de Kali ni acceso al hardware |
| WSL                     | Integración con Windows                                      | Solo espacio de usuario, sin kernel de Kali ni acceso al hardware |

#### Installer

**Es la imagen recomendada para instalar Kali Linux.** Si hay dudas, es la que conviene elegir.

Contiene una copia local de los metapaquetes de herramientas (`top10`, `default` y `large`), por lo que permite una instalación completa sin conexión a Internet.

Durante la instalación se puede elegir:

- **Entorno de escritorio**: Xfce es el predeterminado. También se puede no instalar ninguno (modo *headless*, solo línea de comandos).
- **Metapaquetes**: por defecto se instalan `kali-linux-top10` y `kali-linux-default`.

La recomendación oficial es dejar las opciones por defecto y agregar paquetes después, según se necesiten.

Durante la instalación se crea una cuenta de usuario estándar: desde la versión 2020.1, Kali no utiliza el usuario root por defecto.

Esta imagen **no** sirve para ejecutar Kali en modo Live.

#### NetInstaller

Imagen mínima que no incluye los paquetes: los descarga desde los repositorios durante la instalación. Requiere conexión a Internet y la instalación es más lenta.

Conviene cuando se quieren los paquetes más recientes en cada instalación o cuando la imagen Installer es demasiado grande para descargar. Tampoco sirve para ejecutar Kali en modo Live.

#### Live

Permite ejecutar Kali sin instalarlo, desde un USB, CD/DVD o por red (PXE).

Desde la imagen Live también se puede instalar Kali, pero solo con la configuración por defecto: no permite elegir entorno de escritorio ni metapaquetes.

Puede utilizarse con persistencia (incluso cifrada) para conservar archivos y configuraciones entre reinicios.

https://www.kali.org/docs/usb/

#### Everything

No es una forma de instalación aparte, sino una versión de las imágenes **Installer** y **Live** que incluye casi todas las herramientas de Kali. Está pensada para entornos sin conexión a Internet.

Ocupa más de 9 GB y solo se descarga por BitTorrent.

#### Arquitecturas

Las imágenes Installer, NetInstaller y Live se publican para x86-64 (64 bits) y ARM64 (por ejemplo, Apple Silicon).

#### Máquinas virtuales prearmadas

Kali ofrece máquinas virtuales ya instaladas y configuradas, listas para importar en:

- VMware
- VirtualBox
- Hyper-V
- QEMU

Se publican tanto en versión point release como weekly.

Credenciales por defecto: usuario `kali`, contraseña `kali`.

También hay boxes para **Vagrant**, una herramienta que crea y configura máquinas virtuales a partir de un archivo de configuración. En este caso las credenciales son `vagrant` / `vagrant`.

Si se prefiere instalar Kali en una VM desde la imagen ISO, la documentación oficial incluye guías para VMware, VirtualBox, Hyper-V, QEMU/libvirt, Parallels, Proxmox y UTM, además de la instalación de las herramientas de integración de cada plataforma (VMware Tools, VirtualBox Guest Additions, etc.).

https://www.kali.org/get-kali/#kali-virtual-machines

https://www.kali.org/docs/virtualization/

#### ARM

Existen imágenes específicas para sistemas basados en ARM de 32 bits (armhf) y ARM64, entre ellos Raspberry Pi, Pinebook y Gateworks Newport.

Credenciales por defecto: `kali` / `kali`.

https://www.kali.org/docs/arm/

#### Cloud

Kali puede desplegarse en proveedores cloud como Amazon AWS, Microsoft Azure, Linode y DigitalOcean. También hay imágenes cloud genéricas para x64 y ARM64, que pueden usarse en cualquier entorno virtualizado.

En Amazon EC2, el usuario es `kali` y el acceso se hace con clave SSH.

https://www.kali.org/get-kali/#kali-cloud

#### Contenedores

También existen imágenes de Kali para ejecutarse en contenedores con Docker, Podman y LXC/LXD. Dan acceso a las herramientas de Kali sin la sobrecarga de una máquina virtual, pero sin acceso directo al hardware.

https://www.kali.org/docs/containers/

#### WSL

Kali Linux puede ejecutarse mediante Windows Subsystem for Linux. Se instala desde Microsoft Store y puede usarse con Win-KeX para tener escritorio gráfico.

https://www.kali.org/docs/wsl/

### Verificar la descarga

Junto a cada imagen se publican los archivos `SHA256SUMS` y `SHA256SUMS.gpg`. Antes de usar la imagen conviene comprobar que la lista de sumas está firmada por Kali y que la suma de la imagen coincide:

```bash
# Importar la clave oficial de Kali
wget -q -O - https://archive.kali.org/archive-key.asc | gpg --import

# Descargar las sumas y su firma, y verificar la firma
wget -q https://cdimage.kali.org/current/SHA256SUMS{.gpg,}
gpg --verify SHA256SUMS.gpg SHA256SUMS

# Comparar la suma de la imagen descargada
sha256sum kali-linux-*.iso
```

Si no aparece el mensaje `Good signature`, o la suma no coincide, no se debe usar la imagen.

https://www.kali.org/docs/introduction/download-images-securely/

### Página oficial de descargas

La página oficial concentra las distintas opciones disponibles para descargar y ejecutar Kali Linux:

https://www.kali.org/get-kali/

## Instalación de Kali Linux

En esta sección se instala Kali Linux como único sistema operativo, usando la imagen **Installer** (instalación completa sin conexión). El proceso es el del instalador de Debian, con todo el sistema en una única partición.

La instalación puede hacerse tanto en un equipo físico como en una máquina virtual.

### Requisitos del sistema

Los requisitos dependen de lo que se instale:

| Escenario                                                    | RAM                            | Disco |
| ------------------------------------------------------------ | ------------------------------ | ----- |
| Mínimo: servidor SSH sin escritorio                          | 128 MB (se recomiendan 512 MB) | 2 GB  |
| Instalación por defecto: escritorio Xfce + `kali-linux-default` | Al menos 2 GB                  | 20 GB |

Algunas herramientas exigen bastante más. Por ejemplo, para Burp Suite su fabricante recomienda al menos 8 GB de RAM.

Kali se instala en equipos amd64 (64 bits), tanto con UEFI como con BIOS.

### Antes de empezar

1. Descargar la imagen **Installer** y verificarla.
2. Grabarla en un USB o DVD.
3. Hacer una copia de seguridad: **la instalación borra todo el contenido del disco**.
4. Configurar el equipo para que arranque desde el USB o DVD (en BIOS/UEFI).
5. **Desactivar Secure Boot** en UEFI. El kernel de Kali no está firmado, por lo que Secure Boot no lo reconoce.

### Recorrido de la instalación

#### 1. Menú de arranque

Al arrancar desde el medio de instalación aparece el menú de Kali. Hay dos opciones de instalación:

- **Graphical install**: instalador gráfico, el que se usa en esta guía.
- **Install**: el mismo instalador, en modo texto.

Si se arranca desde una imagen Live, aparece además la opción **Live**, que es la predeterminada.

#### 2. Idioma, ubicación y teclado

- **Idioma**: se usa durante la instalación y en el sistema instalado.
- **Ubicación geográfica**.
- **Distribución del teclado**.

#### 3. Red

El instalador detecta las interfaces de red y busca un servidor DHCP.

- Si no hay DHCP, permite configurar la red a mano o saltear este paso.
- Si hay varias interfaces, pregunta cuál usar.
- Si la interfaz es inalámbrica, pide los datos de la red Wi-Fi.
- Si no reconoce la placa de red, pide los controladores.

Como la imagen Installer incluye los paquetes, la instalación puede completarse sin conexión.

Después se configuran:

- **Nombre del equipo** (*hostname*), por ejemplo `kali`.
- **Nombre de dominio** (opcional).

#### 4. Usuario

Se crea la cuenta de usuario del sistema: nombre completo, nombre de usuario y contraseña.

Desde la versión 2020.1, Kali no usa la cuenta root por defecto: se trabaja con este usuario estándar y `sudo`.

#### 5. Reloj

Se elige la zona horaria.

#### 6. Particionado

El instalador analiza los discos y ofrece varios métodos. Con un disco vacío aparecen cuatro:

| Opción                                                | Uso                                                          |
| ----------------------------------------------------- | ------------------------------------------------------------ |
| **Guided - use entire disk**                          | Usa todo el disco para Kali. Es la que se usa en esta guía.  |
| **Guided - use entire disk and set up LVM**           | Todo el disco, con LVM.                                      |
| **Guided - use entire disk and set up encrypted LVM** | Todo el disco, cifrado. Pide una contraseña en cada arranque. |
| **Manual**                                            | Particionado a medida, para usuarios con experiencia.        |

Si el disco ya tiene datos, aparece una opción más, **Guided - use the largest continuous free space**, que no toca lo existente y sirve para instalar Kali junto a otro sistema (*dual boot*).

Pasos para la instalación en una única partición:

1. Elegir **Guided - use entire disk**.
2. Seleccionar el disco.
3. Elegir **All files in one partition**. Es la opción por defecto, y la documentación oficial la recomienda en caso de duda. La alternativa es separar en particiones propias algunos directorios principales.
4. Revisar el resumen y confirmar. **A partir de acá los cambios en el disco son irreversibles.**

Si se eligió la opción cifrada, el instalador primero borra el disco de forma segura (puede tardar horas; se puede saltear) y luego pide la contraseña de cifrado.

#### 7. Proxy

El instalador pregunta si hace falta un proxy para acceder a los repositorios. Si no se usa proxy, se deja vacío. Si no hay red configurada, se continúa cuando lo pida.

#### 8. Selección de programas

En esta pantalla se elige qué instalar sobre el sistema base. Las opciones por defecto instalan un Kali estándar, y la recomendación oficial es dejarlas como están y agregar paquetes después de la instalación.

La pantalla tiene dos grupos.

**Desktop environment (entorno de escritorio)**

- **Xfce**: el entorno por defecto de Kali (marcado).
- **GNOME**
- **KDE Plasma**

Si no se marca ninguno, Kali queda sin interfaz gráfica (*headless*), solo con línea de comandos. Consume menos recursos y es habitual en servidores, dispositivos ARM y cloud. Se pueden instalar varios escritorios a la vez, aunque no se recomienda; también se puede cambiar de escritorio más adelante.

**Collection of tools (colección de herramientas)**

- **top10**: las 10 herramientas más populares (marcado).
- **default**: las herramientas recomendadas, las mismas que trae la imagen Live (marcado).

Las líneas **Desktop environment** y **Collection of tools** son solo títulos de grupo: como indica el propio instalador, marcarlas o desmarcarlas no tiene efecto. Lo que cuenta son las opciones que están debajo.

Cada opción corresponde a un **metapaquete**: un paquete que no contiene programas propios, sino una lista de otros paquetes a instalar. Por ejemplo, **default** instala el metapaquete `kali-linux-default`.

Tamaño aproximado de la instalación según la selección (datos oficiales medidos con Kali 2024.1):

| Herramientas                          | Xfce   | GNOME  | KDE    | Sin escritorio |
| ------------------------------------- | ------ | ------ | ------ | -------------- |
| Solo sistema base (`kali-linux-core`) | 3,7 GB | 4,1 GB | 5,2 GB | 1,5 GB         |
| top10                                 | 6,7 GB | 7,0 GB | 8,2 GB | 5,0 GB         |
| default                               | 13 GB  | 13 GB  | 15 GB  | 13 GB          |
| large                                 | 20 GB  | 20 GB  | 21 GB  | 19 GB          |
| everything                            | 34 GB  | 35 GB  | 36 GB  | 34 GB          |

Como referencia general, la documentación oficial indica que un disco de unos 60 GB alcanza para cualquier combinación.

Después de la instalación se pueden agregar más metapaquetes con `apt`, por ejemplo:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y kali-linux-large
```

| Metapaquete             | Contenido                                                    |
| ----------------------- | ------------------------------------------------------------ |
| `kali-linux-large`      | El conjunto de herramientas que Kali usaba antes por defecto |
| `kali-linux-everything` | Todos los metapaquetes y herramientas                        |
| `kali-tools-*`          | Herramientas por categoría (web, wireless, forensics, passwords, etc.) |

También puede hacerse desde la herramienta gráfica `kali-tweaks`, en la pestaña *Metapackages*.

https://www.kali.org/docs/general-use/metapackages/

#### 9. Cargador de arranque (GRUB)

1. Confirmar la instalación del cargador de arranque GRUB.
2. Elegir el disco donde instalarlo. **El instalador no selecciona ninguno por defecto**: hay que marcarlo.

#### 10. Reinicio

Al terminar, se retira el medio de instalación y se pulsa **Continuar** para reiniciar en el Kali instalado.

### Referencias

- Guía oficial de instalación: https://www.kali.org/docs/installation/hard-disk-install/
- Tamaños de instalación: https://www.kali.org/docs/installation/installation-sizes/
- Metapaquetes: https://www.kali.org/docs/general-use/metapackages/

# Herramientas de Kali Linux

Después de instalar Kali, la colección **top10** (`kali-tools-top10`) agrupa las 10 herramientas más importantes de la distribución:

> aircrack-ng, burpsuite, hydra, john, metasploit-framework, netexec, nmap, responder, sqlmap, wireshark

De esa lista, este recorrido pasa por cuatro para empezar — Nmap, Wireshark, Burp Suite y Metasploit — y agrega después John the Ripper y Aircrack-ng si queda tiempo.

Cada herramienta abajo tiene: qué es, un ejemplo de uso tomado de su página oficial en kali.org/tools, y en qué contexto conviene probarla por primera vez.

## Nmap

Nmap (*Network Mapper*) es una herramienta de código abierto utilizada para exploración de redes y auditoría de seguridad. Permite identificar equipos activos, puertos disponibles, servicios expuestos y, en determinados casos, obtener información sobre el sistema operativo o los mecanismos de filtrado presentes en un equipo.

Documentación oficial:

https://nmap.org/book/man.html

Documentación de Nmap en Kali Linux:

https://www.kali.org/tools/nmap/

### Sintaxis básica

La estructura general de un comando Nmap es:

```
nmap [opciones] objetivo
```

El objetivo puede ser una dirección IP, un nombre de host o una red completa.

```
nmap 192.168.1.10
```

Sin opciones adicionales, Nmap realiza el descubrimiento del host y analiza los puertos TCP más habituales.

### Escaneo básico

```
nmap 192.168.1.10
```

Una salida típica presenta información similar a la siguiente:

```
PORT     STATE  SERVICE
22/tcp   open   ssh
80/tcp   open   http
443/tcp  closed https
```

La salida presenta tres datos principales:

- **PORT** indica el puerto y el protocolo.
- **STATE** indica el estado detectado.
- **SERVICE** indica el servicio asociado habitualmente con ese puerto.

### Estados de los puertos

Nmap clasifica los puertos según el resultado obtenido durante el escaneo.

**open**

Existe una aplicación aceptando conexiones en ese puerto.

```
22/tcp open ssh
```

**closed**

El equipo responde, pero no existe una aplicación escuchando en ese puerto.

```
443/tcp closed https
```

**filtered**

Nmap no puede determinar si el puerto está abierto o cerrado debido a algún mecanismo de filtrado, como un firewall.

```
80/tcp filtered http
```

Un puerto `filtered` no implica necesariamente que el puerto esté cerrado.

### Escaneo de puertos específicos

La opción `-p` define los puertos que serán analizados.

Un puerto individual:

```
nmap -p 22 192.168.1.10
```

Varios puertos:

```
nmap -p 22,80,443 192.168.1.10
```

Un rango de puertos:

```
nmap -p 1-1024 192.168.1.10
```

Todos los puertos TCP:

```
nmap -p- 192.168.1.10
```

### Identificación de servicios

La presencia de un puerto abierto no determina por sí sola qué aplicación se encuentra ejecutándose.

La opción `-sV` realiza detección de servicios y versiones:

```
nmap -sV 192.168.1.10
```

Ejemplo:

```
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.2p1
80/tcp open  http    Apache httpd 2.4.62
```

En este caso, además de los puertos abiertos, se obtiene información sobre el software que responde en cada uno de ellos.

### Descubrimiento de equipos

La opción `-sn` realiza descubrimiento de hosts sin efectuar un escaneo de puertos.

```
nmap -sn 192.168.1.0/24
```

Una salida posible es:

```
Nmap scan report for 192.168.1.1
Host is up.

Nmap scan report for 192.168.1.10
Host is up.

Nmap scan report for 192.168.1.25
Host is up.
```

Este tipo de escaneo permite identificar los equipos activos dentro de un segmento de red.

### Escaneo de una red

También puede definirse una red completa como objetivo:

```
nmap 192.168.1.0/24
```

Nmap intenta descubrir los hosts activos y posteriormente analiza sus puertos.

### Detección del sistema operativo

La opción `-O` intenta identificar el sistema operativo remoto mediante características de su implementación TCP/IP.

```
sudo nmap -O 192.168.1.10
```

El resultado puede incluir información aproximada sobre el sistema operativo o el tipo de dispositivo.

La detección se basa en las respuestas generadas por el equipo remoto y no siempre produce una identificación exacta.

### Escaneo avanzado

La opción `-A` habilita varias funciones de reconocimiento simultáneamente, incluyendo detección del sistema operativo, detección de versiones, ejecución de scripts y traceroute.

```
sudo nmap -A 192.168.1.10
```

Este tipo de escaneo reúne en una misma ejecución diferentes mecanismos de reconocimiento.

### Secuencia básica de reconocimiento

Una secuencia inicial de trabajo puede comenzar con el descubrimiento de equipos:

```
nmap -sn 192.168.1.0/24
```

Luego se realiza el análisis de un host determinado:

```
nmap 192.168.1.10
```

La identificación de servicios se amplía mediante:

```
nmap -sV 192.168.1.10
```

Finalmente, la detección del sistema operativo agrega otra capa de información:

```
sudo nmap -O 192.168.1.10
```

La progresión del reconocimiento puede representarse de la siguiente manera:

```
red
 └── hosts
      └── puertos
           └── servicios
                └── versiones
```

Nmap permite avanzar desde una visión general de la red hacia un análisis progresivamente más detallado de cada sistema detectado.y pro que no l ohaces

## Wireshark

Wireshark es una herramienta de captura y análisis de tráfico de red. Permite observar los paquetes que atraviesan una interfaz y examinar su contenido, protocolo, origen y destino.

Documentación oficial:

https://www.wireshark.org/docs/

Documentación en Kali Linux:

https://www.kali.org/tools/wireshark/

### Objetivo de la práctica

La práctica consiste en capturar tráfico generado por un `ping` y utilizarlo para recorrer las funciones básicas de Wireshark.

### Selección de la interfaz

Al iniciar Wireshark se muestran las interfaces disponibles.

Por ejemplo:

```
eth0
wlan0
lo
```

Se selecciona la interfaz que esté utilizando la conexión de red y se inicia la captura.

### Generación de tráfico

Desde otra terminal se ejecuta:

```
ping 8.8.8.8
```

El comando genera tráfico ICMP de forma continua.

### Identificación de paquetes

Mientras la captura está activa comienzan a aparecer diferentes paquetes.

Para aislar únicamente el tráfico generado por `ping` se utiliza el filtro:

```
icmp
```

La captura mostrará paquetes similares a:

```
Echo (ping) request
Echo (ping) reply
```

Cada solicitud enviada genera una respuesta asociada.

### Inspección de un paquete

Al seleccionar un paquete pueden observarse diferentes niveles de información:

```
Frame
Ethernet II
Internet Protocol Version 4
Internet Control Message Protocol
```

Cada sección puede desplegarse para examinar sus campos.

En la sección IP pueden observarse, entre otros datos:

```
Source Address
Destination Address
TTL
```

En la sección ICMP aparecen campos como:

```
Type
Code
Identifier
Sequence Number
```

### Relación entre solicitud y respuesta

Una secuencia típica es:

```
192.168.1.20 → 8.8.8.8    Echo request
8.8.8.8 → 192.168.1.20    Echo reply
```

Wireshark permite observar que el tráfico no aparece como una operación abstracta, sino como paquetes individuales enviados entre dos direcciones IP.

### Filtrado por dirección

También puede mostrarse únicamente el tráfico relacionado con una dirección determinada:

```
ip.addr == 8.8.8.8
```

O combinar ambos criterios:

```
icmp && ip.addr == 8.8.8.8
```

### Finalizar y guardar la captura

Una vez observados los paquetes se detiene la captura.

Wireshark permite guardar el resultado en archivos como:

```
.pcap
.pcapng
```

La captura puede abrirse posteriormente para continuar el análisis sin necesidad de volver a generar el tráfico.

### Secuencia de trabajo

```
seleccionar interfaz
        ↓
iniciar captura
        ↓
generar tráfico con ping
        ↓
filtrar por icmp
        ↓
seleccionar un paquete
        ↓
examinar sus campos
        ↓
guardar la captura
```

Este ejemplo permite recorrer las funciones básicas de Wireshark utilizando un tipo de tráfico sencillo y fácil de reconocer.

### Burp Suite

**Qué es:** una plataforma para pruebas de seguridad en aplicaciones web. Combina herramientas para mapear la superficie de ataque de un sitio, interceptar y modificar el tráfico entre el navegador y el servidor, y buscar vulnerabilidades.

La versión incluida en Kali (`burpsuite`) es la Community Edition: gratuita, sin el escáner automático completo de la edición paga (Professional).

**Para empezar:** se abre con el comando `burpsuite`. El uso típico es configurar el navegador para pasar por el proxy de Burp (por defecto, `127.0.0.1:8080`) y así ver e interceptar las peticiones HTTP que hace el navegador contra una aplicación web de prueba.

### Metasploit Framework

**Qué es:** una plataforma de código abierto para investigación de vulnerabilidades, desarrollo de exploits y creación de herramientas de seguridad a medida. Es el framework de explotación más usado en pentesting.

**Para empezar:** se inicia la consola con:

```bash
msfconsole
```

Desde ahí se buscan módulos (`search`), se selecciona uno (`use`), se configuran sus opciones (`options`, `set`) y se ejecuta (`run` o `exploit`). La documentación oficial recomienda el curso gratuito **Metasploit Unleashed**, de OffSec, para aprender desde cero.

**Importante:** Metasploit se prueba solo contra máquinas de laboratorio propias o entornos armados para practicar (por ejemplo Metasploitable), nunca contra sistemas de terceros.

------

### Si queda tiempo

#### John the Ripper

**Qué es:** una herramienta para encontrar contraseñas débiles, probando hashes de contraseñas contra listas de palabras o por fuerza bruta.

**Ejemplo oficial**, usando una lista de palabras y reglas de mutación contra un archivo de hashes:

```bash
john --wordlist=/usr/share/john/password.lst --rules unshadowed.txt
```

**Para empezar:** generar un hash de prueba (por ejemplo con `md5sum`) y tratar de recuperarlo con una wordlist chica armada a mano, para entender el flujo antes de usarlo sobre hashes reales de un laboratorio.

#### Aircrack-ng

**Qué es:** no es una sola herramienta sino un conjunto (suite) para auditar redes inalámbricas 802.11, enfocado en recuperar claves WEP y WPA/WPA2. Incluye, entre otros:

- `airmon-ng`: pone la placa Wi-Fi en modo monitor.
- `airodump-ng`: captura tráfico y handshakes de redes cercanas.
- `aireplay-ng`: inyecta paquetes (por ejemplo, para forzar una desautenticación).
- `aircrack-ng`: intenta recuperar la clave a partir de lo capturado.

**Ejemplo oficial**, intentar crackear una clave WPA a partir de un handshake capturado, con una wordlist:

```bash
aircrack-ng -w password.lst wpa.cap
```

**Para empezar:** requiere una placa Wi-Fi que soporte modo monitor e inyección de paquetes, algo que no todos los adaptadores (ni muchas VMs) permiten. Es la herramienta de esta lista con más requisitos de hardware, por eso conviene dejarla para el final.

**Importante:** auditar únicamente tu propia red Wi-Fi. Intervenir una red ajena sin autorización es ilegal.

------

### Fuentes

Las descripciones y ejemplos de comandos de esta sección vienen de la documentación oficial de cada herramienta en kali.org/tools:

- https://www.kali.org/tools/nmap/
- https://www.kali.org/tools/wireshark/
- https://www.kali.org/tools/burpsuite/
- https://www.kali.org/tools/metasploit-framework/
- https://www.kali.org/tools/john/
- https://www.kali.org/tools/aircrack-ng/
- https://www.kali.org/tools/kali-meta/ (lista de `kali-tools-top10`)