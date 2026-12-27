# Sistema de gestión de alimentación hospitalaria

Aplicación web para organizar el circuito de solicitud, autorización y entrega de comidas del Servicio de Alimentación y Dietética del Hospital Interzonal de Agudos Especializado en Pediatría **Sor María Ludovica**.

El sistema está pensado para el personal autorizado del hospital. Centraliza en un mismo lugar la información que antes podía quedar distribuida entre planillas, listados y comunicaciones entre sectores, y permite consultar qué se pidió, qué se autorizó y qué se entregó.

## ¿Para qué sirve?

El sistema acompaña las tres etapas principales del circuito:

1. **Solicitud:** el Jefe de Servicio registra las comidas nominadas que necesita su sector.
2. **Revisión y autorización:** el Servicio de Alimentación revisa los pedidos y autoriza las comidas o rechaza el pedido.
3. **Entrega:** el Sector Comedor consulta las comidas autorizadas y registra quién las retira.

Se gestionan desayuno, almuerzo, merienda y cena, junto con los tipos de menú disponibles. El historial conserva las cantidades solicitadas, autorizadas y entregadas para facilitar el seguimiento y la consulta.

## Aplicaciones y arquitectura

El repositorio contiene dos aplicaciones que trabajan juntas:

### `admin/` — Administración y backend

Aplicación privada desarrollada con Flask. La utiliza el Administrador para gestionar usuarios, roles, sectores, personal, tipos de menú y parámetros generales.

También contiene el backend del sistema y expone una **API JSON** bajo `/api`. La API valida la autenticación, los permisos y las reglas de negocio; además, es la vía por la que el portal consulta y actualiza la información. PostgreSQL almacena los datos.

### `portal/` — Portal operativo

Aplicación de una sola página (SPA) desarrollada con Vue. La utilizan los roles operativos del sistema:

- **Jefe de Servicio:** administra los pedidos de su sector.
- **Servicio de Alimentación:** revisa y autoriza pedidos.
- **Sector Comedor:** consulta las comidas autorizadas y registra las entregas.

El portal se comunica con el backend mediante la API JSON; no accede directamente a la base de datos.

```text
Administrador ──> admin/ (Flask, vistas privadas) ──┐
                                                    ├──> PostgreSQL
Roles operativos ──> portal/ (Vue) ──> API JSON ────┘
```

## Tecnologías principales

| Área | Tecnologías |
|---|---|
| Backend y aplicación privada | Python 3.14+, Flask 3, SQLAlchemy, Flask-Migrate, WTForms y Jinja2 |
| Base de datos | PostgreSQL |
| Portal | JavaScript, Vue 3, Vue Router, Pinia y Vite |
| Estilos | Tailwind CSS 4 y Flowbite |
| Herramientas de desarrollo | Poetry para Python y npm para JavaScript |

## Estructura del repositorio

```text
admin/       Aplicación privada Flask, API JSON y migraciones
portal/      SPA Vue para los roles operativos
documents/   Documentación del proyecto y especificación de la API
```

## Equipo

**Grupo 17 — Proyecto 2026, Proyecto de Software - UNLP**

- Martin Fuentes Romano
- Nahir Ayelen Piancazza
- Sofia Garehichi
- Aaron Mendez
- Hans Niggli

## Documentación

- [Propósito y reglas del proyecto](documents/proposito_del_proyecto.md)
- [Documentación de la API](documents/api_docs/api.md)

