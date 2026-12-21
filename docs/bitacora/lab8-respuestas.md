# Laboratorio 8 · Respuestas · E056

## Parte B · C01 · La sesión bloqueadora

1. ¿Quién bloqueaba, en qué estado y cuántos segundos llevaba así?

Bloqueaba la sesión 65, usuario U8 (pantalla-ana), en estado INACTIVE desde hacía 15 segundos. Esperaban 3 sesiones con el evento enq: TX - row lock contention.

Evidencia: 20261221T202815Z_C01_diagnosticar.txt

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base?

El aislamiento no libera bloqueos. Reiniciar corta a todos los usuarios y no corrige la causa. MAX_IDLE_BLOCKER_TIME termina las sesiones inactivas que bloquean a otras. El valor configurado fue de 5 minutos.

Evidencia: 20261221T202819Z_C01_validar.txt

## Parte B · C02 · El interbloqueo (ORA-00060)

1. Grafo del interbloqueo:

```text
TX-00030008-00000281-CE1992F3-00000000  31 175 X 14545 100 64 X 33008
TX-00020012-000005C2-CE1992F3-00000000  100 64 X 33008 31 175 X 14545
```

La sesión 175 retenía un recurso en modo X que necesitaba la sesión 64, mientras que esta retenía el recurso solicitado por la sesión 175.

Evidencia: 20261221T202827Z_C02_diagnosticar.txt

2. ¿Qué deshizo Oracle?

Oracle deshace únicamente la sentencia que recibe ORA-00060, no toda la transacción. Mantener un orden fijo de bloqueo evita que las sesiones formen un ciclo de dependencias.

## Parte B · C03 · La clave ajena sin índice

1. Evento y petición del DELETE.

- Evento: enq: TX - row lock contention.
- REQUEST: S(4).
- ROW_WAIT_OBJ#: MOVIMIENTO.

Evidencia: 20261221T202844Z_C03_diagnosticar.txt

2. Tiempo antes y después.

- Antes: al menos 4 segundos, todavía esperando.
- Después: 0,00 segundos.

ONLINE permite continuar realizando operaciones DML mientras se construye el índice.

Evidencias:
- 20261221T202843Z_C03_entender.txt
- 20261221T202855Z_C03_validar.txt

## Parte B · C04 · La actualización perdida

1. Saldo esperado y obtenido.

- Saldo esperado: 1300.
- Saldo obtenido: 1100.

Las tres sesiones leen 1000 y cada una escribe 1100, sobrescribiendo los ingresos anteriores.

Evidencia: 20261221T202859Z_C04_entender.txt

2. Comparación de soluciones.

- FOR UPDATE: protege la lectura, pero genera esperas.
- UPDATE atómico: realiza la suma directamente en la base.
- Control optimista: utiliza versiones y requiere reintentos ante conflictos.

## Parte B · C09 · ORA-00054 y la cola de pagos

1. Sesión bloqueadora.

- SID: 177.
- MODULE: L8-C09.
- ACTION: cobros.
- LOCKED_MODE: RX(3).
- DDL_LOCK_TIMEOUT: 0 segundos.

Evidencia: 20261221T202911Z_C09_diagnosticar.txt

2. Resultado de SKIP LOCKED.

El segundo cobrador obtuvo los pagos 3, 4, 5 y 6. El ALTER TABLE esperó 5,09 segundos.

NOWAIT falla inmediatamente, WAIT n espera un tiempo determinado y SKIP LOCKED omite las filas bloqueadas.

En Oracle 26ai, el timeout observado produce ORA-00054 y ORA-40097.

Evidencia: 20261221T202919Z_C09_solucionar.txt

## Parte B · C13 · SAVEPOINT y LOCK TABLE

1. Saldos antes y después.

| Cuenta | Antes | Después |
|--------|-------|---------|
| 501 | 1000 | 900 |
| 502 | 1000 | 1100 |
| 503 | 0 | 0 |

ROLLBACK TO SAVEPOINT deshace los cambios posteriores al punto de guardado y conserva los anteriores. La transacción sigue abierta hasta COMMIT o ROLLBACK completo.

Evidencias:
- 20261221T202740Z_C13_entender.txt
- 20261221T202756Z_C13_validar.txt

2. Bloqueos.

S2 seguía esperando a que terminara la transacción de S1, mientras que S3 pudo obtener la fila liberada. El modo TM era RX(3), incompatible con SHARE, pero compatible con ROW SHARE.

Evidencia: 20261221T202755Z_C13_diagnosticar.txt

## Parte B · C14 · Lectura consistente del cuadre

1. Diferencias obtenidas.

| Nivel | Diferencia |
|-------|------------|
| READ COMMITTED | 500 |
| SERIALIZABLE | 0 |
| READ ONLY | 0 |

READ COMMITTED garantiza la consistencia de cada sentencia, mientras que SERIALIZABLE y READ ONLY mantienen una misma visión durante la transacción.

Evidencias:
- 20261221T202923Z_C14_entender.txt
- 20261221T202928Z_C14_diagnosticar.txt
- 20261221T202931Z_C14_validar.txt

2. Error de escritura.

El UPDATE produjo ORA-01456. Una transacción de lectura demasiado larga puede necesitar versiones antiguas que ya no están disponibles en el undo, provocando ORA-01555.

Evidencia: 20261221T202928Z_C14_diagnosticar.txt

## Parte C · C05 · ORA-01555

1. Resultados.

- Tamaño del undo: 10 MB.
- AUTOEXTENSIBLE: NO.
- UNDO_RETENTION: 900 segundos.
- Tiempo hasta el fallo: 20,20 segundos.
- MAXQUERYLEN: 0.
- SSOLDERRCNT: 1.
- Retención ajustada: 34 segundos.

Tras el arreglo, el informe leyó correctamente las 200000 filas.

Evidencias:
- 20261221T203113Z_C05_entender.txt
- 20261221T203114Z_C05_diagnosticar.txt
- 20261221T203137Z_C05_validar.txt

2. Causa del error.

El error lo recibe el lector cuando necesita undo que ya ha sido reutilizado. RETENTION GUARANTEE protege ese undo, pero puede provocar ORA-30036 en las transacciones que necesitan escribir.

## Parte C · C06 · ORA-30036

1. Espacio necesario.

- USED_UBLK: 5651 bloques.
- Tamaño del bloque: 8192 bytes.
- Undo utilizado: 44,1 MB.
- Tamaño inicial: 10 MB.

Evidencias:
- 20261221T203142Z_C06_diagnosticar.txt
- 20261221T203148Z_C06_validar.txt

2. Atomicidad.

Dividir la carga en lotes con COMMIT elimina la atomicidad del conjunto. Si ocurre un fallo intermedio, los lotes anteriores permanecen confirmados. Solo sería aceptable cuando la aplicación admita cargas parciales y su reanudación.

## Parte C · C12 · Recuperación de la instancia

1. Valores después de la caída.

- Cuenta 1: 1111.
- Cuenta 2: 1000.

La primera modificación sobrevivió porque había sido confirmada. La segunda se deshizo al no tener COMMIT.

El verificador confirmó: Completed crash recovery.

Añadir aquí las líneas literales del alert log de C12_solucionar.

Evidencias:
- 20261221T203222Z_C12_solucionar.txt
- 20261221T203222Z_C12_validar.txt

2. Recuperación.

El roll forward utiliza el redo para reaplicar los cambios y el rollback utiliza el undo para deshacer las transacciones no confirmadas. No fue necesario restaurar una copia porque los archivos de la base seguían disponibles.

## Parte C · C15 · Flashback, undo temporal y cambio de undo

1. Recuperación de movimientos.

- SCN: 9359286.
- Filas antes del borrado: 20.
- Filas después del borrado: 0.
- Filas recuperadas: 20.
- UNDO_RETENTION: 900 segundos.

Las filas podían recuperarse mientras el undo correspondiente al SCN siguiera disponible.

Evidencias:
- 20261221T203228Z_C15_diagnosticar.txt
- 20261221T203230Z_C15_validar.txt

2. Undo temporal.

| TEMP_UNDO_ENABLED | Redo generado |
|-------------------|---------------|
| FALSE | 124708 bytes |
| TRUE | 280 bytes |

UNDOTBS1 tenía 10 segmentos OFFLINE y UNDO_L8B tenía 10 segmentos ONLINE.

Evidencia: 20261221T203228Z_C15_diagnosticar.txt

## Parte D · Incidente 1 · INC-806

- Síntoma: cuenta 456, saldo inicial 1000 y saldo obtenido 1100 en lugar de 1300.
- Diagnóstico: consulta de DBA_SOURCE sobre U8.INGRESAR.
- Causa raíz: actualización perdida por utilizar un saldo leído previamente.
- Arreglo: modificación del procedimiento mediante UPDATE atómico.
- Verificación: saldo final de 1300 y dos comprobaciones OK.
- Prevención: pruebas concurrentes y actualizaciones atómicas. Añadir el coste que aceptaría.

Evidencia: docs/bitacora/lab8/evidencia/incidentes/20261221T203434Z_INC-806_verificar.txt

## Parte D · Incidente 2 · INC-805

- Síntoma: ORA-30036 durante una carga de 200000 movimientos.
- Diagnóstico: t8 undo, t8 transacciones y t8 alert 30 ORA-30036.
- Causa raíz: UNDO_L8 tenía 10 MB y no podía crecer.
- Arreglo: caso8 C06 solucionar, ampliando a 200 MB y activando AUTOEXTEND ON NEXT 50M MAXSIZE 2G.
- Verificación: carga correcta y tres comprobaciones OK.
- Prevención: monitorizar USED_UBLK, NOSPACEERRCNT y el espacio disponible. Añadir el coste que aceptaría.

Evidencia: docs/bitacora/lab8/evidencia/incidentes/20261221T203449Z_INC-805_verificar.txt

## Parte E · Reflexión

1. Añadir mi experiencia personal con uno de los casos realizados y qué haría diferente.

2. Casos opcionales: no realizados.