# Registro de auditoría

Heym escribe una línea de auditoría por cada acción relevante para la seguridad: quién la realizó, sobre qué la realizó y si tuvo éxito. Las líneas se envían a la salida estándar del backend a través del logger `winston.audit`, junto con el registro de acceso de solicitudes, y pueden leerse desde la pestaña **Logs** o con `docker logs`.

El registro de auditoría está **siempre activado**. No hay nada que habilitar ni ninguna variable de entorno que configurar.

## Formato de línea

Una acción produce exactamente una línea autocontenida:

```
2026-08-25 14:02:11 INFO [winston.audit] audit action=credential.delete outcome=success actor_id=8f2c1b04-3d5a-4f21-9c7e-1a2b3c4d5e6f actor_email=alex@example.com target=credential:3a91d7e2-55c8-4b19-b0a1-9e8d7c6b5a43 target_name="OpenAI Prod" credential_type=openai
```

Cada línea incluye estos campos:

| Campo | Descripción |
|-------|-------------|
| `action` | Qué ocurrió, con el formato `resource.verb` — consulte la tabla a continuación. |
| `outcome` | `success`, `failure` o `denied`. |
| `actor_id` | UUID del usuario que realizó la acción. Ausente solo cuando nadie estaba autenticado. |
| `actor_email` | Correo electrónico de ese usuario. En un inicio de sesión fallido, esta es la dirección que se intentó, no una cuenta confirmada. |
| `target` | El objeto sobre el que se actuó, con el formato `type:uuid`. |
| `target_name` | Nombre legible de ese objeto, entre comillas cuando contiene espacios. |

A continuación figuran los campos específicos de cada acción — por ejemplo `credential_type`, `imported`, `grantee_email`, `team_name`. Los valores que contienen un espacio, una comilla o un `=` se entrecomillan; los valores de más de 256 caracteres se recortan con un marcador `...(truncated)`.

## Lectura del registro

El logger de auditoría es un hijo del logger de solicitudes, por lo que ambos llegan al mismo stream sin dejar de ser separables:

```bash
# Only audit lines, no access-log noise
docker logs heym-backend 2>&1 | grep '\[winston.audit\]'

# Everything one user did
docker logs heym-backend 2>&1 | grep 'actor_email=alex@example.com'

# Failed logins and refused access
docker logs heym-backend 2>&1 | grep -E 'outcome=(failure|denied)'

# Everything that touched one credential
docker logs heym-backend 2>&1 | grep 'target=credential:3a91d7e2-55c8-4b19-b0a1-9e8d7c6b5a43'
```

En la aplicación, la pestaña **Logs** lee la misma salida del contenedor. Está controlada por `DOCKER_LOGS_ENABLED` y la lista de permitidos `DOCKER_LOGS_ALLOWED_EMAILS`.

## Qué se registra

Se registra cada cambio de estado. Las lecturas se registran solo cuando la lectura es en sí misma el acto sensible — consultar el historial de ejecuciones de un workflow, abrir una credencial, descargar un archivo. Las lecturas ordinarias de listas y detalles no se auditan; el registro de acceso ya registra que se produjo una solicitud, y auditar cada `GET` enterraría las líneas que importan. La única excepción son las [vistas de página](#page-views), que registran por dónde navegó un usuario autenticado en la aplicación.

### Autenticación

| Acción | Notas |
|--------|-------|
| `auth.register` | `outcome=denied` cuando el registro está deshabilitado o cuando el inicio de sesión con contraseña está desactivado (`reason=password_login_disabled`), `failure` cuando el correo electrónico ya está en uso. |
| `auth.login` | `outcome=failure` registra la dirección intentada y si el correo electrónico era desconocido o la contraseña era incorrecta. |
| `auth.logout` | El actor se resuelve a partir de la cookie de refresh, por lo que un cierre de sesión sin ella se registra sin identidad. |
| `auth.token_refresh` | `outcome=denied` con `reason=refresh_token_replayed_or_revoked` — una señal de robo de token sobre la que vale la pena alertar. |
| `auth.password_change` | `outcome=failure` cuando la contraseña actual era incorrecta. |
| `auth.sso_login` | Inicio de sesión único. `outcome=failure` incluye el motivo por el que se rechazó la respuesta del proveedor; `denied` incluye `email_not_verified`, `domain_not_allowed` o `provisioning_disabled`. |
| `admin.rotate_encryption_key` | Master encryption key rotated; previous keys stored in extra list |
| `auth.mfa_enrol` | User enrolled an authenticator app (TOTP) |
| `auth.mfa_login` | User completed two-factor authentication |
| `auth.mfa_reset` | Administrator reset a user's two-factor enrollment |
| `sso_settings.update` | Un administrador cambió la configuración de [SSO](./sso.md). Registra `enabled` y `password_login_disabled`, nunca el client secret. |
| `sso_settings.test` | Un administrador ejecutó la prueba de conexión de SSO. |

### Vistas de página

`page.view` se registra cada vez que un usuario autenticado abre una página en la aplicación web, con la ruta URL en un campo `path`:

```
2026-10-29 09:14:02 INFO [winston.audit] audit action=page.view outcome=success actor_id=8f2c1b04-3d5a-4f21-9c7e-1a2b3c4d5e6f actor_email=alex@example.com path="/?tab=traces"
```

La ruta es la ruta interna de la aplicación. Las pestañas del dashboard forman parte de ella (`/?tab=traces`), al igual que los identificadores que indican qué está abierto, como `/workflows/<id>`. Solo se conserva una breve lista de parámetros de consulta que identifican la página (`tab`, `dashboard`, `board`, `suite`, `workflowId`, `traceId`); todo lo demás en la cadena de consulta y el fragmento completo se descartan. Las páginas cuyo enlace contiene un secreto, como `/review/<token>`, se registran con el marcador de posición `:token` en lugar del secreto.

El navegador informa de la ruta, por lo que una línea `page.view` muestra adónde dijo el usuario haber ido. No demuestra que el servidor devolviera dicha página. Las visitas a la página de inicio de sesión y a los enlaces abiertos sin haber iniciado sesión no se registran, ya que no tienen ningún usuario asociado.

### Workflows

`workflow.create` · `workflow.update` · `workflow.delete` · `workflow.version_revert` · `workflow.run` · `workflow.history_view` · `workflow.history_unlock` · `workflow.live_run_unlock` · `workflow.history_clear` · `workflow.history_delete` · `workflow.run_history_encryption` · `workflow.share_add` · `workflow.share_remove` · `workflow.team_share_add` · `workflow.team_share_remove` · `workflow.execution_token_create` · `workflow.execution_token_revoke`

`workflow.run` se escribe cuando se inicia una ejecución a través de la API: el botón Ejecutar del editor, el endpoint de ejecución con una sesión, clave API o webhook, el portal de chat y las herramientas MCP. Registra quién la inició, cómo y de qué manera finalizó:

```
[winston.audit] audit action=workflow.run outcome=success actor_id=8f2c1b04-3d5a-4f21-9c7e-1a2b3c4d5e6f actor_email=alex@example.com target=workflow:3a91d7e2-55c8-4b19-b0a1-9e8d7c6b5a43 target_name="Invoice triage" status=success trigger_source=Canvas execution_id=c1d2e3f4-0a1b-4c2d-8e3f-5a6b7c8d9e0f duration_ms=1235 test_run=true
```

`execution_id` vincula la línea con la ejecución en el Historial de ejecuciones. `outcome` es `failure` cuando la ejecución finalizó en `error`, `cancelled` o `timeout`. Una ejecución retenida para revisión humana o mantenida en la cola de concurrencia es una línea `success` con `status=pending` o `status=queued`. Una llamada sin usuario autenticado, como un webhook anónimo o un visitante del portal, carece de `actor_id` o `actor_email`. Las entradas y salidas nunca se escriben.

Las ejecuciones iniciadas por una programación, un nodo trigger, una cola o un evento no constituyen líneas de auditoría. Se ejecutan en la instancia que las reclamó y se registran en el Historial de ejecuciones con su origen de trigger y la instancia ejecutora.

`workflow.history_delete` se escribe cuando alguien elimina una ejecución del historial. Incluye `execution_id`, y `encrypted` para una ejecución de workflow; un colaborador que lo intenta recibe `outcome=denied` con `reason=not_owner`. La eliminación de tu propia ejecución de chat se escribe con `run_type=chat`.

`workflow.history_view` se registra cuando alguien abre el historial de ejecuciones de un workflow. La pequeña consulta que muestra la última ejecución de un workflow en el lienzo o en una lista no genera auditoría.


`workflow.history_view` registra `owned=false` cuando un colaborador consulta el historial de ejecuciones de otra persona. `workflow.delete` registra `outcome=denied` con `reason=not_owner` cuando un colaborador intenta eliminar.

`workflow.history_unlock` se escribe cada vez que alguien desbloquea una [ejecución cifrada](./run-history-encryption.md), sea quien sea: el propietario, un colaborador o un administrador de instancia. Incluye `execution_id`, `owned`, `permission` (`write` o `read`) y `admin`. Un usuario sin acceso al workflow recibe `outcome=denied`, y una ejecución que ya no se puede descifrar recibe `outcome=failure` con `reason=undecryptable`. `workflow.live_run_unlock` se escribe cuando alguien confirma que está viendo una ejecución cifrada en curso en el lienzo, con los mismos campos. `workflow.run_history_encryption` se escribe cuando el propietario activa o desactiva el cifrado, con `enabled` y `previous`; un colaborador que lo intenta recibe `outcome=denied` con `reason=not_owner`.

[winston.audit] audit action=workflow.history_unlock outcome=success actor_id=8f2c1b04-3d5a-4f21-9c7e-1a2b3c4d5e6f actor_email=alex@example.com target=workflow:3a91d7e2-55c8-4b19-b0a1-9e8d7c6b5a43 target_name="Payroll intake" execution_id=c1d2e3f4-0a1b-4c2d-8e3f-5a6b7c8d9e0f owned=false permission=read admin=false

### Credenciales

`credential.create` · `credential.update` · `credential.delete` · `credential.detail_view` · `credential.share_add` · `credential.share_remove` · `credential.team_share_add` · `credential.team_share_remove`

`credential.detail_view` se audita porque abrir una credencial la descifra. Un fallo registra `outcome=denied`, que es el aspecto que tiene un intento de enumeración de identificadores de credenciales.
### Otros recursos

| Recurso | Acciones |
|----------|---------|
| Variables | `variable.create` · `update` · `delete` · `bulk_delete` · `share_add` · `share_remove` · `team_share_add` · `team_share_remove` |
| Almacenes vectoriales | `vector_store.create` · `update` · `delete` · `clone` · `upload` · `item_delete` · `items_delete_by_source` · `share_add` · `share_update` · `share_remove` · `team_share_add` · `team_share_update` · `team_share_remove` |
| Alertas | `alert.create` · `update` · `delete` · `event_acknowledge` · `share_add` · `share_remove` · `team_share_add` · `team_share_remove` · `disable_on_access_revoke` |
| Tablas de datos | `data_table.create` · `update` · `delete` · `clone` · `row_create` · `row_update` · `row_delete` · `rows_clear` · `rows_bulk_create` · `import_csv` · `export_csv` · `share_add` · `share_remove` · `team_share_add` · `team_share_remove` |
| Dashboards | `dashboard.create` · `update` · `delete` · `widget_create` · `widget_delete` · `share_add` · `share_remove` · `team_share_add` · `team_share_remove` |
| Boards | `board.create` · `update` · `delete` · `column_create` · `column_update` · `column_delete` · `column_empty` · `card_create` · `card_update` · `card_delete` · `card_move` · `card_run` · `share_add` · `share_remove` · `team_share_add` · `team_share_remove` |
| Drive | `drive.upload` · `download` · `delete` · `delete_all` · `bulk_delete` · `share_create` · `share_revoke` · `team_sharing_update` · `bulk_team_sharing_update` |
| Equipos | `team.create` · `update` · `delete` · `member_add` · `member_remove` |
| Carpetas | `folder.create` · `update` · `delete` · `workflow_move` |

Las operaciones masivas se registran una vez por solicitud con un recuento, no una vez por fila. Una importación CSV de 5.000 filas produce una sola línea `data_table.import_csv` que incluye `imported`, `rejected` y `total`.

## Los secretos nunca se registran

Una línea de auditoría registra identificadores, nombres y recuentos. Nunca registra el contenido de una credencial, el valor de una variable, una contraseña ni un token.

Dos mecanismos lo garantizan. Los puntos de llamada están escritos para pasar únicamente campos seguros, y el asistente de auditoría aplica un redactado como respaldo: cualquier campo cuyo nombre contenga `password`, `secret`, `token`, `api_key`, `value`, `authorization`, `cookie` o similares se sustituye por `***` antes de construir la línea. El redactado excesivo es deliberado: una línea poco útil es mejor que una credencial filtrada.

Cuando un secreto es genuinamente relevante para el registro, solo se registra su forma. Un recurso compartido de archivos registra `password_protected=true`, nunca la contraseña.

## Heym Work

Cuando ejecuta Heym Work junto a Heym, Work emite líneas de auditoría en la salida estándar de su propio contenedor en el mismo formato Winston:

```bash
docker logs heym-work 2>&1 | grep '[winston.audit]'
```

Work registra las acciones de los usuarios en páginas, tableros y registros:

| Acción | Significado |
|---|---|
| `page.create`, `page.update`, `page.delete` | Cambios en páginas y diseños de dashboard |
| `board.column_create`, `board.column_move`, `board.column_delete` | Cambios en el diseño de columnas Kanban |
| `card.create`, `card.move`, `card.archive`, `card.delete` | Eventos del ciclo de vida de las tarjetas |
| `record.create`, `record.update`, `record.delete` | Mutaciones de registros de tablas de datos a través de Work |
| `chat.message` | Prompt del usuario enviado al asistente de Work |
| `export.csv`, `export.json` | Exportaciones de datos |

Cada línea contiene los mismos campos `actor_id`, `actor_email`, `timestamp` y `outcome` que las líneas de auditoría de Heym, por lo que los colectores de registros pueden procesar ambos con una sola canalización.

## Retención

**Las líneas de auditoría existen únicamente mientras exista la salida de log del contenedor.** No se escriben en la base de datos. Recrear el contenedor del backend descarta sus logs.

Si necesita un historial de auditoría que sobreviva a un redespliegue, envíe el stdout del contenedor a algún destino duradero — un log driver, un recolector sidecar o la agregación de logs de su plataforma — del mismo modo que lo haría para cualquier otro log de contenedor.

## Para colaboradores

Emitir una línea de auditoría requiere una sola llamada:

```python
from app.services.audit_log import audit

audit(
    action="credential.delete",
    actor=current_user,
    target_type="credential",
    target_id=credential.id,
    target_name=credential.name,
)
```

El asistente es síncrono, no accede a ninguna base de datos y absorbe sus propios errores, por lo que una llamada de auditoría no puede fallar ni ralentizar una solicitud.

Tres reglas al añadir una:

1. **Nombre la acción como `resource.verb` en snake_case.** `backend/tests/test_audit_log.py` recorre cada llamada a `audit()` bajo `app/api/` y hace fallar la compilación ante un nombre que no coincida, y ante un recurso cubierto que haya perdido todos sus puntos de llamada.

2. **Lea únicamente atributos que estén con certeza presentes.** El `try/except` del asistente protege su propio cuerpo, no las expresiones que usted le pasa: un `AttributeError` en `target_name=workflow.name` se lanza en el punto de llamada, antes de que se ejecute `audit()`, y romperá la solicitud. Lea columnas ORM y variables locales, no atributos opcionales o de carga diferida.

3. **Registre la eliminación antes de eliminar.** Después de `db.delete(row)`, el nombre y el id que desea registrar pueden haber desaparecido. Coloque la llamada por encima de esa línea.
