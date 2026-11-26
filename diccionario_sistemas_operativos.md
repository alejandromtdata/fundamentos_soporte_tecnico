# Diccionario técnico — Fundamentos de sistemas operativos

## A

### Administrador de dispositivos
Herramienta gráfica de Windows que permite consultar y gestionar los dispositivos de hardware instalados en el equipo, así como comprobar el estado de sus controladores (drivers).

Se utiliza para detectar problemas con dispositivos como tarjetas de red, adaptadores Wi-Fi, tarjetas gráficas, impresoras o dispositivos USB.

**Acceso:** `devmgmt.msc`

### Administrador de tareas
Herramienta de Windows que permite consultar los procesos y aplicaciones en ejecución y comprobar el consumo de recursos del equipo, como CPU, memoria RAM, disco y red.

Es especialmente útil para diagnosticar problemas de rendimiento.

**Acceso:** `Ctrl + Shift + Esc`

---

## C

### CLI (Command Line Interface)
Interfaz de línea de comandos que permite interactuar con un sistema operativo mediante la escritura de comandos de texto, en lugar de utilizar ventanas, iconos y menús.

En Windows se puede trabajar mediante intérpretes como CMD o PowerShell.

### CMD (Command Prompt)
Intérprete de comandos tradicional de Windows. Permite ejecutar instrucciones de texto para consultar información y realizar determinadas tareas de administración y diagnóstico.

Algunos comandos habituales son:
- `ipconfig`: consulta la configuración IP.
- `ping`: comprueba la conectividad con otro dispositivo.
- `hostname`: muestra el nombre del equipo.
- `whoami`: muestra el usuario actual.
- `systeminfo`: muestra información del sistema.
- `tasklist`: muestra los procesos en ejecución.

### CPU (Central Processing Unit)
Unidad Central de Procesamiento, conocida como procesador. Es el componente encargado de ejecutar las instrucciones de los programas y realizar operaciones de cálculo y procesamiento.

Cuando el uso de CPU es elevado, puede indicar que uno o varios procesos están consumiendo gran parte de la capacidad de procesamiento disponible.

---

## D

### Driver (controlador)
Software que permite al sistema operativo comunicarse correctamente con un dispositivo de hardware.

Por ejemplo, Windows necesita un controlador para gestionar una tarjeta gráfica, una impresora o un adaptador Wi-Fi.

### Disco duro (HDD)
Dispositivo de almacenamiento que utiliza componentes mecánicos y platos magnéticos para guardar información de forma persistente.

Es más lento que un SSD, pero suele ofrecer una buena capacidad de almacenamiento a un coste inferior.

---

## E

### exFAT (Extended File Allocation Table)
Sistema de archivos diseñado especialmente para unidades de almacenamiento extraíbles, como pendrives y tarjetas SD.

Es una opción adecuada cuando se necesita compatibilidad de lectura y escritura entre Windows y macOS y se quieren almacenar archivos de más de 4 GB.

### Explorador de archivos
Herramienta gráfica de Windows que permite navegar por las unidades, carpetas y archivos del equipo.

Se utiliza para gestionar documentos, copiar, mover, eliminar y organizar información.

---

## F

### FAT32 (File Allocation Table 32)
Sistema de archivos compatible con numerosos dispositivos y sistemas operativos.

Una de sus principales limitaciones es que no permite almacenar archivos individuales de 4 GiB o más (aproximadamente 4 GB).

### Formatear
Proceso mediante el cual se prepara una unidad o partición para utilizar un determinado sistema de archivos.

**Importante:** formatear una unidad puede eliminar los datos que contiene. Antes de realizar esta operación hay que comprobar la unidad seleccionada y disponer de una copia de seguridad cuando corresponda.

---

## G

### GUI (Graphical User Interface)
Interfaz gráfica de usuario. Permite interactuar con el sistema operativo mediante elementos visuales como ventanas, iconos, botones, menús y punteros.

Windows utiliza principalmente una interfaz gráfica para facilitar el trabajo del usuario.

---

## H

### HDD (Hard Disk Drive)
Unidad de disco duro mecánica que utiliza platos magnéticos para almacenar datos. Es un tipo de almacenamiento persistente.

---

## M

### Memoria RAM (Random Access Memory)
Memoria principal del equipo utilizada temporalmente por el sistema operativo y las aplicaciones mientras están funcionando.

Es volátil, lo que significa que su contenido se pierde cuando el equipo se apaga.

Una utilización muy elevada de RAM puede provocar lentitud si el sistema necesita recurrir intensivamente a la memoria virtual.

### Memoria virtual
Mecanismo mediante el cual el sistema operativo utiliza parte del almacenamiento como apoyo a la memoria RAM.

En Windows se relaciona con el archivo de paginación `pagefile.sys`. El almacenamiento es considerablemente más lento que la RAM, por lo que utilizar memoria virtual no equivale a disponer de más RAM física.

---

## N

### NTFS (New Technology File System)
Sistema de archivos utilizado habitualmente por Windows en sus unidades internas.

Ofrece funcionalidades como permisos de seguridad, registro de cambios (journaling), compresión y compatibilidad con archivos de gran tamaño.

En macOS, NTFS puede presentar limitaciones de escritura sin software adicional.

---

## P

### Partición
División lógica de un disco físico que permite organizar su capacidad en diferentes espacios independientes.

Por ejemplo, un SSD de 1 TB puede dividirse en dos particiones: una destinada a Windows (C:) y otra para almacenar datos (D:).

### Perfil de usuario
Conjunto de archivos, carpetas y configuraciones personales que Windows utiliza para cada usuario.

Normalmente se almacena en una carpeta como `C:\Users\NombreUsuario`.

No debe confundirse con la cuenta de usuario: la cuenta permite autenticarse y el perfil contiene el entorno personal asociado.

### Permisos NTFS
Reglas de seguridad que determinan qué acciones puede realizar un usuario o grupo sobre archivos y carpetas almacenados en una unidad NTFS.

Entre los permisos habituales se encuentran lectura, escritura, modificación y control total.

### PowerShell
Entorno de administración y automatización de Windows que permite ejecutar comandos y scripts para consultar y gestionar diferentes elementos del sistema operativo.

A diferencia de CMD, PowerShell trabaja con objetos estructurados, lo que facilita filtrar, ordenar y procesar información.

Comandos habituales:
- `Get-Process`: consulta los procesos.
- `Get-Service`: consulta los servicios.
- `Get-ComputerInfo`: muestra información del equipo.
- `Get-NetIPConfiguration`: consulta la configuración de red.
- `Get-ChildItem`: lista archivos y carpetas.

### Proceso
Instancia de un programa que se encuentra en ejecución en el sistema operativo.

Cada proceso utiliza determinados recursos del equipo, como CPU y memoria RAM. El Administrador de tareas permite consultar y supervisar estos procesos.

### `pagefile.sys`
Archivo de paginación de Windows utilizado como parte del mecanismo de memoria virtual.

Permite al sistema gestionar páginas de memoria cuando la RAM física no es suficiente para mantener toda la información necesaria en ella.

---

## S

### Sistema de archivos
Método que utiliza un sistema operativo para organizar, almacenar y recuperar información en una unidad de almacenamiento.

Algunos ejemplos son NTFS, FAT32 y exFAT.

### Sistema operativo (SO)
Software fundamental que gestiona los recursos de hardware de un equipo y proporciona los servicios necesarios para ejecutar aplicaciones y permitir la interacción con el usuario.

Algunos ejemplos son Windows, Linux y macOS.

### SSD (Solid State Drive)
Unidad de almacenamiento que utiliza memoria flash para guardar información, sin componentes mecánicos móviles.

Ofrece velocidades de lectura y escritura superiores a las de un HDD convencional.

### Servicio de Windows
Programa o proceso que funciona en segundo plano para proporcionar una determinada función al sistema operativo o a otras aplicaciones.

Algunos ejemplos son servicios relacionados con la red, actualizaciones o impresión.

Se pueden consultar desde PowerShell mediante `Get-Service` o desde la herramienta gráfica Servicios (`services.msc`).

---

## U

### UAC (User Account Control)
Control de cuentas de usuario de Windows. Es un mecanismo de seguridad que solicita confirmación o credenciales administrativas cuando una operación necesita permisos elevados.

Su objetivo es evitar que cualquier aplicación pueda realizar cambios importantes en el sistema sin autorización.

### Usuario administrador
Cuenta que dispone de privilegios para realizar tareas administrativas en Windows, como instalar determinados programas, modificar configuraciones del sistema o gestionar otros usuarios.

### Usuario estándar
Cuenta con permisos limitados que permite utilizar el equipo y ejecutar aplicaciones, pero no realizar libremente operaciones que requieren privilegios administrativos.

Es una buena práctica utilizar cuentas estándar para el trabajo diario y reservar las cuentas administrativas para las tareas que realmente las necesitan.

---

## W

### Windows Terminal
Aplicación de Windows que permite abrir diferentes intérpretes de comandos, como CMD y PowerShell, dentro de una misma ventana.

No es un intérprete de comandos en sí mismo: es la aplicación que proporciona la interfaz desde la que se ejecutan.

---

## Comandos y herramientas que conviene recordar

| Comando o herramienta | Función |
|---|---|
| `devmgmt.msc` | Administrador de dispositivos |
| `diskmgmt.msc` | Administración de discos |
| `services.msc` | Servicios de Windows |
| `ipconfig` | Consultar configuración IP |
| `ping` | Comprobar conectividad |
| `hostname` | Consultar nombre del equipo |
| `whoami` | Consultar usuario actual |
| `systeminfo` | Consultar información del sistema |
| `tasklist` | Listar procesos en CMD |
| `Get-Process` | Consultar procesos en PowerShell |
| `Get-Service` | Consultar servicios en PowerShell |

