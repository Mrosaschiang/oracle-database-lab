

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

# Laboratorio 7 · Respuestas · E056

## Parte B · C01 · Más sesiones no es más rendimiento


**1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?**

- 1 sesión: 7,2 llamadas/s y p95 de 151,3 ms.
- 2 sesiones: 12,1 llamadas/s y p95 de 203 ms.
- 8 sesiones: 11,5 llamadas/s y p95 de 1161,4 ms.

Recomendaría utilizar dos sesiones porque conseguí más llamadas por segundo que con ocho sesiones y una latencia considerablemente menor.

**2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?**

El evento que domina es resmgr:cpu quantum, con un 74,7 % de las muestras. Oracle Free dispone de dos CPU y, al tener ocho sesiones activas, muchas tienen que esperar su turno para utilizar la CPU.

**3. Comprueba la ley de Little (N = X · R) con tus tres medidas.**

- 1 sesión: 7,2 × 0,1364 = 0,98.
- 2 sesiones: 12,1 × 0,1638 = 1,98.
- 8 sesiones: 11,5 × 0,6799 = 7,82.

Los resultados coinciden aproximadamente con la concurrencia de cada prueba.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261206T214532Z_C01_entender.txt
- docs/bitacora/lab7/evidencia/casos/20261206T214532Z_C01_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261206T214614Z_C01_validar.txt
- docs/bitacora/lab7/evidencia/casos/20261206T214614Z_C01_observar.txt

## Parte C · C03 · Literales y análisis completos

**1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE.**

Con literales obtuve 5053 análisis completos y un tiempo de 4710 ms. Con variables de enlace obtuve 28 análisis completos y 210 ms. Con CURSOR_SHARING = FORCE obtuve 28 análisis completos y 240 ms. Las variables de enlace fueron la opción más rápida.

**2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?**

FORCE reduce los análisis completos sustituyendo automáticamente los literales, pero no corrige el código de la aplicación y puede afectar a las estimaciones del optimizador. En V$SQL encontré 666 SQL_ID diferentes con la misma FORCE_MATCHING_SIGNATURE. La solución definitiva es utilizar variables de enlace desde la aplicación.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261206T215146Z_C03_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261206T215148Z_C03_observar.txt

## Parte C · C04 · El informe que se desborda a TEMP

**1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?**

Antes de solucionar el problema, el informe escribía y leía 5456 bloques de TEMP, utilizaba ONE PASS y tardaba 6270 ms. Después pasó a utilizar OPTIMAL, con cero bloques de TEMP y un tiempo de 830 ms. El disparador de logon establecía la política MANUAL y limitaba SORT_AREA_SIZE a 1 MB.

**2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?**

El TOP 100 solamente necesita mantener las mejores 100 filas durante la ordenación, mientras que el informe completo procesa un millón de pedidos. El TOP 100 tardó 80 ms y no utilizó TEMP. El informe completo no cabía con la configuración manual, pero sí consiguió hacerlo con la memoria automática.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261206T215157Z_C04_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261206T215200Z_C04_observar.txt

## Parte D · C07 · EXPLAIN PLAN frente al plan real

**1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.**

filter(TO_NUMBER("CODIGO_POSTAL")=:B1)

La aplicación enviaba el código postal como NUMBER, mientras que la columna era VARCHAR2. Oracle convertía automáticamente la columna a número, impidiendo utilizar el índice y provocando un recorrido completo de la tabla.

**2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?**

La V1 realizaba 5227 lecturas por búsqueda y tenía una p95 de 49,5 ms. La V2 realizaba 95 lecturas y tenía una p95 de 0,7 ms. EXPLAIN PLAN no ejecuta realmente la consulta y no reflejó el tipo de la variable enviada por la aplicación.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261206T215248Z_C07_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261206T215249Z_C07_validar.txt

## Parte D · C08 · E-Rows frente a A-Rows

**1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?**

Antes tenía una estimación de 3 clientes frente a 56 reales. Después de crear el grupo de columnas, la estimación aumentó a 50 frente a los mismos 56 clientes. La primera diferencia importante aparecía en la línea 3 del plan, TABLE ACCESS BY INDEX ROWID BATCHED sobre CLIENTE.

**2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?**

Oracle consideraba que CIUDAD y COMUNIDAD eran independientes, cuando realmente cada ciudad pertenece a una comunidad. Al multiplicar ambas selectividades obtenía una estimación demasiado pequeña. Las estadísticas extendidas permitieron reconocer esa relación.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261206T215252Z_C08_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261206T215253Z_C08_validar.txt

## Parte E · C12 · Estadísticas obsoletas

**1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.**

Las estadísticas indicaban 100 filas en CARRITO, cuando realmente existían 200100. Antes de actualizar las estadísticas, Oracle utilizaba NESTED LOOPS y realizaba 212222 lecturas lógicas. Después de actualizarlas pasó a utilizar HASH JOIN y solamente realizó 5923 lecturas lógicas.

**2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?**

La tarea automática se ejecuta durante las ventanas de mantenimiento. Si la carga de datos termina después de la recogida de estadísticas, estas permanecen desactualizadas hasta la siguiente recogida. El propio proceso de carga debería ejecutar DBMS_STATS.GATHER_TABLE_STATS cuando termine de insertar los datos.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261206T215255Z_C12_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261206T215257Z_C12_validar.txt
- docs/bitacora/lab7/evidencia/casos/20261206T215257Z_C12_observar.txt

## Parte E · C13 · El ciclo de estadísticas con red

**1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.**

- Pendientes: desactivé PUBLISH, recogí las estadísticas y las comprobé en DBA_TAB_PENDING_STATS.
- Probar: activé optimizer_use_pending_statistics únicamente en mi sesión y consulté PLAN_TABLE. La estimación pasó de 250000 a 185277, coincidiendo con las filas reales.
- Publicar: utilicé PUBLISH_PENDING_STATS y comprobé DBA_TAB_STATISTICS y DBA_TAB_COL_STATISTICS.
- Restaurar: consulté DBA_TAB_STATS_HISTORY y utilicé RESTORE_TABLE_STATS. Comprobé en DBA_TAB_COL_STATISTICS que el histograma había desaparecido.
- Bloquear: utilicé LOCK_TABLE_STATS y comprobé STATTYPE_LOCKED en DBA_TAB_STATISTICS.

Finalmente desbloqueé las estadísticas y devolví la tabla PEDIDO a su estado inicial.

**2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?**

Obtuve ORA-20005: object statistics are locked. Este error aparece porque las estadísticas estaban bloqueadas. Si realmente necesitara recogerlas, podría utilizar DBMS_STATS.GATHER_TABLE_STATS con force => TRUE o desbloquearlas previamente.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261206T215306Z_C13_solucionar.txt
- docs/bitacora/lab7/evidencia/casos/20261206T215307Z_C13_validar.txt
- docs/bitacora/lab7/evidencia/casos/20261206T215310Z_C13_observar.txt

## Parte E · C14 · El índice invisible

**1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?**

Antes de crear el índice tenía 5265 lecturas lógicas por apertura y después conseguí reducirlas a 118. Creé el índice IX_T6_C14_PEND como INVISIBLE y activé optimizer_use_invisible_indexes = TRUE solamente en mi sesión. Después de comprobar la mejora, hice visible el índice para todas las sesiones.

**2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?**

- Sin mantener el índice: 9007 KB.
- Índice INVISIBLE: 10407 KB.
- Índice VISIBLE: 10402 KB.

Los resultados demuestran que un índice invisible sigue siendo actualizado durante las operaciones DML. Aunque el optimizador no lo utilice normalmente, su coste de mantenimiento es prácticamente igual al de un índice visible.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261206T215316Z_C14_validar.txt
- docs/bitacora/lab7/evidencia/casos/20261206T215319Z_C14_observar.txt

## Parte F · C17 · INC-604 con AWR, ASH y ADDM

**1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.**

El SLI era la latencia p95 de las búsquedas por código postal y el SLO establecía que debía ser inferior a 20 ms. Antes de solucionar el problema obtuve 81,1 ms y después conseguí 0,48 ms. Para analizar la carga inicial utilicé las instantáneas AWR 7 y 8. En la repetición de la validación conseguí 33946 búsquedas frente a las 4093 iniciales.

**2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?**

ASH mostró que la consulta 0dbx7196jdajy consumía CPU y presentaba esperas relacionadas con el gestor de recursos. AWR mostró que esta consulta realizó 4040 ejecuciones y 5268 lecturas por ejecución durante el intervalo inicial. ADDM identificó las consultas más costosas y la limitación de CPU, que representaba un 23,12 % de la actividad.

Estas herramientas permitieron localizar y cuantificar el problema, pero no determinar directamente el error en el tipo de dato. El único cambio funcional fue utilizar la versión V2, que recibe VARCHAR2 en lugar de NUMBER, evitando convertir la columna CODIGO_POSTAL y recuperando el uso del índice. Las lecturas medidas mediante AWR bajaron de 5268 a 104.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261206T215654Z_C17_entender.txt
- docs/bitacora/lab7/evidencia/casos/20261206T215656Z_C17_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261206T220253Z_C17_solucionar.txt
- docs/bitacora/lab7/evidencia/casos/20261206T220618Z_C17_validar.txt

## Parte F · C18 · SQL Plan Management

**1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.**

- Lunes: PLAN_HASH_VALUE 1767728868 y 219 lecturas por ejecución.
- Martes: PLAN_HASH_VALUE 2571571058 y 5279 lecturas por ejecución.
- Con la línea base: PLAN_HASH_VALUE 1767728868 y 301 lecturas por ejecución.

Mediante SQL Plan Management recuperé el plan original sin tener que modificar las estadísticas del martes.

**2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?**

Oracle comparó el plan nuevo con el plan aceptado y decidió mantener el nuevo como no aceptado porque no superaba el criterio de mejora. SPM permitió proteger el plan que ya había demostrado funcionar correctamente.

Queda pendiente corregir las preferencias de recogida de estadísticas de PEDIDO para conservar el histograma de ESTADO. De esta manera, se evitaría que Oracle volviera a estimar incorrectamente la cantidad de pedidos pendientes.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261206T215917Z_C18_entender.txt
- docs/bitacora/lab7/evidencia/casos/20261206T215921Z_C18_validar.txt
- docs/bitacora/lab7/evidencia/casos/20261206T215922Z_C18_observar.txt

## Parte G · Incidente 1 · INC-606

- **Síntoma (con números):** La búsqueda por código postal había dejado de utilizar el índice y realizaba 5310 lecturas por búsqueda. Después de solucionar el incidente conseguí reducirlas a 95.

- **Playbook y pasos seguidos (herramientas y vistas):** Seguí PB-2 y RB-3. Ejecuté t6 indices PEDIDO para consultar el estado de los índices mediante la información de DBA_INDEXES. Comprobé que IX_T6_PED_CP aparecía como UNUSABLE.

- **Causa raíz:** El índice IX_T6_PED_CP estaba inutilizable, aunque seguía siendo visible. Por este motivo Oracle no podía utilizarlo para acceder a los pedidos mediante el código postal.

- **Arreglo aplicado (órdenes exactas) y por qué ese:**

ALTER SESSION SET CONTAINER = FREEPDB1;

ALTER INDEX T6.IX_T6_PED_CP REBUILD;

Después ejecuté caso C17 solucionar e incidente INC-606 verificar. Elegí reconstruir el índice porque ya existía y no era necesario crear uno nuevo.

- **Verificación (archivo de evidencia con todo OK):** El índice volvió a aparecer como VALID y VISIBLE. La aplicación volvió a utilizarlo y las lecturas disminuyeron de 5310 a 95.

docs/bitacora/lab7/evidencia/incidentes/20261206T220729Z_INC-606_verificar.txt

- **Prevención (qué evitaría que se repita):** Revisar el estado de los índices después de las operaciones de mantenimiento o cargas de datos. También comprobar periódicamente los planes de ejecución de las consultas importantes.

## Parte G · Incidente 2 · INC-610

- **Síntoma (con números):** Varias consultas cambiaron de plan de ejecución al mismo tiempo. El parámetro optimizer_index_cost_adj tenía un valor de 4200, cuando su valor por defecto es 100. La búsqueda por código postal dejó de utilizar su índice.

- **Playbook y pasos seguidos (herramientas y vistas):** Seguí PB-3 y RB-1. Comprobé el parámetro mediante SHOW PARAMETER optimizer_index_cost_adj dentro de FREEPDB1. Después consulté el plan mediante caso C17 solucionar.

- **Causa raíz:** Una modificación incorrecta del parámetro optimizer_index_cost_adj hacía que el optimizador considerara demasiado costoso utilizar los índices, favoreciendo los recorridos completos de las tablas.

- **Arreglo aplicado (órdenes exactas) y por qué ese:**

ALTER SESSION SET CONTAINER = FREEPDB1;

ALTER SYSTEM RESET optimizer_index_cost_adj SCOPE=BOTH;

SHOW PARAMETER optimizer_index_cost_adj;

Utilicé RESET con SCOPE=BOTH para eliminar el valor modificado de la configuración activa y persistente. No era suficiente cambiarlo únicamente en mi sesión.

- **Verificación (archivo de evidencia con todo OK):** El parámetro volvió a tener un valor de 100, se eliminó el valor almacenado en el SPFILE de la PDB y la búsqueda volvió a utilizar IX_T6_PED_CP.

docs/bitacora/lab7/evidencia/incidentes/20261206T220816Z_INC-610_verificar.txt

- **Prevención (qué evitaría que se repita):** Registrar los valores originales de los parámetros antes de modificarlos, realizar pruebas de rendimiento y evitar cambios generales en la configuración sin comprobar previamente su impacto.

## Parte G · Incidente 3 · INC-611

- **Síntoma (con números):** Oracle estimaba solamente 3 clientes para Ciudad1268 y COM11, cuando realmente existían 60. Después de solucionar el problema conseguí una estimación de 50 clientes.

- **Playbook y pasos seguidos (herramientas y vistas):** Seguí PB-2 y RB-2. Ejecuté t6 estad CLIENTE para consultar las estadísticas de la tabla, las columnas y las extensiones. Comprobé que no existía el grupo de columnas CIUDAD y COMUNIDAD.

- **Causa raíz:** El optimizador consideraba independientes las columnas CIUDAD y COMUNIDAD. Al no disponer de estadísticas extendidas para ambas columnas, calculaba una estimación inferior a la cantidad real de clientes.

- **Arreglo aplicado (órdenes exactas) y por qué ese:**

Ejecuté caso C08 solucionar, que realizó las siguientes operaciones:

SELECT DBMS_STATS.CREATE_EXTENDED_STATS('T6', 'CLIENTE', '(CIUDAD, COMUNIDAD)') FROM dual;

EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'CLIENTE', method_opt => 'FOR ALL COLUMNS SIZE 1 FOR COLUMNS SIZE 1 (CIUDAD, COMUNIDAD)', no_invalidate => FALSE);

Elegí crear estadísticas extendidas porque el problema estaba en la relación entre las columnas y no en la falta de índices.

- **Verificación (archivo de evidencia con todo OK):** La estimación pasó de 3 a 50 clientes frente a los 60 reales. También se confirmó que existía la extensión CIUDAD y COMUNIDAD con sus estadísticas correspondientes.

docs/bitacora/lab7/evidencia/incidentes/20261206T220905Z_INC-611_verificar.txt

- **Prevención (qué evitaría que se repita):** Mantener las estadísticas extendidas de las columnas relacionadas, comprobar que no se eliminen durante las operaciones de mantenimiento y revisar periódicamente las diferencias entre E-Rows y A-Rows.

## Parte H · Reflexión

**1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.**

Considero que el cambio del tipo de dato utilizado en la búsqueda por código postal fue una de las mejores soluciones del laboratorio. Solamente fue necesario utilizar VARCHAR2 en lugar de NUMBER. Con este cambio conseguí reducir la latencia de 81,1 ms a 0,48 ms y las lecturas de 5268 a 104 por ejecución, medidas mediante AWR. No fue necesario crear nuevos índices, aumentar la memoria ni realizar cambios generales en la configuración de Oracle.

**2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).**

No realicé ningún caso adicional no evaluable, ya que me centré en completar los diez casos obligatorios y resolver los tres incidentes personalizados.


