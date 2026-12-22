# Guía del CRM de Achievers Lab

*Para el equipo y para cualquier asistente de IA (Gemini, Claude, ChatGPT) que ayude a usar, editar o programar el CRM. Última actualización: 22 de diciembre de 2026.*

## 1. Qué es y dónde está

- **Página:** https://crm-achievers.vercel.app/ (también https://achieverslab.github.io/crm-achievers/). Se entra con Google. Solo pueden entrar los correos autorizados.
- **Todo está en la cuenta de Achievers (achieverslab@innova-digital.com):**

  | Pieza | Dónde |
  |---|---|
  | Código de la página | GitHub `achieverslab/crm-achievers`, archivo `index.html`, que es una sola página con HTML, CSS y JavaScript sin compilar |
  | Publicación | Vercel, equipo «Achievers» (plan gratis): cada cambio que llega a la rama `main` se publica solo en ~1 minuto |
  | Datos | Supabase, proyecto `crm-achievers` (`moxczvwgjyzcmvdjppjz`), creado desde el Vercel de Achievers |
  | Lector con Gemini | Apps Script «CRM Achievers - Lector de correos», hoja «CRM Achievers - puente de correos» y flujo de Workspace Studio «CRM Achievers - Lector de correos», en el Drive de achieverslab@ |
  | Reuniones | Apps Script «CRM Achievers - Calendario», que lee el calendario de achieverslab@ |

- La única pieza fuera de la cuenta de Achievers es el ingreso con Google. Es un cliente OAuth en Google Cloud (proyecto `crm-achievers-516417`) en una cuenta de Daniel. La app de Google está en modo prueba, así que para que alguien entre hay que agregarlo también como usuario de prueba ahí.

## 2. Qué hay en el CRM

Pestañas de la página:
- **Inicio:** tarjetas con las cuentas activas, las tareas pendientes, los próximos pasos y un buscador.
- **Empresas:** tabla y tablero por etapa.
- **Contactos directos:** personas, no empresas.
- **Posibles integrantes:** socios o personas que podrían unirse a Achievers.
- **Invitados** (a clase): expertos que el equipo quiere llevar a las clases. Cualquiera con acceso propone uno desde el formulario de arriba. Estados: Propuesto, Invitado, Confirmado, Ya participó o No puede. Cada ficha guarda el tema, quién lo propone, quién lo contacta y la fecha de la clase. Son contactos con `grupo = "invitado"`.
- **Agenda:** reuniones del calendario de Achievers y tareas.
- **Ajustes:** quién tiene acceso, copias en CSV y cerrar sesión.
- **📤 Subir archivo** (botón de arriba): se sube un Excel, CSV, Word (.docx), TXT, Markdown o JSON, o se pega un texto, y Gemini lo usa para actualizar el CRM. Ver la sección 4.

Datos de una empresa:
- **Etapa:** Lead → Contactado → Reunión → Propuesta → Negociación → Ganado, o Perdido o Pausado.
- **Estado:** Compra, Recompra, Prospección, Reactivar, Base fría o Cerrado.
- **Otros datos:** prioridad, responsables, contactos, formatos (JAM Lite, JAM Clásico, JAM Insider, Laboratorio Vivo, Fireside Chat, Invitado VIP, Bootcamp, Consultoría…), próximo paso con fecha, estado de la propuesta, historial con fechas (contactado, primera reunión, propuesta enviada, decisión…), lo que falta, notas y ciclos de recompra.

## 3. Cómo se actualiza solo (Gemini)

Cada hora pasa esto:
1. `exportar`, en el Apps Script, toma los correos con movimiento de achieverslab@, tanto los recibidos como los enviados, y las notas de reunión de Gemini o Fireflies. Los escribe en la pestaña «Entrada» de la hoja puente, junto con las empresas del CRM que pueden tener que ver.
2. El flujo de Workspace Studio le pregunta a Gemini por cada fila, con la instrucción `studio_instruccion_lector.txt`, y escribe la respuesta en «Resultados».
3. `aplicar`, en el Apps Script, lleva cada respuesta al CRM con la función `acrm_correo_aplicar`.

Reglas del lector:
- **Nunca borra nada** ni cambia los responsables.
- **Lo manual manda:** si alguien editó una ficha a mano después del correo, el lector no le cambia la etapa y deja su sugerencia en las notas.
- Las etapas solo avanzan. Una empresa pasa a «Perdido» solo si rechazó la propuesta.
- Los próximos pasos de una reunión quedan como **tareas**. Se marcan hechas cuando un correo lo muestra, y las de «agendar reunión» se cierran solas cuando la reunión ya está en el calendario.
- Si una conversación habla de **otra empresa** del CRM, lo que se dijo va a la ficha de esa empresa.
- **La tesis, las clases, la universidad, lo personal y las reuniones internas no son clientes:** no entran al CRM.
- Gmail solo se lee: el lector no envía, no borra y no marca correos.

## 4. Subir información (botón «📤 Subir archivo»)

- **Qué se puede subir:** Excel (.xlsx, .xls, .ods), CSV o TSV, Word (.docx), TXT, Markdown o JSON. También se puede pegar un texto. El límite es de 300 filas por archivo; si es más grande, se parte en varios. Los PDF todavía no se pueden leer: se pega su texto.
- **Qué pasa después:**
  - La página convierte el archivo en texto y lo guarda en la tabla `subidas`.
  - En la siguiente vuelta, que es cada hora, el lector lo parte para Gemini: una tabla va de a una fila por vez y un texto va en partes de unos 12.000 caracteres.
  - Gemini actualiza las empresas que ya están (por ejemplo, Puntos Colombia) y crea las que el archivo trae como clientes o posibles clientes.
  - Cada cambio queda en la ficha como una actividad «Archivo», con el nombre de quien lo subió.
- **En qué va:** en la misma ventana se ve cada archivo subido: en espera, leyendo (por ejemplo, 3 de 10 partes) o listo, con las empresas que tocó.
- **Consejo:** escribir en «¿De qué es?» para qué sirve el archivo, por ejemplo «lista de asistentes del evento de Puntos» o «empresas que conocimos en la feria». Así Gemini decide mejor.

## 5. Cómo editar o programar el CRM

### La página (diseño, pestañas, botones, campos)

1. Pedirle a Daniel acceso al repo de GitHub `achieverslab/crm-achievers`.
2. Editar `index.html`, en GitHub o en el computador con `git clone`.
3. Subir el cambio a la rama `main`. Vercel lo publica en ~1 minuto.
4. Antes de subirlo, probarlo. Para un cambio grande, conviene trabajar en otra rama y abrir un pull request para que otra persona lo revise.

Cómo está armado `index.html`:
- Un solo archivo, sin librerías salvo `supabase-js`. SheetJS y mammoth se cargan solo cuando alguien sube un archivo.
- Listas fijas al inicio del script: `ETAPAS`, `CICLOS`, `FORMATOS`, `EQUIPO`, `TIPOS`, `HITOS` y `PROP_ESTADOS`. Para agregar un formato, una persona del equipo o una etapa, se cambian ahí.
- `rpc(nombre, datos)` llama a las funciones `public.acrm_*` de la base.
- Vistas: `vInicio`, `vEmpresas`, `vContactos`, `vSocios`, `vInvitados`, `vAgenda` y `vAjustes`.
- Fichas: `abrir` para una empresa o un contacto y `abrirAct` para una actividad. La subida de archivos es `abrirSubir`.

### La base de datos

- **Cómo se entra:** Vercel (cuenta achieverslab) → Storage → `crm-achievers` → «Open in Supabase» → SQL Editor.
- **Esquema privado:** `achievers_crm`. La página no lee tablas directamente: solo llama funciones `public.acrm_*` («security definer»), que revisan quién es la persona.
- **Tablas:**

  | Tabla | Qué guarda |
  |---|---|
  | `registros` | Todo el CRM: `id`, `tipo` (empresa, contacto o actividad) y `datos` en JSON |
  | `usuarios` | Quién entra, con `admin` y `ve_todo` |
  | `eventos` | Las reuniones del calendario |
  | `correos` | Lo que el lector ya leyó, con su resultado |
  | `subidas` | Los archivos subidos |
  | `ajustes` | Las huellas de las llaves de los scripts |

- **Funciones principales:**

  | Para qué | Funciones |
  |---|---|
  | Datos de la página | `acrm_datos`, `acrm_guardar`, `acrm_borrar` |
  | Personas y acceso | `acrm_yo`, `acrm_usuarios`, `acrm_agregar_usuario` |
  | Reuniones | `acrm_eventos`, `acrm_cargar_eventos` |
  | Lector de Gemini | `acrm_correo_contexto`, `acrm_correo_aplicar` |
  | Archivos subidos | `acrm_subir`, `acrm_subidas`, `acrm_subidas_pendientes`, `acrm_subida_avance` |

- **Antes de cambiar una función, probarla en una transacción que se deshace.** Un bloque `do $$ … raise exception …$$` muestra el resultado y no guarda nada.

### Gemini (qué entiende y cómo decide)

- La instrucción de Gemini está en el paso 4 del flujo de Workspace Studio. Es el texto `studio_instruccion_lector.txt`, con 13 reglas y la plantilla del JSON de respuesta.
- Si se cambian sus reglas, hay que mantener las claves del JSON, porque el Apps Script (`leerRespuesta_`) y la función `acrm_correo_aplicar` las esperan.

### Agregar a una persona

Daniel la agrega en la tabla `usuarios` y como usuario de prueba en Google Cloud. En Ajustes, los administradores ven quién tiene acceso.

## 6. Reglas del equipo

- No poner precios ni valores en pesos en las notas automáticas.
- No escribir que Achievers es aliado de la Universidad de los Andes. Achievers es una empresa enfocada en innovación, fundada en 2024, que conecta a las empresas con talento.
- No mover el CRM a cuentas personales: todo vive en la cuenta de Achievers.
- No subir datos privados de clientes al repo de GitHub, que es público. El repo solo lleva el código de la página.
