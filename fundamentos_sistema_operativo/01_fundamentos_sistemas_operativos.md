
# 1. Fundamentos de los sistemas operativos

## 1.1. ¿Qué es un sistema operativo?

Un sistema operativo (SO) es el software fundamental de un ordenador. Su función principal es gestionar los recursos físicos del equipo y proporcionar un entorno que permita ejecutar aplicaciones e interactuar con el usuario.

El sistema operativo actúa como intermediario entre tres elementos:

- **Hardware:** componentes físicos del ordenador, como el procesador, la memoria RAM, el disco SSD, la tarjeta gráfica o la tarjeta de red.
- **Sistema operativo:** software encargado de administrar los recursos del equipo y coordinar su funcionamiento.
- **Aplicaciones:** programas que utiliza el usuario para realizar diferentes tareas, como Excel, Google Chrome, Outlook o Teams.

Por ejemplo, cuando un usuario abre Excel y consulta un documento almacenado en el disco, intervienen diferentes elementos del ordenador. El procesador ejecuta las instrucciones de Excel, la memoria RAM almacena temporalmente los datos necesarios y el disco proporciona acceso al documento.

Windows coordina estas operaciones y permite que la aplicación utilice los recursos del equipo sin que el usuario tenga que gestionar directamente el hardware.

Por tanto, el sistema operativo no es simplemente el entorno gráfico que vemos en pantalla. Es el software que permite que todos los componentes del ordenador trabajen de forma coordinada.

## 1.2. Funciones principales de un sistema operativo

Un sistema operativo realiza diferentes funciones para garantizar el funcionamiento del equipo.

### A. Gestión del procesador y los procesos

El sistema operativo administra el uso del procesador (CPU) y organiza la ejecución de los programas.

Cada programa que se está ejecutando necesita recursos de procesamiento. Por ejemplo, si tenemos abiertos Google Chrome, Excel y Outlook, los tres necesitan utilizar la CPU.

Windows distribuye el tiempo de procesamiento entre los diferentes procesos para permitir que varias aplicaciones funcionen simultáneamente.

En soporte técnico, esta función es especialmente importante cuando un ordenador presenta problemas de rendimiento.

El Administrador de tareas permite consultar qué procesos están ejecutándose y cuánto porcentaje de CPU consume cada uno. Si una aplicación está utilizando una cantidad excesiva de procesador, puede ser la causa de que el equipo funcione lentamente.

### B. Gestión de la memoria RAM

El sistema operativo administra la memoria RAM y asigna espacio a los diferentes procesos y aplicaciones que necesitan ejecutarse.

La RAM es una memoria temporal y volátil. Esto significa que almacena información mientras el equipo está encendido, pero su contenido se pierde cuando se apaga.

Por ejemplo, cuando abrimos Excel, parte de la información necesaria para ejecutar el programa se carga en la memoria RAM.

Si tenemos muchas aplicaciones abiertas o disponemos de poca memoria, puede producirse una situación de falta de RAM disponible.

En estos casos, Windows puede recurrir a la memoria virtual, utilizando espacio del almacenamiento para complementar la memoria física.

Aunque esto permite continuar trabajando, el acceso al almacenamiento suele ser considerablemente más lento que el acceso a la RAM, por lo que el rendimiento puede disminuir.

### C. Gestión de archivos y almacenamiento

El sistema operativo permite organizar, almacenar y recuperar información en los dispositivos de almacenamiento.

Entre sus funciones encontramos:

- Crear, copiar, mover y eliminar archivos y carpetas.
- Organizar la información mediante sistemas de archivos.
- Gestionar los permisos de acceso a los datos.
- Administrar unidades y particiones.
- Controlar el espacio disponible en los dispositivos.

En Windows, uno de los sistemas de archivos más utilizados es NTFS (New Technology File System).

NTFS permite gestionar archivos y carpetas, establecer permisos de seguridad y administrar el almacenamiento de forma organizada.

Más adelante estudiaremos su funcionamiento y la administración de discos con mayor profundidad.

### D. Gestión de dispositivos y controladores

El sistema operativo debe comunicarse con los componentes físicos del ordenador y con los dispositivos externos conectados.

Para ello utiliza controladores, también denominados drivers.

Un driver es un software que permite al sistema operativo comunicarse correctamente con un dispositivo de hardware.

Algunos ejemplos son:

- Controlador de la tarjeta gráfica.
- Controlador del adaptador Wi-Fi.
- Controlador de sonido.
- Controlador de una impresora.
- Controlador de determinados dispositivos USB.

Cuando Windows no reconoce un dispositivo, una posible causa es que el controlador no esté instalado, esté desactualizado o presente algún problema.

El Administrador de dispositivos de Windows permite consultar los dispositivos instalados y comprobar si existen problemas con sus controladores.

### E. Gestión de usuarios y seguridad

El sistema operativo permite crear cuentas de usuario y establecer permisos para controlar el acceso al equipo y a sus recursos.

Por ejemplo, en una empresa podemos tener:

- Un usuario estándar que utiliza el ordenador para realizar sus tareas habituales.
- Un usuario administrador que dispone de permisos para instalar aplicaciones y modificar configuraciones del sistema.

Esta separación permite limitar las operaciones que puede realizar cada usuario y reducir los riesgos derivados de un uso inadecuado del equipo.

El principio de mínimo privilegio establece que cada usuario debe disponer únicamente de los permisos necesarios para desarrollar su trabajo.

### F. Interfaz de comunicación con el usuario

El sistema operativo proporciona mecanismos para que el usuario pueda interactuar con el ordenador.

Existen dos tipos principales de interfaces:

**GUI (Graphical User Interface):**

Es la interfaz gráfica que permite interactuar mediante ventanas, iconos, menús y elementos visuales.

Es la interfaz que utilizamos habitualmente en Windows mediante el escritorio, el menú Inicio y la aplicación Configuración.

**CLI (Command Line Interface):**

Es una interfaz de línea de comandos que permite introducir instrucciones mediante texto.

En Windows encontramos dos herramientas especialmente importantes:

- CMD (Símbolo del sistema).
- PowerShell.

Estas herramientas permiten realizar operaciones y consultar información del sistema mediante comandos.

Son especialmente útiles para los técnicos de soporte porque permiten diagnosticar problemas, consultar configuraciones y ejecutar determinadas tareas de mantenimiento.

## 1.3. Diferencia entre hardware, sistema operativo y aplicaciones

Para realizar un diagnóstico técnico es importante distinguir entre los diferentes niveles que intervienen en el funcionamiento de un ordenador.

**Hardware:**

Son los componentes físicos del equipo, como el procesador, la memoria RAM, el disco SSD, la placa base o la tarjeta de red.

**Sistema operativo:**

Es el software que administra el hardware y proporciona los servicios necesarios para ejecutar las aplicaciones.

**Aplicaciones:**

Son los programas que utiliza el usuario para realizar tareas concretas, como navegar por Internet, consultar el correo electrónico o trabajar con documentos.

Esta separación es fundamental en soporte técnico porque una incidencia puede tener su origen en cualquiera de estos niveles.

Por ejemplo:

- Si el ordenador no enciende, puede existir un problema de alimentación o hardware.
- Si Windows se bloquea durante el arranque, puede existir un problema relacionado con el sistema operativo.
- Si Windows funciona correctamente, pero Excel se cierra inesperadamente, el problema podría estar relacionado con la aplicación.

Un técnico debe identificar el origen probable de la incidencia antes de aplicar una solución.

## 1.4. Aplicación en soporte técnico N1

El conocimiento de las funciones de un sistema operativo permite interpretar mejor los problemas que presentan los usuarios.

Por ejemplo, si un usuario indica que su ordenador funciona muy lentamente, el técnico no debería comenzar instalando programas de limpieza o reinstalando Windows.

Primero debe recopilar información y comprobar el comportamiento del equipo.

Puede utilizar el Administrador de tareas para consultar el consumo de CPU, memoria RAM y disco.

Si detecta que un proceso está utilizando constantemente el 100 % de la CPU, tendrá una primera pista para continuar el diagnóstico.

Si, por el contrario, observa que la memoria RAM está prácticamente ocupada, deberá investigar qué aplicaciones están consumiendo esos recursos.

La finalidad es identificar la causa del problema y no aplicar soluciones sin conocer previamente su origen.

---

**Concepto fundamental:** el sistema operativo administra los recursos del ordenador y permite que el hardware, las aplicaciones y los usuarios interactúen correctamente.





