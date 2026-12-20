# Laboratorio 8 · Respuestas · E044

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?
Bloqueaba el SID 48 (SERIAL# 15600, pantalla-ana), en INACTIVE (421 s) con TX 327702/865 en X(6) y BLOCK = 1 (20261210T165509Z_C01_diagnosticar.txt). Encima tenía SID 207, 222 y 223 (transferencia-1/-2/-3), activos en enq: TX row lock contention (379–382 s).
2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?
Subir aislamiento o reiniciar no lo quita porque la transacción sigue abierta; se cortó con ALTER SYSTEM KILL SESSION '48,15600' IMMEDIATE (deshizo el -10 de Ana y liberó a los otros en 3 s; 20261210T165816Z_C01_solucionar.txt). Quedó la cuenta 1 en 1015 y MAX_IDLE_BLOCKER_TIME = 5 min (20261210T170144Z_C01_validar.txt).
## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.
En el grafo (FREE_ora_3828.trc, 20261210T170936Z_C02_diagnosticar.txt):

TX-00050017-00000360: tiene X sesión 48 (proc 88, ser 17476), espera X sesión 223 (proc 91, ser 54556).

TX-00070013-00000316: tiene X sesión 223, espera X sesión 48.
2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?
Oracle deshizo solo la sentencia (el 2.º UPDATE, línea 5 de U8.L8_TRANSFERIR) de L1 (ORA-00060), no la transacción; L2 terminó y quedaron 201=1020, 202=980 (20261210T170553Z_C02_provocar.txt, 20261210T170720Z_C02_entender.txt, 20261210T171346Z_C02_observar.txt). Con ORDER BY id_cuenta FOR UPDATE ya no hubo ciclo: 201=1010, 202=990 (20261210T171148Z_C02_solucionar.txt, 20261210T171249Z_C02_validar.txt).
## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?
En 26ai el DELETE (SID 19, bajas, cuenta 10003) estaba en enq: TX row lock contention pidiendo TX S(4) (REQUEST), con ROW_WAIT_OBJ# en MOVIMIENTO por el INSERT abierto de la 216 (cafeteria) en la 55 (20261210T171739Z_C03_entender.txt, 20261210T171908Z_C03_diagnosticar.txt). Antes de 26ai salía enq: TM - contention (TM S(4)).
2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?
Pasó de 47 s esperando (20261210T171739Z_C03_entender.txt) a 00:00:00.00 tras CREATE INDEX u8.ix_mov_cuenta ON u8.movimiento (id_cuenta) ONLINE (1,83 s; 20261210T172053Z_C03_solucionar.txt, 20261210T172152Z_C03_validar.txt). Sin ese índice, tocar la clave del padre obliga a esperar transacciones abiertas en la hija.
## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.
Esperado 1300 (1000 + 3×100), obtenido 1100 (20261211T130150Z_C04_entender.txt):
S1 (0,6s) lee 1000 -> S2 (1,0s) lee 1000 -> S3 (1,4s) lee 1000 -> S1 escribe 1100 -> S2 escribe 1100 -> S3 escribe 1100
2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.
FOR UPDATE serializa en lectura (3 s en total, saldo 1300; 20261211T130523Z_C04_solucionar.txt, 20261211T130631Z_C04_validar.txt). El UPDATE saldo = saldo + x evita leer antes, y el optimista con VERSION no bloquea pero exige reintentar si toca 0 filas (20261211T130713Z_C04_observar.txt).
## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?
Tenía PAGO_PENDIENTE el SID 177 (L8-C09, cobros, INACTIVE 95 s) en modo RX(3) (20261211T130955Z_C09_diagnosticar.txt).
2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?
SKIP LOCKED devolvió 4 filas —pagos 3 (30), 4 (40), 5 (50) y 6 (60)— en 0,4 s (20261211T131050Z_C09_solucionar.txt). Con ddl_lock_timeout = 60 (antes 0), el ALTER TABLE esperó a que cerraran cobros (5,5 s) y tardó 5,15 s (20261211T130955Z_C09_diagnosticar.txt, 20261211T131050Z_C09_solucionar.txt).
## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?
501/502/503 pasaron de 1000/1000/0 (y 1000/1000/0 tras el fallo) a 900/1100/0 con 1 comisión pendiente (id_pago 7, 503, importe 2) (20261210T162727Z_C13_entender.txt, 20261210T163811Z_C13_solucionar.txt, 20261210T163931Z_C13_validar.txt). ROLLBACK TO deshizo solo el +100 de la 502 y dejó abierta 8.32.1612 (20261210T163149Z_C13_diagnosticar.txt).
2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?
Porque ROLLBACK TO no suelta bloqueos TX ni cierra la transacción; S2 (65) siguió esperando a S1 (221) hasta el ROLLBACK final en 13,4 s, aunque S3 con NOWAIT entró al instante en 9,5 s (20261210T163149Z_C13_diagnosticar.txt).
## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?
READ COMMITTED dio DIFERENCIA = 500 porque cada SELECT toma su foto y el segundo ya ve el +500 confirmado (20261211T131607Z_C14_entender.txt, 20261211T131919Z_C14_validar.txt). SERIALIZABLE y READ ONLY dieron 0 (misma foto inicial), pero READ ONLY además bloquea escrituras con ORA-01456 (20261211T131652Z_C14_diagnosticar.txt, 20261211T131919Z_C14_validar.txt).
2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?
El UPDATE dentro de SET TRANSACTION READ ONLY dio ORA-01456 (20261211T131652Z_C14_diagnosticar.txt). Alargar una consulta/transacción de solo lectura aumenta el riesgo de ORA-01555 si el undo se reutiliza (20261211T132307Z_C14_observar.txt).
## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?
UNDO_L8 de 10 MB, AUTOEXTENSIBLE = NO, undo_retention = 900 s; el informe falló a los 20,6 s tras 1 fila (20261211T132655Z_C05_provocar.txt, 20261214T115329Z_C05_entender.txt). Tras RESIZE 200M, AUTOEXTEND ON NEXT 50M MAXSIZE 2G y undo_retention = 1800, leyó 200 000 filas en 21,0 s (20261214T115647Z_C05_solucionar.txt, 20261214T115840Z_C05_validar.txt).
2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?
Lo sufre el lector (consulta larga) y lo provocan las escrituras/commits que reutilizan undo confirmado (SSOLDERRCNT) (20261214T120018Z_C05_observar.txt). Con RETENTION GUARANTEE en tamaño fijo puede fallar el escritor con ORA-30036 (20261214T120018Z_C05_observar.txt).
## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?
Rompería la atomicidad de la operación completa y, al hacer COMMIT por lotes, expondría a los lectores concurrentes a ORA-01555 (20261214T120507Z_C06_solucionar.txt, 20261214T120800Z_C06_observar.txt
## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
Cuenta 1 quedó en 1111 (sobrevivió por durabilidad del redo tras COMMIT) y cuenta 2 volvió a 1000 (se deshizo su 2222 no confirmado) (20261214T121151Z_C12_provocar.txt, 20261214T121835Z_C12_validar.txt
2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?
El roll forward rehace lo registrado en redo (incluyendo cambios no confirmados) y el rollback deshace lo pendiente con undo
## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
SCN 6692232; cuenta 77 tenía 20 movimientos antes, 0 tras el DELETE confirmado y 20 recuperados con AS OF SCN 6692232 (20261214T122419Z_C15_provocar.txt, 20261214T122537Z_C15_entender.txt, 20261214T122954Z_C15_solucionar.txt)
2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?
Con TEMP_UNDO_ENABLED = TRUE el redo bajó de 124 776 bytes (FALSE) a 488 bytes (20261214T122800Z_C15_diagnosticar.txt).

## Parte D · Incidente 1 · INC-803
- **Síntoma (con números):**
baja de cuenta 10144 bloqueada, 0 índices FK en MOVIMIENTO.ID_CUENTA, 1 sesión esperando (20261216T161919Z_INC-803_romper.txt, 20261216T162008Z_INC-803_verificar.txt).
- **Pasos del PB-8 seguidos (herramientas y vistas):**
t8 bloqueos, t8 locks, t8 transacciones, t8 fk U8 (semilla 44).
- **Causa raíz:**
SID 177 (11838, cafeteria, INACTIVE) bloqueaba a SID 229 (2899, bajas) y faltaba índice en MOVIMIENTO.FK_MOV_CUENTA.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
ALTER SYSTEM KILL SESSION '177,11838' IMMEDIATE; (0,90 s) y CREATE INDEX u8.ix_movimiento_id_cuenta ON u8.movimiento (id_cuenta) ONLINE; (2,40 s), en ese orden para no esperar con el ONLINE.
- **Verificación (archivo de evidencia con todo OK):**
20261216T165110Z_INC-803_verificar.txt (todo OK).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**
indexar FKs con borrados/actualizaciones en padre y cortar bloqueos inactivos; asumo la espera del ONLINE y perder el cobro sin confirmar de la cafetería.
## Parte D · Incidente 2 · INC-804
- **Síntoma (con números):**
informe de 24 min (1440 s) falla a los 22,3 s con ORA-01555 (_SYSSMU14_2815717819$), UNDO_RETENTION = 300, AUTOEXTENSIBLE = 0 (20261216T165741Z_INC-804_romper.txt, 20261216T165832Z_INC-804_verificar.txt).
- **Pasos del PB-8 seguidos (herramientas y vistas):**
t8 undo, V$UNDOSTAT, t8 parametros (semilla 44).
- **Causa raíz:**
UNDO_L8 fijo en 10 MB sin autoextensión y retención insuficiente para informes de 24 min.

- **Arreglo aplicado (órdenes exactas) y por qué ese:**
ALTER DATABASE DATAFILE '/opt/oracle/product/26ai/dbhomeFree/dbs/undo_l8_01.dbf' AUTOEXTEND ON NEXT 50M MAXSIZE 2G; y ALTER SYSTEM SET undo_retention = 1800;, primero espacio para que la retención sea viable.
- **Verificación (archivo de evidencia con todo OK):**
20261220T173510Z_INC-804_verificar.txt (200 000 filas en 25,5 s, todo OK).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**
undo autoextensible y retención por encima de la consulta más larga; asumo mayor consumo de espacio en UNDO_L8.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
El que más se me parece a fallos reales de aplicación es C04 (actualización perdida): leer, esperar y escribir un valor absoluto no da error ni bloquea, así que pasa desapercibido hasta que cuadras saldos. Ahora usaría UPDATE o control optimista en vez de fiarme del READ COMMITTED por defecto.
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
