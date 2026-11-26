# GUI y CLI en Windows

## 1. GUI (Graphical User Interface)

GUI significa *Graphical User Interface* o interfaz gráfica de usuario.

Es la forma de interactuar con Windows mediante elementos visuales:

- Ventanas.
- Iconos.
- Menús.
- Botones.
- Cuadros de diálogo.
- Explorador de archivos.

Es la interfaz utilizada habitualmente por los usuarios para trabajar con el sistema operativo.

### Herramientas gráficas importantes para soporte N1

| Herramienta | Función |
|---|---|
| Explorador de archivos | Gestionar archivos y carpetas. |
| Configuración | Modificar opciones de Windows. |
| Panel de control | Acceder a herramientas y configuraciones tradicionales. |
| Administrador de tareas | Consultar procesos y consumo de recursos. |
| Administrador de dispositivos | Gestionar hardware y drivers. |
| Administración de discos | Consultar discos, particiones y volúmenes. |
| Visor de eventos | Consultar registros de errores y acontecimientos del sistema. |

## 2. CLI (Command Line Interface)

CLI significa *Command Line Interface* o interfaz de línea de comandos.

Permite interactuar con el sistema operativo escribiendo instrucciones mediante texto en una consola.

Por ejemplo:

```cmd
ipconfig
```

Este comando muestra información relacionada con la configuración de red del equipo.

La CLI permite:

- Consultar información del sistema.
- Diagnosticar problemas.
- Ejecutar operaciones.
- Administrar determinados componentes.
- Automatizar tareas.

## 3. CMD (Símbolo del sistema)

CMD es el intérprete de comandos tradicional de Windows.

Permite ejecutar instrucciones para consultar información y realizar operaciones habituales.

### Comandos básicos

| Comando | Función |
|---|---|
| `ipconfig` | Consultar configuración IP. |
| `ping` | Comprobar conectividad con otro equipo. |
| `hostname` | Mostrar el nombre del equipo. |
| `whoami` | Mostrar el usuario actual. |
| `systeminfo` | Consultar información del sistema. |
| `dir` | Mostrar archivos y carpetas. |
| `cd` | Cambiar de directorio. |
| `mkdir` | Crear una carpeta. |

Ejemplo:

```cmd
hostname
```

Muestra el nombre del equipo desde el que se ejecuta el comando.

## 4. PowerShell

PowerShell es una herramienta de administración y automatización de Windows.

Permite ejecutar comandos, consultar información y desarrollar scripts para automatizar operaciones.

A diferencia de CMD, PowerShell trabaja con objetos estructurados, lo que facilita filtrar, transformar y procesar información.

### Comandos básicos

| Comando | Función |
|---|---|
| `Get-ComputerInfo` | Consultar información del equipo. |
| `Get-Process` | Consultar procesos en ejecución. |
| `Get-Service` | Consultar servicios de Windows. |
| `Get-NetIPConfiguration` | Consultar configuración de red. |
| `Get-ChildItem` | Listar archivos y carpetas. |
| `Get-Date` | Mostrar fecha y hora. |

No es necesario dominar scripting avanzado para comenzar en soporte N1, pero conviene conocer PowerShell y sus comandos habituales.

## 5. Windows Terminal

Windows Terminal es una aplicación que permite trabajar con diferentes intérpretes de comandos desde una misma ventana.

Puede incluir perfiles para:

- CMD.
- Windows PowerShell.
- PowerShell moderno.

No es lo mismo que CMD o PowerShell: Terminal es la aplicación que proporciona la ventana y las pestañas donde se ejecutan esos intérpretes.

## 6. Cómo abrir CMD y PowerShell

### Desde Inicio

Buscar `cmd` o `PowerShell`.

### Desde Ejecutar

Pulsar `Win + R` y escribir:

```text
cmd
```

O:

```text
powershell
```

### Desde Windows Terminal

Abrir Terminal desde el menú Inicio y seleccionar el perfil deseado.

## 7. ¿Cuándo utilizar GUI o CLI?

La elección depende de la tarea.

| Situación | Herramienta recomendable |
|---|---|
| Consultar espacio de almacenamiento | GUI |
| Identificar procesos que consumen CPU | GUI |
| Consultar configuración IP | CMD o PowerShell |
| Comprobar conectividad | CMD (`ping`) |
| Consultar servicios | PowerShell |
| Gestionar particiones | GUI |
| Consultar nombre del equipo | CMD (`hostname`) |
| Automatizar tareas repetitivas | PowerShell |

Ambas interfaces son complementarias. Un técnico debe saber utilizar las dos.

## 8. Precauciones

No todos los comandos tienen el mismo efecto.

- Los comandos de consulta muestran información.
- Otros comandos crean, modifican o eliminan elementos.
- Algunos requieren privilegios administrativos.

Ejemplos:

| Comando | Efecto |
|---|---|
| `hostname` | Consulta el nombre del equipo. |
| `ipconfig` | Consulta la configuración de red. |
| `whoami` | Consulta el usuario actual. |
| `mkdir` | Crea una carpeta. |
| `del` | Elimina archivos. |
| `format` | Formatea una unidad. |

Antes de ejecutar un comando debemos conocer su función, sus parámetros y sus posibles consecuencias.

## 9. Idea clave para soporte N1

GUI y CLI son dos formas diferentes y complementarias de interactuar con Windows.

La GUI facilita la administración visual y la CLI permite ejecutar instrucciones de forma directa, consultar información y automatizar tareas.

Un técnico N1 debe saber cuándo utilizar cada una.
