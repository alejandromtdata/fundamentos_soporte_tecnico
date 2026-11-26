# 3. Gestión de archivos y almacenamiento

## 3.1. ¿Qué es el almacenamiento?

El almacenamiento es el espacio donde un ordenador guarda información de forma persistente.

A diferencia de la memoria RAM, que almacena temporalmente los datos necesarios para ejecutar las aplicaciones, los dispositivos de almacenamiento conservan la información aunque apaguemos el equipo.

Los dispositivos de almacenamiento más habituales son:

- **HDD (Hard Disk Drive):** disco duro mecánico que utiliza platos magnéticos para almacenar información. Tiene componentes móviles y suele ofrecer velocidades inferiores a las de un SSD.
- **SSD (Solid State Drive):** unidad de estado sólido que utiliza memoria flash. No tiene partes mecánicas móviles y ofrece velocidades de lectura y escritura superiores a las de un HDD.
- **Pendrive USB:** dispositivo portátil que utiliza memoria flash para almacenar información.
- **Tarjeta SD:** medio de almacenamiento extraíble utilizado en cámaras, dispositivos portátiles y otros equipos.

Por ejemplo, cuando guardamos un documento de Excel en la carpeta Documentos, el archivo queda almacenado en el SSD o HDD del ordenador.

Esto permite recuperar la información posteriormente, incluso después de apagar el equipo.

Es importante distinguir entre memoria RAM y almacenamiento:

La RAM proporciona espacio de trabajo temporal a las aplicaciones mientras se ejecutan. El almacenamiento conserva los archivos y los datos de forma permanente.

## 3.2. Organización de la información en Windows

Windows utiliza una estructura jerárquica para organizar la información.

Para comprenderla debemos diferenciar tres conceptos: archivo, carpeta y unidad.

### Archivos

Un archivo es una unidad de información que contiene datos.

Puede tratarse de un documento, una imagen, un vídeo, una hoja de cálculo o un programa.

Algunos ejemplos son:

- factura.xlsx
- informe.pdf
- fotografia.jpg
- presentacion.pptx

Los archivos tienen un nombre y normalmente una extensión que permite identificar su tipo.

### Carpetas

Una carpeta es un contenedor que permite organizar archivos y otras carpetas.

Por ejemplo, podemos tener una carpeta llamada Documentos que contiene otras carpetas denominadas Facturas, Informes y Proyectos.

Esta estructura facilita la organización y localización de la información.

### Unidades

Una unidad es un volumen de almacenamiento que Windows puede utilizar y al que normalmente asigna una letra.

Algunos ejemplos habituales son:

- C: suele ser la unidad principal donde está instalado Windows.
- D: puede corresponder a otra partición o a un segundo disco.
- E: puede corresponder a un pendrive USB.

Las rutas permiten identificar la ubicación exacta de un archivo.

Por ejemplo:

C:\Users\Alejandro\Documents\ventas.xlsx

Esta ruta indica que el archivo ventas.xlsx se encuentra dentro de la carpeta Documents, situada en el perfil del usuario Alejandro, en la unidad C:.

## 3.3. Discos físicos, particiones y volúmenes

Estos tres conceptos están relacionados, pero no significan exactamente lo mismo.

### Disco físico

Es el dispositivo real de almacenamiento instalado o conectado al ordenador.

Por ejemplo, un SSD de 1 TB es un dispositivo físico.

### Partición

Una partición es una división lógica de un dispositivo de almacenamiento físico.

Un mismo SSD puede dividirse en varias particiones para organizar el espacio disponible.

Por ejemplo, un SSD de 1 TB podría distribuirse de la siguiente manera:

- Partición C: 250 GB para Windows y aplicaciones.
- Partición D: 750 GB para documentos y otros datos.

Aunque Windows muestre dos unidades diferentes, ambas pueden pertenecer al mismo SSD físico.

### Volumen

Un volumen es una unidad de almacenamiento que el sistema operativo puede utilizar y gestionar.

En configuraciones sencillas, una partición y un volumen suelen coincidir. Sin embargo, técnicamente no son conceptos equivalentes, ya que también pueden existir volúmenes que utilicen varias particiones o discos.

En Windows, los volúmenes suelen aparecer identificados mediante letras de unidad.

### ¿Por qué es importante esta diferencia?

Un técnico debe saber distinguir entre el dispositivo físico y las unidades lógicas que contiene.

Por ejemplo, un ordenador puede tener las unidades C: y D:, pero ambas pueden pertenecer al mismo SSD.

Si ese SSD sufre una avería física, podríamos perder el acceso a las dos unidades.

Por tanto, tener los documentos en D: mientras Windows está instalado en C: no garantiza que los datos estén protegidos frente a un fallo del disco físico.

## 3.4. ¿Qué es un sistema de archivos?

Un sistema de archivos (File System) es el método que utiliza un sistema operativo para organizar, almacenar, localizar y recuperar información dentro de un dispositivo de almacenamiento.

Cuando guardamos un archivo, el sistema necesita gestionar su ubicación, su tamaño, sus datos y otros atributos necesarios para poder recuperarlo posteriormente.

El sistema de archivos proporciona la estructura necesaria para realizar estas operaciones.

En Windows encontramos principalmente los siguientes sistemas de archivos:

### NTFS

NTFS (New Technology File System) es el sistema de archivos habitual en las instalaciones modernas de Windows.

Entre sus características encontramos:

- Permisos de acceso a archivos y carpetas.
- Compatibilidad con archivos de gran tamaño.
- Compresión de archivos.
- Cifrado mediante EFS.
- Registro de cambios que ayuda a mantener la consistencia del sistema de archivos.

Una de sus características más importantes para soporte técnico es la posibilidad de establecer permisos de seguridad sobre archivos y carpetas.

Por ejemplo, una empresa puede disponer de una carpeta denominada Contabilidad a la que solamente determinados usuarios tienen permiso para acceder.

### FAT32

FAT32 es un sistema de archivos antiguo que sigue siendo compatible con numerosos dispositivos.

Su principal limitación es que no permite almacenar archivos individuales de más de 4 GB.

Puede encontrarse en dispositivos USB y otros medios extraíbles.

### exFAT

exFAT es un sistema de archivos diseñado especialmente para dispositivos de almacenamiento extraíbles y tarjetas de memoria.

Permite almacenar archivos superiores a 4 GB y ofrece una compatibilidad amplia entre diferentes sistemas operativos.

Es una opción habitual cuando necesitamos intercambiar archivos entre Windows y macOS.

## 3.5. Problemas relacionados con el espacio de almacenamiento

Cuando un dispositivo de almacenamiento dispone de muy poco espacio libre, pueden aparecer diferentes problemas.

Por ejemplo:

- Algunas aplicaciones no pueden guardar documentos.
- Las actualizaciones pueden fallar por falta de espacio.
- El sistema puede tener dificultades para gestionar archivos temporales.
- Puede disminuir el rendimiento en determinadas operaciones.
- Windows puede tener menos espacio disponible para utilizar el archivo de paginación.

Cuando un usuario indica que no puede guardar archivos o que recibe avisos de espacio insuficiente, debemos comprobar el almacenamiento disponible.

### Cómo comprobar el espacio disponible

Podemos utilizar el Explorador de archivos:

1. Abrir el Explorador de archivos.
2. Acceder a Este equipo.
3. Localizar la unidad correspondiente.
4. Consultar el espacio utilizado y el espacio libre.

También podemos acceder a:

Configuración → Sistema → Almacenamiento.

Esta sección permite consultar cómo se distribuye el espacio ocupado entre diferentes categorías, como aplicaciones instaladas, archivos temporales y documentos.

Si detectamos que la unidad está prácticamente llena, debemos investigar qué está ocupando espacio antes de eliminar información.

Nunca debemos borrar archivos desconocidos o carpetas del sistema simplemente porque ocupen mucho espacio.

## 3.6. Administración de discos en Windows

Windows incorpora una herramienta denominada Administración de discos.

Podemos abrirla mediante:

- Clic derecho en el botón Inicio → Administración de discos.
- Ejecutando diskmgmt.msc.

Esta herramienta permite consultar los discos físicos conectados, las particiones y los volúmenes existentes.

Entre sus funciones encontramos:

- Crear particiones.
- Eliminar volúmenes.
- Formatear unidades.
- Cambiar letras de unidad.
- Ampliar o reducir determinados volúmenes.

Es una herramienta importante para los técnicos de soporte porque permite comprobar cómo está organizado el almacenamiento del equipo.

Sin embargo, debemos tener precaución al utilizarla.

Eliminar una partición o formatear un volumen puede provocar la pérdida de los datos almacenados.

Antes de realizar cualquier modificación debemos:

1. Identificar correctamente el disco y el volumen.
2. Comprobar qué información contiene.
3. Verificar que existen copias de seguridad cuando sean necesarias.
4. Disponer de autorización para realizar la operación.
5. Confirmar que estamos modificando la unidad correcta.

## 3.7. Procedimiento de diagnóstico: disco sin espacio disponible

Imaginemos que un usuario comunica que no puede guardar documentos porque Windows indica que no existe espacio suficiente.

Un técnico N1 puede seguir este procedimiento:

1. Comprobar qué unidad está llena mediante el Explorador de archivos.
2. Consultar el espacio disponible.
3. Acceder a Configuración → Sistema → Almacenamiento.
4. Identificar qué categorías están ocupando espacio.
5. Investigar si existen archivos temporales, aplicaciones innecesarias o descargas antiguas.
6. Consultar con el usuario antes de eliminar información personal.
7. Liberar espacio mediante procedimientos seguros.
8. Comprobar que el usuario puede guardar documentos nuevamente.

El objetivo no es simplemente eliminar archivos, sino identificar la causa de la falta de espacio y recuperar la capacidad de almacenamiento sin comprometer los datos del usuario.

**Concepto fundamental:** Windows utiliza sistemas de archivos para organizar la información y herramientas de administración para gestionar los dispositivos, particiones y volúmenes de almacenamiento.

