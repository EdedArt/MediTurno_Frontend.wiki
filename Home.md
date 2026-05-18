## Especificación de Requisitos de Software (SRS)

**Versión:** 1.0  
**Preparado por:** Edgar Mauricio Arteaga Realpe  
**Organización:** Centro Médico Virtual  
**Fecha de Actualización:** 18 de mayo de 2026  

---

## 1. Introducción

### 1.1 Propósito
Este documento define los requisitos funcionales, no funcionales y la estructura arquitectónica global del ecosistema **MediTurno**, un sistema de agendamiento y gestión de citas médicas basado exclusivamente en una plataforma web responsiva.

### 1.2 Convenciones del Documento
* **RF:** Requisito Funcional.
* **RNF:** Requisito No Funcional.

### 1.3 Audiencia Objetivo
Este documento está dirigido a los desarrolladores de backend y frontend, arquitectos de software, ingenieros de QA y personal administrativo del Centro Médico Virtual.

### 1.4 Alcance del Producto
MediTurno facilita la gestión integral de citas médicas a través de una aplicación web accesible desde cualquier dispositivo, mejorando la eficiencia del servicio médico, optimizando el uso de consultorios y automatizando recordatorios.

### 1.5 Referencias
- Casos de Uso 
[Casos de Uso.docx](https://github.com/user-attachments/files/19946085/Casos.de.Uso.docx)

- Historias de Usuario
[Historias de Usuario.docx](https://github.com/user-attachments/files/19946094/Historias.de.Usuario.docx)

- Requisitos Funcionales y No Funcionales
[Requisitos Funcionales (No).docx](https://github.com/user-attachments/files/19946102/Requisitos.Funcionales.No.docx)

---

## 2. Descripción General

### 2.1 Perspectiva del Producto
MediTurno es una solución de arquitectura distribuida compuesta por un cliente web único (responsivo y optimizado para móviles y escritorio) y un backend basado en una API REST. El sistema centraliza la interacción entre pacientes, médicos y administradores de forma segura.

#### 2.1.1 Presentación e Infraestructura Core
La suite tecnológica del ecosistema está unificada bajo el siguiente Stack de desarrollo:
* **Backend:** Java 17+ con el framework Spring Boot.
* **Base de Datos:** MongoDB (Motor NoSQL documental para almacenamiento flexible de agendas e historiales).
* **Despliegue Frontend Web:** Vercel Cloud Platform.
* **Despliegue Backend y Persistencia:** Render Cloud Services.

#### 2.1.2 Lista de Contexto
El sistema es accedido únicamente a través de navegadores web modernos e interactúa con los siguientes actores y servicios externos:
* **Paciente:** Accede a la plataforma web para registrarse, buscar médicos, agendar, modificar o cancelar citas.
* **Médico:** Accede al panel web para gestionar su disponibilidad de horarios y atender urgencias.
* **Administrador:** Controla la plataforma web para la gestión de usuarios, roles, asignación de consultorios y analítica.
* **Servicio de Mensajería Externo:** Proveedor encargado de despachar notificaciones automáticas (Email/SMS).

### 2.2 Vista Funcional (Componentes)
El backend de la aplicación web se fragmenta en los siguientes componentes lógicos sustantivos:
* **Autenticador de Usuarios:** Control de acceso, registro de cuentas y cifrado de credenciales.
* **Gestor de Citas:** Ejecuta las reglas de negocio vinculadas a la reserva, reprogramación y cancelaciones.
* **Planificador de Horarios:** Almacena y procesa las ventanas de tiempo hábiles de los profesionales.
* **Selector de Médicos:** Motor de búsqueda indexada por especialidades y turnos libres.
* **Asignador de Espacios:** Módulo de infraestructura encargado de bloquear consultorios físicos.
* **Despachador de Alertas:** Conector asíncrono con las APIs externas de notificación.
* **Analizador Estadístico:** Computa reportes de inasistencias y métricas administrativas.

### 2.3 Clases de Usuarios y Características
| Rol | Descripción | Permisos Clave |
| :--- | :--- | :--- |
| **Paciente** | Usuario final del servicio médico | Autogestión de citas web, visualización de historial, edición de perfil. |
| **Médico** | Profesional de la salud | Consulta de agenda diaria vía web, bloqueo de horarios por urgencias. |
| **Administrador** | Personal operativo del centro | Gestión total de roles, control web de consultorios, auditoría de reportes. |

### 2.4 Entorno Operativo

#### Cliente (Usuario Final)
* **Navegadores Compatibles:** Google Chrome (v90+), Microsoft Edge (v90+), Mozilla Firefox (v88+), Opera (v75+).
* **Dispositivos:** PC, Laptop, Tablet o Smartphone con conexión a internet (Visualización mediante Diseño Responsivo).
* **Sistemas Operativos:** Windows 10+, macOS Catalina+, Android 10+, iOS 14+.
* **Hardware Mínimo Recomendado:** 4 GB RAM, Procesador Dual-Core.

#### Servidor (Backend & Cloud)
* **Hosting del API (Render):** Entorno administrado con soporte nativo para ejecutables Java (JAR).
* **Base de Datos (MongoDB Atlas / Render):** Clúster NoSQL con escalabilidad y copias de seguridad automáticas.
* **Hosting del Cliente (Vercel):** Plataforma web perimetral optimizada para despliegues rápidos y alto rendimiento en navegadores.

### 2.5 Restricciones de Diseño e Implementación
* **Plataforma Exclusiva:** El sistema no contará con instaladores ni aplicaciones para tiendas móviles (Play Store/App Store). Toda la experiencia de usuario se consolida en la aplicación web adaptativa.
* **Modelo NoSQL:** Persistencia estructurada mediante documentos JSON/BSON flexibles en MongoDB, optimizando la velocidad de lectura de las agendas.
* **Seguridad:** Comunicaciones cifradas estrictamente bajo protocolo HTTPS. El backend de Spring Boot implementará Spring Security y tokens JWT para validación de sesiones web.

### 2.6 Documentación para el Usuario
- Manual Web y Móvil
- Ayuda en línea
- Guía de Uso
- Video explicando

### 2.7 Supuestos y Dependencias

- Se asume que los usuarios (pacientes, médicos y administradores) disponen de un dispositivo compatible (PC, laptop o smartphone) y acceso a Internet.
- Se asume que los navegadores utilizados están actualizados a las versiones mínimas requeridas (Chrome 90+, Edge 90+, Firefox 88+, Opera 75+).
- El proveedor de servicios de SMS y correo electrónico (notificaciones) estará activo y funcional 24/7.
- Los usuarios manejarán sus credenciales de acceso de forma segura y no compartirán contraseñas.
- El sistema contará con copias de seguridad automáticas para proteger los datos almacenados en la base de datos.
- Se asumirá una carga inicial de hasta 500 usuarios concurrentes, con posibilidades de escalabilidad en el futuro.
- La infraestructura del servidor tendrá configuraciones de alta disponibilidad y tolerancia a fallos básicos (RAID en discos, redundancia de red).
- El sistema backend utilizará servicios de base de datos relacional (MySQL 8.0 o superior) y no relacional opcionalmente en futuras versiones.
- Todas las comunicaciones serán cifradas mediante protocolo HTTPS, cumpliendo con políticas de seguridad de datos personales.
- La interfaz de usuario seguirá principios de diseño responsivo para su correcta visualización en distintos tamaños de pantalla.
- Se dependerá del cumplimiento normativo local sobre tratamiento de datos personales (por ejemplo, GDPR o equivalente nacional).
- Se espera que el servidor de producción esté configurado con actualizaciones automáticas de seguridad.



---

## 3. Requisitos de Interfaz Externa

* **Interfaces de Usuario:** Interfaz gráfica web intuitiva, responsiva y moderna desplegada en Vercel.
* **Interfaces de Software:** Drivers nativos para MongoDB (`spring-boot-starter-data-mongodb`) y endpoints REST expuestos en formato JSON.
* **Interfaces de Comunicación:** Protocolo HTTPS activo para garantizar el cifrado de datos extremo a extremo (Cliente Web <-> API Backend).

---

## 4. Características del Sistema (Requisitos Funcionales)

| Código | Descripción |
| :--- | :--- |
| **RF-001** | El sistema debe permitir a los pacientes registrarse en la web con datos personales y de contacto. |
| **RF-002** | Los usuarios deben poder autenticarse en la plataforma con correo y contraseña cifrada. |
| **RF-003** | El sistema debe permitir a los pacientes programar citas con médicos según la disponibilidad en tiempo real reflejada en la web. |
| **RF-004** | Los pacientes deben poder reprogramar sus citas desde el portal web si existe disponibilidad en la agenda del médico. |
| **RF-005** | Los pacientes deben poder cancelar citas previamente agendadas a través de su perfil web. |
| **RF-006** | Los médicos deben poder definir y actualizar su disponibilidad de horarios mediante su panel web técnico. |
| **RF-007** | El sistema debe despachar recordatorios automáticos de citas por correo electrónico y/o SMS. |
| **RF-008** | La interfaz web debe permitir a los pacientes filtrar y buscar médicos por especialidad y ventanas de tiempo libres. |
| **RF-009** | Los pacientes deben poder consultar en línea su historial de citas médicas pasadas y futuras. |
| **RF-010** | El sistema debe emitir una confirmación digital en pantalla y por mensajería al agendar, modificar o cancelar un turno. |
| **RF-011** | El portal web debe indicar explícitamente el consultorio físico asignado para la atención del paciente. |
| **RF-012** | El backend debe permitir a los médicos, desde su interfaz web, la asignación de citas prioritarias o de urgencia. |
| **RF-013** | El sistema debe segregar las vistas y accesos web según el rol verificado por Spring Security (Paciente, Médico, Administrador). |
| **RF-014** | El sitio web debe contar con una sección de preguntas frecuentes y contacto directo con soporte técnico. |
| **RF-015** | El sistema debe registrar de forma automática en la base de datos la inasistencia del paciente si expira el tiempo de tolerancia. |

---

## 5. Requisitos No Funcionales (RNF)

### 5.1 Calidad de Software
* **Mantenibilidad (RNF_001):** La arquitectura limpia de Spring Boot debe permitir parches en el backend sin interrumpir el cliente web en Vercel, con tiempos de caída menores a 1 minuto.
* **Usabilidad (RNF_002):** La interfaz web responsiva debe garantizar que el usuario agende su cita correctamente en un máximo de 3 pasos desde cualquier tamaño de pantalla.
* **Rendimiento (RNF_004):** Las consultas de disponibilidad web contra MongoDB no deben superar los 2 segundos bajo carga estándar de usuarios concurrentes.
* **Disponibilidad (RNF_005):** La infraestructura web distribuida (Vercel + Render) debe asegurar un 99.9% de disponibilidad operativa mensual.

### 5.2 Objetivos e Impacto del Negocio
* **Eficiencia en Canales:** Centralizar toda la atención en un único canal web interactivo para simplificar los flujos de soporte y la experiencia del usuario.
* **Optimización de Costos:** Eliminar los costos asociados al desarrollo, mantenimiento y comisiones de publicación de aplicaciones nativas en tiendas móviles.

### 5.3 Restricciones de Negocio y Tecnológicas
* **Tiempo de Desarrollo:** El diseño base de la API, las colecciones de MongoDB y el despliegue del frontend adaptativo en Vercel deben consolidarse en un periodo estricto de 4 meses por el equipo de arquitectura.