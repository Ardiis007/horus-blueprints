# HORUS - Plano de Home Assistant: Grabación de cámara al abrir una puerta

Plano (blueprint) de Home Assistant para los controladores HORUS NEXXO 800. Cada vez que se abre una puerta, graba un video corto de la cámara que elijas, puede enviar una alerta por correo y borra solo los videos viejos.

## Importar el plano

1. Abre tu Home Assistant e inicia sesión como administrador.
2. Ve a **Ajustes > Automatizaciones y escenas > Planos**.
3. Pulsa **Importar plano** (abajo a la derecha).
4. Pega este enlace y pulsa **Vista previa** y luego **Importar plano**:

```
https://raw.githubusercontent.com/Ardiis007/horus-blueprints/main/horus_grabacion_camara.yaml
```

## Qué hace

- **Graba** cuando el sensor de la puerta pasa a abierto. El archivo queda en `/media/grabaciones` con el nombre `CAM_ZONA_AAAA-MM-DD_HH-mm-ss.mp4`.
- **Incluye segundos antes de la apertura**, para que el video muestre quién llegó a la puerta, no solo lo que pasa después.
- **Envía un correo** de alerta a los destinatarios que elijas (opcional).
- **Horario de grabación y horario de correo, cada uno por separado** (opcional). Por ejemplo, grabar siempre y enviar correo solo de 6 p. m. a 7 a. m.
- **Borra los videos viejos** de esa zona una vez al día a la hora que elijas.

## Opciones del plano

| Sección | Opción | Valor por defecto |
| --- | --- | --- |
| Grabación | Sensor de la puerta | (la eliges) |
| Grabación | Cámara | (la eliges) |
| Grabación | Zona (opcional) | Nombre de la cámara |
| Grabación | Duración del video | 15 s (5 a 60 s) |
| Grabación | Segundos antes de la apertura | 5 s (0 a 30 s) |
| Horario de grabación | Grabar solo en un horario | No |
| Horario de grabación | Desde / Hasta | 18:00 a 07:00 (solo si activas el interruptor) |
| Horario de grabación | Días con horario | Todos los días (menú desplegable, quita los que no quieras) |
| Horario de grabación | Días de todo el día (sin horario) | Ninguno. Ej.: sábado y domingo graban todo el día |
| Correo | Enviar alerta a | Nadie |
| Horario del correo | Enviar correo solo en un horario | No |
| Horario del correo | Desde / Hasta | 18:00 a 07:00 (solo si activas el interruptor) |
| Horario del correo | Días con horario | Todos los días (menú desplegable) |
| Horario del correo | Días de todo el día del correo (sin horario) | Ninguno |
| Borrado automático | Borrar videos viejos | Sí |
| Borrado automático | Borrar videos con más de | 3 días |
| Borrado automático | Hora del borrado | 07:15 |

Las secciones Horario de grabación, Correo, Horario del correo y Borrado automático vienen cerradas; se abren al tocarlas. Los días se eligen en un menú desplegable (aparecen como etiquetas). Home Assistant no permite ocultar campos según un interruptor, así que cada horario tiene su propia sección con una explicación arriba.

## Requisitos

- Home Assistant **2024.10.0 o superior** (versión verificada: 2026.8.2).
- La carpeta `/media/grabaciones` en el controlador.
- Para el borrado automático, este comando en `configuration.yaml` (y reiniciar Home Assistant):

```yaml
shell_command:
  horus_borrar_videos: 'find /media/grabaciones -maxdepth 1 -type f -name "CAM_{{ zona }}_????-??-??_??-??-??.mp4" -mmin +{{ minutos }} -exec rm {} \;'
```

  Solo borra archivos `CAM_ZONA_…mp4` de la zona de esa automatización. Si ya tienes otro `shell_command:` en el archivo, agrega la línea dentro del bloque existente; no repitas la clave.
- Para el correo, una integración **SMTP** configurada (envío por Gmail u otro) con al menos un destinatario. El plano solo deja elegir destinatarios que ya existan.
- Para ver los videos, la tarjeta **Camera Gallery Card**.

## Crear una automatización por cámara

Una automatización cubre una cámara y un sensor. Para varias puertas, crea una por cada una:

1. Ve a **Ajustes > Automatizaciones y escenas > Planos**.
2. Abre **Automatización - Grabación Cámara** y pulsa **Crear automatización**.
3. Elige el sensor y la cámara, ajusta las opciones y guarda.

## Estado de las pruebas

- **Probado en simulación** (Home Assistant 2026.8.2): grabación con segundos antes, correo a varios destinatarios, horario de correo independiente de la grabación (dentro y fuera de hora, día no permitido y horario que cruza la medianoche) y borrado por días sin tocar otras zonas.
- **No probado en equipo real**: cámara VISTACAM, sensor Z-Wave de puerta y envío real por Gmail.

## Mantenimiento

Para actualizar el plano, reemplaza `horus_grabacion_camara.yaml` en este repositorio. En Home Assistant, abre el plano y pulsa **Volver a importar plano**.
