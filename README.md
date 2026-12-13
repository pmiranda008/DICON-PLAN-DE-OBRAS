# DICON — Planes de obra y partes diarios

Este repositorio reúne dos flujos de **n8n** desarrollados para organizar los planes de obra y registrar partes diarios mediante Telegram.

El proyecto permite recibir informes por texto o audio, solicitar aclaraciones, presentar una vista previa y guardar la información después de la confirmación del usuario.

## Flujos incluidos

### 1. DICON — Plan de obra

Recibe un cronograma en PDF enviado por Telegram con la marca `#plan`.

El flujo:

- Extrae el texto del PDF e identifica la obra y las actividades del cronograma.
- Comprueba si la obra ya tiene un plan registrado.
- Compara la huella MD5 del archivo recibido con la del PDF vigente.
- Si el archivo es idéntico, conserva el seguimiento existente.
- Si es una primera carga o un archivo diferente, guarda el PDF en Google Drive y prepara una nueva versión del seguimiento.
- Actualiza la referencia al plan vigente y conserva las hojas anteriores.

La huella MD5 permite comparar los archivos, aunque tengan el mismo nombre. No compara el significado del contenido: dos PDFs visualmente iguales pueden tener huellas diferentes.

Al finalizar, el usuario recibe enlaces para abrir el seguimiento, consultar el PDF y acceder a la carpeta de planes.

### 2. DICON — Parte diario

Recibe los informes del jefe de obra y acompaña su revisión hasta el registro.

#### Control de acceso

Antes de procesar el informe, consulta los usuarios habilitados y las obras que tienen asignadas. Los usuarios no autorizados reciben un aviso y no continúan con el registro.

#### Ingreso por texto

El usuario escribe o pega el parte en Telegram. El sistema organiza obra, fecha, clima, personal, tareas, ubicaciones, bloqueos e indicadores.

#### Ingreso por audio

El audio se convierte a WAV y Whisper genera una transcripción. Ese texto continúa por el mismo circuito que un informe escrito.

Si no se identifica la obra, el bot solicita que el usuario la indique. Las palabras mal reconocidas pueden corregirse posteriormente por texto.

#### Preguntas y revisión

El bot conserva un borrador y solicita los datos faltantes. También consulta el catálogo del plan para relacionar las tareas con sus apartados.

Cuando necesita una aclaración, muestra alternativas con sus códigos y descripciones. Las tareas sin correspondencia identificada se conservan sin inventar una vinculación.

Antes de guardar, presenta una vista previa con tres opciones:

- **Confirmar:** autoriza el registro.
- **Corregir:** permite modificar la propuesta conservando los demás datos.
- **Cancelar:** descarta la propuesta.

#### Registro, fotos y correcciones

Después de confirmar:

- Guarda una fila en la hoja de seguimiento de la obra.
- Distribuye las tareas vinculadas en las columnas del ítem correspondiente.
- Conserva descripción, cantidad, unidad y avance según lo informado.
- Envía un mensaje con el ID del parte.

El autor puede agregar fotos respondiendo al mensaje de registro. Las imágenes se guardan en Drive y sus enlaces quedan asociados al parte.

También puede solicitar una corrección posterior respondiendo al mensaje con “Corrijo…”, el cambio y su motivo. El sistema presenta otra propuesta para confirmar.

Una corrección aceptada actualiza el mismo parte y registra el valor anterior, el nuevo, el autor, la fecha, el mensaje de origen y el motivo en Historial.

## Organización del almacenamiento

El sistema utiliza un archivo central de Google Sheets con las siguientes pestañas:

| Pestaña | Función |
|---|---|
| `Usuarios_obras` | Usuarios habilitados y obras asignadas. |
| `planes_vigentes` | Referencia al plan actual de cada obra. |
| Seguimiento de cada obra | Partes diarios confirmados. |
| `REG` de cada plan | Catálogo y metadatos del cronograma. |
| `Pendientes` | Borradores, propuestas y sus estados. |
| `Fotos` | Imágenes vinculadas con los partes. |
| `Historial` | Cambios aplicados a partes registrados. |

Los PDF y las fotos se almacenan en Google Drive.

Una tarea programada a las **23:00, hora argentina**, crea una copia del archivo de seguimiento en la carpeta de respaldos. Esta copia incluye la planilla, no los archivos originales de fotos o PDF.

## Tecnologías utilizadas

- **n8n:** coordinación de los flujos e integración de servicios.
- **JavaScript:** validaciones y preparación de datos.
- **Telegram:** recepción de informes, preguntas y confirmaciones.
- **Whisper:** transcripción de audio a texto.
- **OpenRouter:** acceso a los modelos de interpretación.
- **GPT-4o-mini:** extracción inicial de los datos del parte.
- **GPT-6 Luna:** clasificación de actividades y vinculación con el catálogo.
- **Google Sheets:** almacenamiento y consulta.
- **Google Drive:** archivos y respaldos.

## Cómo revisar o utilizar los flujos

Se puede clonar este repositorio o descargar sus archivos JSON.

Para importarlos en n8n:

1. Importar primero el flujo de plan de obra.
2. Importar después el flujo de parte diario.
3. Configurar las credenciales de Telegram, Google Sheets, Google Drive y OpenRouter.
4. Revisar los identificadores de planillas y carpetas.
5. Seleccionar el flujo de plan de obra en el nodo que lo invoca.
6. Verificar la disponibilidad de los servicios de conversión y transcripción.
7. Realizar pruebas en una instancia y planilla propias antes de activar los flujos.




