
# 4. Gestión de dispositivos y drivers en Windows

## 4.1. Gestión de dispositivos

Windows debe detectar, identificar y gestionar los dispositivos de hardware conectados al ordenador para que puedan utilizarse correctamente.

Ejemplos de dispositivos:

- Impresoras.
- Tarjetas de red.
- Adaptadores Wi-Fi y Bluetooth.
- Tarjetas gráficas.
- Dispositivos de audio.
- Puertos y controladoras USB.

El sistema operativo gestiona la comunicación entre las aplicaciones y los dispositivos físicos mediante controladores o drivers.

## 4.2. ¿Qué es un driver?

Un **driver o controlador** es un software que permite al sistema operativo comunicarse con un dispositivo de hardware.

Actúa como intermediario entre Windows y el dispositivo, permitiendo que el sistema operativo conozca cómo utilizarlo.

Por ejemplo, cuando conectamos una impresora:

1. Windows detecta el dispositivo.
2. Identifica el hardware.
3. Busca un controlador compatible.
4. Carga el controlador.
5. Permite que Windows y las aplicaciones envíen trabajos de impresión.

Sin un controlador adecuado, el dispositivo puede no funcionar o presentar funcionalidades limitadas.

Algunos dispositivos utilizan controladores genéricos incluidos en Windows. Otros necesitan controladores específicos proporcionados por el fabricante.

## 4.3. Administrador de dispositivos

El **Administrador de dispositivos** es una herramienta de Windows que permite consultar y gestionar el hardware detectado por el sistema operativo.

### Cómo abrirlo

- Clic derecho en Inicio → Administrador de dispositivos.
- `Win + X` → Administrador de dispositivos.
- `Win + R` → ejecutar `devmgmt.msc`.

### Funciones principales

- Consultar los dispositivos detectados.
- Comprobar su estado.
- Identificar problemas de hardware o controladores.
- Consultar información del driver.
- Actualizar o reinstalar controladores.
- Habilitar o deshabilitar dispositivos.
- Desinstalar dispositivos.

### Categorías habituales

| Categoría | Ejemplos |
|---|---|
| Adaptadores de red | Wi-Fi y Ethernet |
| Adaptadores de pantalla | Tarjetas gráficas |
| Controladoras de sonido | Dispositivos de audio |
| Bluetooth | Adaptadores Bluetooth |
| Impresoras | Impresoras instaladas |
| Controladoras USB | Controladoras y puertos USB |
| Dispositivos de sistema | Componentes del sistema |

### Indicadores de estado

- Sin advertencias: Windows no muestra problemas en el dispositivo.
- Triángulo amarillo con exclamación: existe un problema con el dispositivo o su controlador.
- Flecha hacia abajo: dispositivo deshabilitado.

Un indicador de error no significa necesariamente que el hardware esté averiado. Puede tratarse de un problema de controlador, configuración o comunicación.

## 4. Propiedades de los dispositivos

Al abrir las propiedades de un dispositivo podemos consultar información útil para el diagnóstico.

### Pestaña General

Muestra el estado del dispositivo y los mensajes de error que Windows detecta.

Ejemplos:

- Código 28: los controladores del dispositivo no están instalados.
- Código 43: Windows ha detenido el dispositivo porque ha informado de problemas.

Los códigos ayudan a orientar el diagnóstico, pero no siempre identifican por sí solos la causa raíz.

### Pestaña Controlador

Permite consultar información del driver:

- Proveedor.
- Fecha.
- Versión.
- Firma digital.
- Opciones de actualización y desinstalación.

### Pestaña Detalles

Muestra información técnica adicional sobre el dispositivo.

## 5. Instalación y actualización de drivers

Existen diferentes formas de instalar o actualizar controladores.

### A. Instalación automática

Windows detecta el dispositivo y puede instalar automáticamente un controlador compatible.

### B. Windows Update

Podemos consultar los controladores disponibles desde:

Configuración → Windows Update → Opciones avanzadas → Actualizaciones opcionales → Actualizaciones de controladores.

No todos los controladores se distribuyen mediante Windows Update.

### C. Web oficial del fabricante

Cuando necesitamos un controlador específico, podemos descargarlo desde la web oficial del fabricante.

Ejemplos:

- Lenovo.
- HP.
- Dell.
- NVIDIA.
- AMD.
- Intel.

Debemos comprobar el modelo exacto del equipo o dispositivo y la compatibilidad con la versión de Windows instalada.

**Buenas prácticas:**

- Priorizar Windows Update o la web oficial del fabricante.
- Evitar páginas desconocidas de descarga de drivers.
- No utilizar actualizadores automáticos de controladores de procedencia dudosa.
- Comprobar la compatibilidad antes de instalar.
- Evitar actualizar controladores innecesariamente en equipos que funcionan correctamente.

## 6. Incidencias habituales

| Incidencia | Posibles causas |
|---|---|
| No funciona el Wi-Fi | Driver, adaptador deshabilitado o problema de conexión |
| No se escucha el sonido | Controlador o dispositivo de salida incorrecto |
| Windows no reconoce una impresora | Driver, conexión o configuración |
| Bluetooth no funciona | Adaptador deshabilitado, driver o hardware |
| Triángulo amarillo | Error del dispositivo o controlador |
| Un dispositivo deja de funcionar tras actualizar | Posible incompatibilidad del controlador |

No todos los problemas de un dispositivo están relacionados con los drivers. También debemos comprobar alimentación, conexiones, configuración y funcionamiento físico.

## 7. Procedimiento de diagnóstico N1

Ante una incidencia relacionada con un dispositivo:

1. Identificar qué dispositivo falla y desde cuándo.
2. Comprobar conexiones, alimentación y configuración.
3. Abrir el Administrador de dispositivos.
4. Comprobar si Windows detecta el dispositivo.
5. Revisar advertencias, estado y códigos de error.
6. Consultar el controlador instalado y su compatibilidad.
7. Aplicar una solución controlada si procede.
8. Verificar que el dispositivo vuelve a funcionar.

### Precauciones

Antes de desinstalar un controlador debemos valorar las consecuencias.

Por ejemplo, desinstalar el controlador de red puede provocar que el equipo pierda la conexión necesaria para descargar el nuevo controlador.

Siempre que sea posible, debemos disponer previamente del instalador correcto o de un método alternativo de recuperación.

## 8. Idea clave

El Administrador de dispositivos es una de las herramientas fundamentales para un técnico de soporte N1.

Permite comprobar si Windows detecta el hardware, consultar su estado e investigar posibles problemas de controladores.

La regla fundamental es no confundir un error de driver con una avería física: primero debemos diagnosticar y después intervenir.
