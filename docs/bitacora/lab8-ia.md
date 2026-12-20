He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E044

<!--
CÓMO SE RELLENA (léelo y borra este comentario si quieres; el script de evaluación lo ignora)
- La PRIMERA línea es obligatoria y no se toca: «He leído la política de uso de IA de la asignatura.»
- Copia este archivo como docs/bitacora/lab8-ia.md (junto a lab8-respuestas.md) y pon tu código en el título.
  Cada laboratorio tiene el suyo: los de los Labs 6 y 7 no se tocan.
- Si NO has usado IA: deja solo la línea «No he usado IA.» y borra la entrada de ejemplo.
- Si la has usado: borra la línea «No he usado IA.» y escribe UNA entrada por cada uso, con los 7 campos.
  Un campo vacío es una entrada incompleta (D3: −0,5 por entrada).
- Preguntar a la IA como tutor o corregir la ortografía de un texto propio está permitido: decláralo también.
  Si no copiaste código, escribe «no aplica» en «Código recibido» y en «Evidencia de ejecución» (no cuentan como vacíos).
  Los demás campos son siempre obligatorios.
- Una entrada con TODOS los campos vacíos (la de ejemplo sin tocar) no cuenta: se ignora.
- El código copiado de una IA puntúa si lo EJECUTAS en tu contenedor, lo EXPLICAS con tus palabras,
  dices para qué lo usaste y adjuntas aquí el código y el prompt LITERAL.
-->


## Entrada 1
- **Herramienta:**
Claude Sonnet 5.5 Extra 
- **Prompt (literal, copiado tal cual):**
```text
Actúa como tutor de administración de bases de datos Oracle (enfoque 1Z0-182 / 1Z0-183) para una práctica de concurrencia y undo.
No redactes respuestas de entrega ni uses datos o salidas de ejecución.
Para cada uno de los siguientes conceptos, explícame en 2-3 frases claras: (a) qué mecanismo interno de Oracle interviene, (b) qué trade-offs o riesgos tiene y (c) qué pista conceptual debería buscar en mis propias vistas/trazas para comprobarlo:
- Bloqueos TX/TM, sesiones INACTIVE y MAX_IDLE_BLOCKER_TIME
- Deadlocks (ORA-00060): víctima a nivel de sentencia vs. transacción y orden fijo de bloqueo
- FK sin índice en 26ai (enq: TX S(4) vs. TM) y CREATE INDEX ... ONLINE
- Actualización perdida (FOR UPDATE, UPDATE atómico y control optimista)
- ORA-00054: NOWAIT, WAIT n, SKIP LOCKED y DDL_LOCK_TIMEOUT
- SAVEPOINT / ROLLBACK TO y convivencia de modos TM (RS, RX, S, SRX, X)
- READ COMMITTED, SERIALIZABLE y READ ONLY (ORA-01456)
- ORA-01555 vs. ORA-30036 (V$UNDOSTAT, USED_UBLK, RETENTION GUARANTEE)
- Crash recovery tras SHUTDOWN ABORT (roll forward, abrir, rollback)
- Flashback Query (AS OF SCN), TEMP_UNDO_ENABLED y cambio de UNDO_TABLESPACE

Al final, hazme 3 preguntas cortas de tipo entrevista técnica para comprobar si lo he entendido.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
Bloqueos TX/TM, sesiones INACTIVE y MAX_IDLE_BLOCKER_TIME

Mecanismo: los TX protegen filas hasta COMMIT/ROLLBACK y los TM protegen la estructura de la tabla; si una sesión queda INACTIVE con transacción abierta, retiene el bloqueo.

Trade-off: MAX_IDLE_BLOCKER_TIME corta bloqueadores inactivos de forma automática en 26ai, pero deshace su trabajo sin avisar al cliente.

Pista a mirar: BLOCKING_SESSION, STATUS, LAST_CALL_ET y LMODE/REQUEST en V$LOCK.

Deadlocks (ORA-00060) y orden fijo

Mecanismo: ciclo de espera mutua entre transacciones que Oracle rompe eligiendo una víctima y deshaciendo solo su sentencia (no su transacción).

Trade-off: bloquear siempre en el mismo orden evita ciclos a costa de breves colas de espera.

Pista a mirar: grafo de espera en la traza y el alert log.

FK sin índice en 26ai y CREATE INDEX ... ONLINE

Mecanismo: sin índice en la columna hija, borrar o actualizar la clave padre obliga a sincronizar con transacciones abiertas en la hija (en 26ai se observa como espera TX en modo S(4), históricamente asociada a contención TM).

Trade-off: ONLINE reduce el impacto sobre el DML, pero espera a transacciones abiertas para cerrar.

Pista a mirar: ROW_WAIT_OBJ# apuntando a la tabla hija y claves ajenas sin índice.

Actualización perdida

Mecanismo: patrón leer-calcular-escribir sin serialización donde la última escritura sobrescribe cambios previos.

Trade-off: FOR UPDATE serializa y espera; el UPDATE atómico evita leer pero no sirve si decides por el valor previo; el control optimista no bloquea pero exige reintentar.

Pista a mirar: 0 esperas con saldos menores a lo esperado.

ORA-00054: NOWAIT, WAIT n, SKIP LOCKED y DDL_LOCK_TIMEOUT

Mecanismo: NOWAIT y WAIT n controlan cuánto espera un SELECT ... FOR UPDATE; SKIP LOCKED omite filas bloqueadas; DDL_LOCK_TIMEOUT fija la espera de un DDL.

Trade-off: saltar filas puede dejar trabajo pendiente para otro lote; esperar demasiado en DDL alarga ventanas de mantenimiento.

Pista a mirar: V$LOCKED_OBJECT (LOCKED_MODE) y el parámetro ddl_lock_timeout.

SAVEPOINT / ROLLBACK TO y modos TM (RS, RX, S, SRX, X)

Mecanismo: deshace cambios posteriores al punto de guardado sin cerrar la transacción; RX (DML) convive con RS y RX, pero choca con S, SRX y X.

Trade-off: no libera bloqueos ya adquiridos por sesiones que esperaban antes del rollback parcial.

Pista a mirar: si la transacción sigue activa y qué sesiones siguen en cola.

READ COMMITTED, SERIALIZABLE y READ ONLY (ORA-01456)

Mecanismo: READ COMMITTED da consistencia por sentencia; SERIALIZABLE y READ ONLY fijan una instantánea por transacción usando undo; READ ONLY prohíbe DML (ORA-01456).

Trade-off: lecturas largas mantienen dependencia del undo.

Pista a mirar: diferencia entre dos agregaciones dentro de la misma transacción.

ORA-01555 vs. ORA-30036

Mecanismo: ORA-01555 afecta al lector cuando falta undo reutilizado; ORA-30036 afecta al escritor cuando no hay espacio para extender el undo.

Trade-off: RETENTION GUARANTEE protege al lector pero puede provocar ORA-30036 en escrituras; partir en lotes con COMMIT reduce undo propio pero empeora ORA-01555 a lectores.

Pista a mirar: SSOLDERRCNT, NOSPACEERRCNT, MAXQUERYLEN en V$UNDOSTAT y USED_UBLK en V$TRANSACTION.

Crash recovery tras SHUTDOWN ABORT

Mecanismo: al arrancar, aplica redo (roll forward), abre la base y deshace con undo lo no confirmado (rollback).

Trade-off: la base puede quedar accesible mientras se completan limpiezas pendientes, sin requerir restauración de ficheros si no hay daño físico.

Pista a mirar: líneas de inicio de recuperación y aplicación de redo en el alert log.

Flashback Query (AS OF SCN), TEMP_UNDO_ENABLED y cambio de UNDO_TABLESPACE

Mecanismo: AS OF SCN lee imágenes previas del undo dentro de la retención; TEMP_UNDO_ENABLED desvía undo temporal para reducir redo; cambiar UNDO_TABLESPACE rota el undo activo en caliente.

Trade-off: fuera de ventana o sin espacio, la consulta falla; el tablespace saliente espera a sus transacciones antes de retirarse.

Pista a mirar: estado de segmentos en el cambio y volumen de redo en pruebas temporales.
```
- **Dónde lo usé (parte, script o pregunta):** 
Al principio de la practica
- **Propósito (para qué lo necesitaba):**
Orientarme en la realización de la práctica y realización sastifactoriamente 
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 
Ese prompt le pide a la IA que actúe como un tutor conceptual de Oracle (sin redactar respuestas de entrega ni usar datos propios) para explicar de forma breve el mecanismo interno, los riesgos y las vistas clave de cada tema de la práctica.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** 
docs/bitacora/lab8/evidencia/incidentes/20261216T165110Z_INC-803_verificar.txt
