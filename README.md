
# ZTech

### Aplicación móvil para la gestión de notebooks reacondicionados

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

## Sobre el proyecto

ZTech es una aplicación móvil desarrollada en Flutter, orientada a la gestión del inventario, reparación, reacondicionamiento y venta de notebooks.

El sistema permite centralizar la información de los equipos y mantener la trazabilidad de sus estados durante las distintas etapas del proceso operativo.

El proyecto fue desarrollado colaborativamente en el contexto académico de Ingeniería Civil Informática de la Universidad Autónoma de Chile.

## Capturas de la aplicación

Las siguientes imágenes corresponden a la versión desarrollada y documentada durante el proyecto universitario.

### Acceso y gestión de usuarios

Autenticación de usuarios, administración de cuentas y gestión de permisos según el rol asignado.

| Inicio de sesión | Gestión de roles | Creación de usuarios |
|:---:|:---:|:---:|
| <img src="docs/capturas/inicio-sesion.png" width="220"> | <img src="docs/capturas/gestion-roles.png" width="220"> | <img src="docs/capturas/crear-usuario.png" width="220"> |

### Administración e indicadores

Visualización de indicadores, estadísticas y reportes para apoyar la toma de decisiones.

| Dashboard | Estadísticas | Reportes |
|:---:|:---:|:---:|
| <img src="docs/capturas/dashboard.png" width="220"> | <img src="docs/capturas/estadisticas.png" width="220"> | <img src="docs/capturas/reportes.png" width="220"> |

### Gestión de inventario

Registro de notebooks, consulta de equipos almacenados y visualización de sus características y estados.

| Inventario | Registro de equipos | Detalle del notebook |
|:---:|:---:|:---:|
| <img src="docs/capturas/inventario.png" width="220"> | <img src="docs/capturas/registrar-notebook.png" width="220"> | <img src="docs/capturas/detalle-notebook.png" width="220"> |

### Módulo técnico

Gestión del proceso de revisión y reparación de notebooks, actualización de estados y seguimiento del historial técnico.

| Panel técnico | Actualización de estado | Historial técnico |
|:---:|:---:|:---:|
| <img src="docs/capturas/modulo-tecnico.png" width="220"> | <img src="docs/capturas/actualizar-estado.png" width="220"> | <img src="docs/capturas/historial-tecnico.png" width="220"> |

### Módulo de ventas

Visualización de equipos disponibles, registro de operaciones comerciales y validación de los datos ingresados.

| Equipos disponibles | Registro de venta | Validación de campos |
|:---:|:---:|:---:|
| <img src="docs/capturas/ventas.png" width="220"> | <img src="docs/capturas/registrar-venta.png" width="220"> | <img src="docs/capturas/validacion-venta.png" width="220"> |

> Las capturas fueron obtenidas del manual de usuario del proyecto original. Actualmente, la aplicación no cuenta con un despliegue público.

## Funcionalidades principales

### Seguridad y administración de usuarios

- Autenticación de usuarios y gestión de roles.
- Administración de usuarios.
- Activación y desactivación de cuentas.
- Registro de eventos del sistema.
- Recuperación de contraseña.
- Cierre de sesión por inactividad.

### Inventario y gestión técnica

- Registro y gestión de inventario de notebooks.
- Consulta de características y ubicación de los equipos.
- Gestión de equipos en reparación, disponibles y en merma.
- Historial de estados de los equipos.
- Seguimiento del proceso de reacondicionamiento.

### Gestión comercial y administrativa

- Registro y consulta de ventas.
- Visualización de notebooks disponibles para la venta.
- Generación de comprobantes de salida en PDF.
- Dashboard administrativo con indicadores y alertas de stock.
- Generación de reportes y exportación de información.

## Roles del sistema

La aplicación contempla cinco roles, cada uno con funcionalidades asociadas a sus responsabilidades dentro del proceso operativo.

| Rol | Responsabilidades |
|---|---|
| Superusuario | Administración de cuentas, asignación de roles y consulta de eventos del sistema. |
| Administrador | Visualización de indicadores, estadísticas y reportes para la toma de decisiones. |
| Bodega | Registro de notebooks, gestión de inventario y consulta de estados y ubicaciones. |
| Técnico | Revisión, reparación, actualización de estados y consulta del historial técnico de los equipos. |
| Ventas | Consulta de notebooks disponibles, registro de ventas y gestión de comprobantes. |

## Tecnologías utilizadas

| Área | Tecnología |
|---|---|
| Desarrollo móvil | Flutter |
| Lenguaje | Dart |
| Servicios en la nube | Firebase |
| Base de datos | Cloud Firestore |
| Autenticación | Firebase Authentication |
| Control de versiones | Git y GitHub |
| Metodología | Scrum |

## Arquitectura del proyecto

La aplicación presenta una estructura modular organizada por funcionalidades, separando las interfaces de usuario, los modelos de dominio y el acceso a datos.

Los principales módulos se encuentran en `lib/features/`:

| Módulo | Responsabilidad |
|---|---|
| `admin` | Administración de usuarios y eventos. |
| `auth` | Autenticación de usuarios. |
| `bodega` | Gestión de inventario. |
| `dashboard` | Indicadores administrativos. |
| `tecnico` | Gestión del flujo técnico. |
| `ventas` | Gestión comercial. |
| `reportes` | Consulta de reportes. |

Los componentes reutilizables y las configuraciones generales se encuentran en los directorios `shared`, `core` y `app`.

## Mi participación en el proyecto

**Roles: Scrum Master y desarrolladora móvil.**

Participé en la coordinación del equipo y en el desarrollo de los flujos asociados a los módulos técnico y de ventas.

### Gestión de proyectos

- Coordinación del equipo mediante el marco de trabajo Scrum.
- Seguimiento de tareas, avances e impedimentos.
- Organización y seguimiento de los Sprints.
- Comunicación y coordinación entre los integrantes del equipo.

### Desarrollo móvil

**Módulo técnico**

- Desarrollo del flujo de gestión de equipos.
- Visualización del detalle de notebooks.
- Gestión de estados de reparación, disponibilidad y merma.
- Consulta del historial de equipos.

**Módulo de ventas**

- Desarrollo del flujo comercial.
- Visualización de notebooks disponibles para la venta.
- Registro de ventas.
- Consulta del historial de ventas.
- Gestión de comprobantes de salida en PDF.

## Configuración del entorno

### Requisitos

- Flutter SDK.
- Dart SDK.
- Android Studio o Visual Studio Code.
- Proyecto propio de Firebase.
- FlutterFire CLI.

### Instalación

1. Clonar el repositorio.

   ```bash
   git clone https://github.com/GEZCH/Ztech.git
   ```

2. Acceder al directorio del proyecto.

   ```bash
   cd Ztech
   ```

3. Instalar las dependencias.

   ```bash
   flutter pub get
   ```

4. Crear y configurar un proyecto propio de Firebase.

5. Habilitar Firebase Authentication y Cloud Firestore.

6. Generar la configuración de Firebase.

   ```bash
   flutterfire configure
   ```

7. Configurar las reglas de seguridad, los usuarios y los datos necesarios para el funcionamiento de la aplicación.

8. Ejecutar la aplicación.

   ```bash
   flutter run
   ```

Por motivos de seguridad y privacidad, los archivos de configuración de Firebase del proyecto original y las credenciales de acceso no se incluyen en este repositorio.

Las instrucciones corresponden a la configuración general del proyecto. No se ha verificado recientemente su ejecución con las versiones actuales de las dependencias.

## Metodología de trabajo

El proyecto fue desarrollado colaborativamente mediante Scrum, organizando el trabajo en Sprints y utilizando Git y GitHub para el control de versiones.

## Sobre este repositorio

Este repositorio corresponde a una copia de un proyecto universitario desarrollado en equipo, compartida con fines académicos y de portafolio profesional.

Las contribuciones individuales descritas anteriormente corresponden a mi participación en el proyecto.

## Equipo de desarrollo

Proyecto universitario desarrollado colaborativamente por:

- Giuliana Zúñiga.
- Danya Durán.
- Aarón Orellana.
- David Castro.
- Antony Marivil.

Se reconoce la participación y contribución de todos los integrantes en el desarrollo del proyecto original.

