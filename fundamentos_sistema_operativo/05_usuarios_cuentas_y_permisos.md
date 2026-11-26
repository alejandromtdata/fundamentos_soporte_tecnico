
# Usuarios, cuentas y permisos en Windows

## 1. Cuentas de usuario

Una cuenta de usuario es una identidad que permite a una persona iniciar sesión en Windows y utilizar el equipo.

Cada cuenta puede disponer de su propia configuración y perfil de usuario.

### Cuenta y perfil: diferencias

- **Cuenta de usuario:** representa la identidad con la que iniciamos sesión.
- **Perfil de usuario:** contiene los archivos y configuraciones personales asociados a esa cuenta.

El perfil suele incluir carpetas como Escritorio, Documentos y Descargas, además de configuraciones personales de aplicaciones y del sistema.

## 2. Tipos de cuentas según su gestión

### Cuenta local

Es una cuenta creada y gestionada en el propio ordenador.

Sus credenciales se administran localmente y no necesita una cuenta Microsoft para iniciar sesión.

Ejemplo: `PC-OFICINA\maria`.

### Cuenta Microsoft

Es una cuenta asociada a los servicios de Microsoft. Permite utilizar una misma identidad en diferentes servicios y dispositivos, y puede facilitar la sincronización de determinadas configuraciones.

### Cuenta corporativa o profesional

Es una identidad utilizada en entornos empresariales.

Puede estar gestionada mediante Microsoft Entra ID o mediante un dominio tradicional de Active Directory.

Estas tecnologías permiten administrar identidades y accesos a recursos corporativos de forma centralizada.

## 3. Tipos de cuentas según sus permisos

### Administrador

Dispone de permisos elevados para realizar cambios importantes en Windows.

Puede realizar tareas como:

- Instalar y desinstalar programas.
- Instalar determinados controladores.
- Modificar configuraciones del sistema.
- Crear y administrar cuentas.
- Cambiar determinadas configuraciones de seguridad.

Una cuenta administradora tiene mayor capacidad de intervención y, por tanto, también puede provocar más daños si se utiliza incorrectamente.

### Usuario estándar

Dispone de permisos limitados y está pensado para el uso cotidiano.

Normalmente puede:

- Ejecutar aplicaciones.
- Crear y modificar sus propios documentos.
- Navegar por Internet.
- Personalizar determinadas opciones de su perfil.

No puede realizar libremente todos los cambios que afectan al conjunto del sistema.

### Principio de mínimo privilegio

Cada usuario debe disponer únicamente de los permisos necesarios para realizar sus tareas.

En una empresa, los empleados deberían utilizar cuentas estándar para el trabajo cotidiano y reservar los privilegios administrativos para las operaciones que realmente los necesiten.

## 4. UAC (User Account Control)

UAC significa *User Account Control* o Control de cuentas de usuario.

Es un mecanismo de seguridad de Windows que solicita confirmación o credenciales cuando una operación necesita permisos administrativos.

Por ejemplo, cuando un usuario estándar intenta instalar un programa que requiere privilegios administrativos, Windows puede solicitar las credenciales de un administrador.

UAC ayuda a controlar la elevación de privilegios y evita que los cambios administrativos se realicen sin autorización.

**Importante:** UAC no es un antivirus. Su función es controlar las operaciones que necesitan permisos elevados.

## 5. Gestión de cuentas en Windows

### Configuración

Ruta habitual:

Configuración → Cuentas → Otros usuarios.

Permite consultar y gestionar determinadas cuentas del equipo.

### Administración de equipos

Se puede abrir mediante:

`compmgmt.msc`

En las ediciones compatibles de Windows:

Administración de equipos → Usuarios y grupos locales → Usuarios.

Desde esta herramienta podemos:

- Crear usuarios locales.
- Deshabilitar cuentas.
- Consultar propiedades.
- Administrar grupos.
- Restablecer contraseñas locales cuando tengamos autorización y permisos.

La herramienta Usuarios y grupos locales no está disponible en todas las ediciones, como Windows Home.

En entornos corporativos, las cuentas pueden depender de una administración centralizada. En ese caso debemos seguir los procedimientos del departamento de sistemas.

## 6. Permisos sobre archivos y carpetas

Los permisos permiten controlar qué usuarios o grupos pueden acceder a archivos y carpetas y qué operaciones pueden realizar.

Los permisos NTFS habituales incluyen:

| Permiso | Funcionalidad |
|---|---|
| Lectura | Consultar archivos y carpetas. |
| Escritura | Crear archivos y guardar cambios. |
| Modificar | Leer, crear, modificar y eliminar archivos. |
| Control total | Administrar permisos y realizar las operaciones anteriores. |

Los permisos pueden asignarse directamente a usuarios o a grupos.

En las empresas es habitual utilizar grupos para administrar accesos de forma más eficiente.

Ejemplo:

- Grupo Administración: acceso a la carpeta de Administración.
- Grupo Dirección: acceso a la documentación de Dirección.

Iniciar sesión correctamente en Windows no garantiza tener permiso para acceder a todos los archivos y carpetas.

## 7. Buenas prácticas de seguridad

- Utilizar cuentas estándar para el trabajo cotidiano cuando sea posible.
- Reservar los privilegios administrativos para tareas que los necesiten.
- No compartir contraseñas.
- Bloquear la sesión al abandonar el puesto mediante `Win + L`.
- Conceder únicamente los permisos necesarios.
- Retirar o deshabilitar accesos cuando corresponda, siguiendo el procedimiento de la empresa.
- No utilizar las credenciales de otros empleados.
- No conceder permisos indiscriminadamente.

La gestión de cuentas y permisos es una parte fundamental de la seguridad de los sistemas informáticos.

## 8. Idea clave para soporte N1

Debemos distinguir tres cuestiones:

1. **Identidad:** quién está iniciando sesión.
2. **Privilegios:** qué operaciones puede realizar esa cuenta en Windows.
3. **Permisos de acceso:** a qué archivos, carpetas y recursos puede acceder.

Son conceptos relacionados, pero no equivalentes.