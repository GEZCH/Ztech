# ZTech

### Aplicación móvil para la gestión de notebooks reacondicionados

ZTech es una aplicación desarrollada en Flutter, orientada a la gestión del inventario, reparación, reacondicionamiento y venta de notebooks.

El sistema permite centralizar la información de los equipos y mantener la trazabilidad de sus estados durante las distintas etapas del proceso operativo.

## Funcionalidades principales

- Autenticación de usuarios y gestión de roles.

- Administración de usuarios y registro de eventos del sistema.

- Registro y gestión de inventario de notebooks.

- Gestión de equipos en reparación, disponibles y en merma.

- Historial de estados de los equipos.

- Registro y consulta de ventas.

- Generación de comprobantes de salida en PDF.

- Dashboard administrativo con indicadores y alertas de stock.

- Generación de reportes y exportación de información.

- Recuperación de contraseña y cierre de sesión por inactividad.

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

- `admin`: administración de usuarios y eventos.

- `auth`: autenticación.

- `bodega`: gestión de inventario.

- `dashboard`: indicadores administrativos.

- `tecnico`: gestión del flujo técnico.

- `ventas`: gestión comercial.

- `reportes`: consulta de reportes.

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

2. Instalar las dependencias mediante `flutter pub get`.

3. Crear y configurar un proyecto propio de Firebase.

4. Habilitar Firebase Authentication y Cloud Firestore.

5. Generar la configuración mediante `flutterfire configure`.

6. Configurar las reglas de seguridad y los datos necesarios para el funcionamiento de la aplicación.

7. Ejecutar la aplicación mediante `flutter run`.

Por motivos de seguridad y privacidad, los archivos de configuración de Firebase del proyecto original y las credenciales de acceso no se incluyen en este repositorio.

## Metodología de trabajo

El proyecto fue desarrollado colaborativamente mediante Scrum, organizando el trabajo en Sprints y utilizando Git y GitHub para el control de versiones.

## Sobre este repositorio

Este repositorio corresponde a una copia de un proyecto universitario desarrollado en equipo, compartida con fines académicos y de portafolio profesional.

Las contribuciones individuales descritas anteriormente corresponden a mi participación en el proyecto.



## Equipo de desarrollo

Proyecto universitario desarrollado colaborativamente por:

- Giuliana Zúñiga.
- Danya Durán.
- Aaron Orellana.
- David Castro.
- Antony Marivil.

Se reconoce la participación y contribución de todos los integrantes en el desarrollo del proyecto original.
