# App de seguimiento CACECA — EIN Anáhuac Cancún (código fuente)

Código completo de la aplicación de seguimiento a la acreditación CACECA 2026–2031 de la Escuela Internacional de Negocios, Universidad Anáhuac Cancún.

## Contenido
- `index.html` — la aplicación completa (un solo archivo: HTML, CSS y JavaScript).
- `img/` — logo de CACECA, logo de la Escuela, membrete oficial y fotografías de las coordinadoras.

## ⚠️ Importante: qué funciona y qué no fuera de Claude

Esta app guarda sus datos y sus archivos en el entorno de artefactos de Claude (`claude.use('db')`, `claude.use('assets')`). **En GitHub Pages la página abre, pero no puede conectarse a esos servicios**: mostrará «Sin conexión a los datos» y no habrá claves de acceso, ni evidencias, ni buzón.

Por eso este repositorio sirve como **respaldo del código**, no como una instalación funcional.

La aplicación en operación vive en: https://claude.ai/artifact/4g6wgXMi17RkhzRKJFuwLr

Para tenerla funcionando en un dominio propio haría falta sustituir la capa de datos por un backend (por ejemplo Supabase o Firebase), que guarde la base de datos, las claves y los archivos de evidencia.

## 🔒 Haz este repositorio PRIVADO

Estos archivos contienen **datos personales y material institucional**:
- Nombres, correos institucionales y extensiones telefónicas de las coordinadoras y del equipo.
- Fotografías de las coordinadoras y de la auditora.
- El **membrete oficial** de la Universidad Anáhuac Cancún (`img/membrete.jpg`), que en manos ajenas permitiría fabricar documentos de apariencia oficial.

Al crear el repositorio elige **Private**. Nota: con una cuenta gratuita, GitHub Pages no publica desde repositorios privados — lo cual aquí no importa, porque la app no funciona en Pages de todos modos.

El sitio público con el plan y los tutoriales es otro repositorio distinto (`seguimiento-caceca`), que sí puede ser público porque no lleva fotos, correos ni membrete.
