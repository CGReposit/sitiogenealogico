# Archivo genealógico familiar

![Paisaje de Segovia con la catedral al fondo](assets/segovia-portada.jpg)

Este repositorio reúne y organiza información genealógica de distintas ramas familiares. Su propósito es conservar la memoria de sus integrantes y facilitar la consulta de sus vínculos familiares a lo largo de las generaciones.

## Objetivos

- Reunir los datos familiares disponibles en un espacio común.
- Documentar, cuando constan, nombres, fechas y lugares de nacimiento y defunción.
- Facilitar la consulta de progenitores, parejas y hermanos.
- Presentar las distintas ramas familiares de forma clara y navegable.
- Mantener una base de datos estructurada que pueda ampliarse y corregirse conforme aparezcan nuevas fuentes.

## Contenido del repositorio

| Archivo | Descripción |
| --- | --- |
| `index.md` | Página principal del sitio. |
| `family-directory.html` | Directorio interactivo con búsqueda, filtros por rama familiar y fichas desplegables. |
| `family-data.json` | Datos genealógicos estructurados que utiliza el directorio. |
| `_config.yml` | Configuración del sitio Jekyll y de GitHub Pages. |
| `assets/segovia-portada.jpg` | Imagen de cabecera del repositorio. |

## Organización de las fichas

Cada ficha puede incluir:

- **Datos personales:** nombre y fechas de nacimiento y defunción, cuando se conocen.
- **Progenitores:** los padres registrados para esa persona.
- **Pareja o cónyuge:** cuando figura en los datos disponibles.
- **Hermanos:** personas que comparten los mismos dos progenitores registrados, junto con sus fechas de vida cuando constan.
- **Lugares y notas:** información adicional conservada en el registro genealógico.

Las relaciones entre hermanos se calculan a partir de los progenitores consignados en los datos. Por ello, que una persona no aparezca en una lista de hermanos no demuestra necesariamente que no los tuviera: puede significar que la información disponible es incompleta.

## Fuentes y criterios

La información procede de los registros familiares recopilados y de las exportaciones del árbol genealógico utilizadas para actualizar el proyecto. Se procura conservar los datos tal como aparecen en las fuentes y no completar fechas, lugares o parentescos mediante suposiciones.

Cuando un dato no está disponible, se indica como desconocido o se deja sin especificar. Las fechas parciales se mantienen con el grado de precisión que ofrece la fuente.

## Consultar el árbol genealógico

El sitio web está pensado para consultarse desde el navegador. La sección **Directorio familiar** permite explorar los registros y acceder al árbol genealógico externo cuando se necesite una vista más amplia de las relaciones.

## Futuras actualizaciones

Este es un proyecto familiar en evolución. Nuevos documentos, fotografías y datos contrastados permitirán completar las fichas y ampliar las ramas representadas. Se recomienda registrar la procedencia de cada dato nuevo y distinguir siempre entre información documentada y datos pendientes de confirmar.

---

*Proyecto de conservación y consulta de la memoria genealógica familiar.*
