# Bitácora

App para escribir en el iPhone (o cualquier celular) que anota la hora sola. Funciona sin internet.
Tus escritos se guardan **solo en tu teléfono**; la app no envía nada a internet.

## Qué hace

- **Varios escritos.** Botón ＋ para uno nuevo; ☰ para la lista (fecha en pequeño + primera línea),
  búsqueda, papelera, respaldo y ajustes.
- Cada escrito empieza con un **título editable** con la fecha y hora en que empiezas a escribir:
  «Miércoles 18 de noviembre de 2026, 3:24 PM».
- **Cada cambio de minuto, párrafo nuevo con la hora**: `(3:24 PM):`. Si cambia el día, antes pone la fecha.
  No corta palabras: si el minuto cambia a media palabra, espera a que la termines (espacio, puntuación o
  2.5 s sin teclear). No interrumpe si corriges texto viejo o escribes un título/subtema.
- Formatos: Normal, Título, Subtema, **N** (negritas), 6 colores. Contador de palabras.
- Pegar texto de otro lado pega **solo el texto** (sin imágenes ni estilos raros).

## Para no perder nada

- **Guardado automático** en el teléfono mientras escribes (a los 0.3 s de dejar de teclear, y cada 2 s
  como máximo si escribes sin parar).
- Si el teléfono no pudiera guardar, aparece un **aviso rojo** con un botón para sacar un respaldo de rescate.
- **Papelera**: lo borrado se puede restaurar.
- **Respaldo en un solo archivo** (`Bitacora-respaldo-AAAA-MM-DD-HHMM.html`):
  - se **verifica** antes de entregarse (se vuelve a leer y se compara con lo guardado);
  - nunca se crea un respaldo vacío; si tiene **menos** contenido que el anterior, avisa antes;
  - lleva fecha **y hora** en el nombre, así que nunca reemplaza a uno anterior;
  - se lee en cualquier navegador, y la app lo vuelve a separar en escritos al cargarlo.
- **Cargar un respaldo nunca borra texto**: agrega lo que falte; si un escrito tiene dos versiones distintas,
  queda la más reciente y la otra se guarda en la papelera como «otra versión». Un archivo dañado, incompleto
  o que no es un respaldo no cambia nada.
- **Recordatorio** de respaldo (semanal por defecto; se cambia en Ajustes).

## Instalar en iPhone (una sola vez con internet)

1. Abre **https://miguelestudilloestrada-blip.github.io/App-journaling/** en **Safari**.
2. Botón Compartir → **Agregar a pantalla de inicio**.
3. Úsala **siempre desde el ícono**: Safari y el ícono guardan sus datos por separado (la app avisa si
   la abres dentro de Safari).
4. Desde ahí funciona en modo avión.

**Importante:** no cambies la dirección después de instalarla (nombre del repositorio o de usuario de GitHub):
en una dirección nueva la app empieza vacía. Si alguna vez hace falta: respaldo → instalar la nueva → cargar respaldo.

## Respaldo a Google Drive o iCloud Drive

Una sola vez: instala la app de Google Drive, inicia sesión y actívala en la app Archivos
(Explorar → ⋯ → Editar → Google Drive).

Cada vez: ☰ → **Guardar respaldo** → **Guardar en Archivos** → Google Drive (o iCloud Drive) → carpeta → Guardar.
Para recuperar: ☰ → **Cargar respaldo…** y elige el archivo.

**Nunca subas un archivo de respaldo a este repositorio**: si el repositorio es público, cualquiera podría leerlo.

## Archivos

- `index.html`: toda la app.
- `sw.js`: guarda la app en el teléfono para usarla sin internet.
- `manifest.webmanifest`, `icon*`: nombre e ícono al instalarla.
