# Calendario de Vacaciones — Equipo

App estática (sin backend) para cargar períodos de vacaciones del equipo y verlos en un calendario por mes (timeline).

## Funcionalidades
- Formulario: nombre, fecha inicio, fecha fin, color opcional.
- Múltiples rangos por persona; se muestran como barras en el mes seleccionado.
- Fines de semana sombreados y línea de "hoy".
- Persistencia en `localStorage` (queda guardado en el navegador).
- Exportar/Importar JSON para compartir los datos.
- Edición y borrado de registros desde la tabla.

## Publicar
- **GitHub Pages**: subí los archivos y activá Pages.
- **Netlify**: arrastrá la carpeta y listo.
- **Firebase Hosting**: `firebase init hosting` → `firebase deploy --only hosting`.

> Si querés multiusuario real (equipo cargando en simultáneo), conviene agregar Firestore/Firebase Auth. Lo puedo preparar en otra versión.

