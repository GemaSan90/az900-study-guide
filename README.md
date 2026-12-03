# Guía de Estudio AZ-900 — Microsoft Azure Fundamentals

Manuales y apuntes visuales para preparar el examen **AZ-900**, con explicaciones orientadas al perfil de **Administración de Sistemas (SMR / ASIR)**. Incluye resúmenes visuales, traducción de conceptos al entorno de sistemas e infraestructura y referencias a Microsoft Learn.

---

## 📚 Estructura de módulos

### Bloque 1: Conceptos Cloud (25–30 %)
- [Módulo 1: Descripción de la informática en la nube](modulo-1.html)
- [Módulo 2: Ventajas de usar servicios en la nube](modulo-2.html)
- [Módulo 3: Tipos de servicio en la nube (IaaS, PaaS, SaaS)](modulo-3.html)

### Bloque 2: Arquitectura y Servicios de Azure (35–40 %)
- [Módulo 4: Componentes arquitectónicos principales](modulo-4.html)
- [Módulo 5: Servicios de proceso en Azure](modulo-5.html)
- [Módulo 6: Redes y conectividad en Azure](modulo-6.html)
- [Módulo 7: Almacenamiento en Azure](modulo-7.html)

### Bloque 3: Administración y Gobierno (30–35 %)
- [Módulo 8: Identidad, acceso y seguridad](modulo-8.html)
- [Módulo 9: Etiquetas (tags) en Azure](modulo-9.html)
- [Módulo 10: Gobernanza y cumplimiento en Azure](modulo-10.html)
- [Módulo 11: Herramientas de administración, Azure Arc y ARM](modulo-11.html)
- [Módulo 12: Herramientas de supervisión de Azure](modulo-12.html)

---

## 🛠️ Laboratorios prácticos

- [Laboratorio 1: Hospedaje de un sitio web estático en Azure Blob Storage](laboratorio-1.html) — Despliegue serverless, gestión del contenedor `$web` y validación del sitio.
- [Laboratorio 2: Etiquetas y bloqueos de recursos en Azure](laboratorio-2.html) — Creación de recursos, aplicación de etiquetas, pruebas de bloqueos y limpieza final.
- [Laboratorio 3: Creación de un punto de conexión web sencillo con Azure Functions](laboratorio-3.html) — Publicación de una función HTTP, control de acceso, monitorización y limpieza.
- [Laboratorio 4: Configurar el nuevo acceso de los empleados (Entra ID y RBAC)](laboratorio-4.html) — Creación de usuarios y grupos, asignación del rol Lector a nivel de grupo de recursos, comprobación de privilegios mínimos y limpieza.

Las capturas de los laboratorios se guardan en `images/` y se referencian desde las páginas HTML mediante rutas relativas. El Laboratorio 4 utiliza estos seis archivos:

```text
images/lab4-01-cuenta-almacenamiento-creada.png
images/lab4-02-grupo-rg-readers-y-miembro.png
images/lab4-03-asignacion-rol-lector-grupo-recursos.png
images/lab4-04-traza-create-role-assignment.png
images/lab4-05-verificacion-acceso-privilegios-minimos.png
images/lab4-06-limpieza-grupos-recursos-eliminados.png
```

---

## 🛠️ Filosofía del manual

- **Visual > Texto:** esquemas, diagramas y tablas estructuradas.
- **ASIR Edition:** conceptos relacionados con Windows Server, Active Directory, redes e infraestructura local.
- **AZ-104 Ready:** base sólida para continuar con la certificación de administración.

---

*Gema San · Sueña. Aprende. Crece.*
