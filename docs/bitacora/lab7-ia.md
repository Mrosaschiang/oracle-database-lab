He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E056

## Entrada 1 — INC-606
- **Herramienta:** ChatGPT.
- **Prompt:** Ayuda para solucionar el incidente INC-606, donde el índice aparecía como UNUSABLE.
- **Código recibido:** ALTER INDEX T6.IX_T6_PED_CP REBUILD;
- **Dónde lo usé:** Parte G.
- **Propósito:** Arreglar el índice que no funcionaba correctamente.
- **Qué hace:** Reconstruí el índice para que Oracle pudiera volver a utilizarlo sin tener que crear uno nuevo.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/incidentes/20261206T220729Z_INC-606_verificar.txt.

## Entrada 2 — INC-610
- **Herramienta:** ChatGPT.
- **Prompt:** Ayuda para solucionar el problema del parámetro optimizer_index_cost_adj.
- **Código recibido:** ALTER SYSTEM RESET optimizer_index_cost_adj SCOPE=BOTH;
- **Dónde lo usé:** Parte G.
- **Propósito:** Recuperar la configuración original del optimizador.
- **Qué hace:** Restablecí el parámetro de 4200 a 100 para que Oracle volviera a elegir correctamente los índices.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/incidentes/20261206T220816Z_INC-610_verificar.txt.

## Entrada 3 — INC-611
- **Herramienta:** ChatGPT.
- **Prompt:** Ayuda para corregir la estimación incorrecta de clientes por ciudad y comunidad.
- **Código recibido:**
```
t6 estad CLIENTE
caso C08 solucionar
incidente INC-611 verificar
```
- **Dónde lo usé:** Parte G.
- **Propósito:** Mejorar la estimación de clientes.
- **Qué hace:** Consulté las estadísticas y creé un grupo de columnas para mejorar la estimación. Pasé de 3 a 50 clientes estimados, siendo 60 los reales.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/incidentes/20261206T220905Z_INC-611_verificar.txt.

## Entrada 4 — Diagnóstico C17
- **Herramienta:** ChatGPT.
- **Prompt:** Ayuda para solucionar los errores de validación del caso C17.
- **Código recibido:**
```
caso C17 solucionar
t6 top 10 elapsed t6_cp
t6 plan 53mx77snb43uw
t6 memoria
```
- **Dónde lo usé:** Parte F.
- **Propósito:** Recuperar el cursor de la consulta optimizada.
- **Qué hace:** Volví a ejecutar la consulta para recuperar el cursor y comprobar que utilizaba el índice correcto.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261206T220253Z_C17_solucionar.txt.

## Entrada 5 — Líneas base C17
- **Herramienta:** ChatGPT.
- **Prompt:** Ayuda para registrar las líneas base que faltaban en el C17.
- **Código recibido:**
```
caso C07 provocar
t6 base registrar ANTES 0dbx7196jdajy C17
caso C17 solucionar
t6 base registrar DESPUES 53mx77snb43uw C17
t6 base ver C17
```
- **Dónde lo usé:** Parte F.
- **Propósito:** Comparar el rendimiento de las dos versiones.
- **Qué hace:** Registré nuevas mediciones de ambas consultas para comparar sus tiempos y lecturas. El tiempo pasó de 47,74 ms a 0,38 ms.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261206T220618Z_C17_validar.txt.

## Entrada 6 — Preparación
- **Herramienta:** ChatGPT.
- **Prompt:** Ayuda para preparar el entorno del Laboratorio 7.
- **Código recibido:**
```
bash scripts/ops/backup-estado.sh lab7-inicio
ls -d backups/*_lab7-inicio
source ~/.bashrc
caso --preparar
caso --lista
```
- **Dónde lo usé:** Parte A.
- **Propósito:** Preparar el entorno antes de comenzar los ejercicios.
- **Qué hace:** Realicé una copia de seguridad y preparé el esquema T6 con los datos necesarios para realizar las pruebas.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261206T214344Z_00_preparar.txt.

## Entrada 7 — Primeros casos
- **Herramienta:** ChatGPT.
- **Prompt:** Orientación para continuar con los primeros casos obligatorios.
- **Código recibido:**
```
caso C01
caso C03
caso C04
```
- **Dónde lo usé:** Partes B y C.
- **Propósito:** Realizar los primeros ejercicios del laboratorio.
- **Qué hace:** Ejecuté las fases de cada caso y comprobé los resultados relacionados con las sesiones, los análisis SQL y el uso de memoria.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261206T214614Z_C01_validar.txt.

## Entrada 8 — Planes y estadísticas
- **Herramienta:** ChatGPT.
- **Prompt:** Orientación para continuar con los siguientes casos obligatorios.
- **Código recibido:**
```
caso C07
caso C08
caso C12
caso C13
caso C14
```
- **Dónde lo usé:** Partes D y E.
- **Propósito:** Realizar los ejercicios de optimización.
- **Qué hace:** Ejecuté los casos relacionados con los planes de ejecución, las estadísticas y los índices, comparando los resultados antes y después de cada solución.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261206T215257Z_C12_validar.txt.

## Entrada 9 — Últimos casos
- **Herramienta:** ChatGPT.
- **Prompt:** ignora el 3 y el 4.
- **Código recibido:**
```
caso C17
caso C18
incidente --mios
```
- **Dónde lo usé:** Partes F y G.
- **Propósito:** Terminar los casos obligatorios y conocer mis incidentes.
- **Qué hace:** Ejecuté los dos últimos casos y consulté los tres incidentes correspondientes a mi código de estudiante.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261206T215921Z_C18_validar.txt.

## Entrada 10 — Dependencias
- **Herramienta:** ChatGPT.
- **Prompt:** Ayuda para solucionar el error producido por la ausencia del archivo cabecera.sh.
- **Código recibido:**
```
mkdir -p ~/lab6-entrega
unzip -o "/mnt/c/Users/Mateo/Downloads/P2_Lab6_v1.3_Estudiante.zip" -d ~/lab6-entrega
cp ~/lab6-entrega/repo-kit/scripts/ops/{cabecera,alumno}.sh scripts/ops/
chmod +x scripts/ops/{cabecera,alumno}.sh
bash scripts/ops/alumno.sh
```
- **Dónde lo usé:** Parte H.
- **Propósito:** Recuperar los archivos necesarios para la comprobación final.
- **Qué hace:** Recuperé los scripts originales del ZIP del Lab 6 y configuré mi código E056 para que apareciera correctamente en el entorno.
- **Evidencia de ejecución:** Salida de alumno.sh del 6 de diciembre de 2026 a las 22:11:42 UTC.

## Entrada 11 — Git
- **Herramienta:** ChatGPT.
- **Prompt:** Ayuda para solucionar el fallo de los archivos .ora registrados en Git.
- **Código recibido:**
```
git rm --cached docs/bitacora/lab4/evidencia/config/initFREE_lab4.ora
git rm --cached docs/bitacora/lab4/evidencia/config/initFREE_lab4_memoria.ora
```
- **Dónde lo usé:** Parte H.
- **Propósito:** Corregir el error detectado en la verificación final.
- **Qué hace:** Retiré los dos archivos del seguimiento de Git sin borrarlos de mi ordenador.
- **Evidencia de ejecución:** Salida de git rm --cached y comprobación posterior mediante git ls-files.

## Entrada 12 — Declaración de IA
- **Herramienta:** ChatGPT.
- **Prompt:** vale damelas todas de una
- **Código recibido:** No aplica.
- **Dónde lo usé:** Parte H.
- **Propósito:** Organizar la declaración de uso de inteligencia artificial.
- **Qué hace:** Utilicé ChatGPT para recopilar, organizar y redactar las explicaciones de esta declaración a partir de los comandos ejecutados y los resultados obtenidos.
- **Evidencia de ejecución:** No aplica.
