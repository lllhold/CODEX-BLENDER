# AGENTS.md — Blender Spatial AI

## Alcance y seguridad

Estas reglas aplican a todo el proyecto. El código es una herramienta; el objetivo es el resultado espacial o visual verificable.

- Comenzar cada ejercicio desde cero y conservar los archivos originales.
- No borrar, sobrescribir ni guardar archivos `.blend` salvo autorización explícita.
- No reutilizar objetos, escenas o espirales existentes sin autorización.
- Revisar la escena activa, objetos, modificadores, grupos de Geometry Nodes, drivers, handlers y scripts antes de modificar.
- Ejecutar cambios solo dentro del alcance solicitado y registrar errores, correcciones y evidencia.

## Geometry Nodes

Organizar siempre el árbol de izquierda a derecha: `controles → generación → operaciones → salidas`.
Usar Frames, etiquetas claras, alineación y Reroutes cuando mejoren la lectura. No considerar terminado un árbol que no sea legible y verificable.

## Ciclo obligatorio por ejercicio

1. Consultar aprendizajes previos y detectar técnicas reutilizables.
2. Inspeccionar la escena y contrastarla con el objetivo.
3. Ejecutar el ejercicio en una copia o contexto controlado.
4. Verificar escena, objetos, modificadores, grupo GN, conexiones, geometría visible y resultado visual.
5. Registrar resultado, errores, causa, corrección, evidencias y conocimiento transferible.
6. Actualizar `LEARNING_LOG_BLENDER.md`, `LEARNING_LOOP_BLENDER.md`, `indice_aprendizaje_blender.html` y `STATE.md` si cambia el estado.
7. Generar informe final y preguntar si se puede avanzar al siguiente ejercicio.

## Estados

- `PASS`: resultado comprobado y reproducible.
- `PARTIAL`: funciona con limitaciones documentadas.
- `FAIL`: resultado incorrecto tras las comprobaciones.
- `BLOCKED`: impedimento técnico, de permisos o de entrada demostrado tras reintentar la inspección.
- `PROPUESTA` y `PENDIENTE`: estados de trabajo no verificados.

Nunca declarar `PASS` sin comprobar realmente la escena, nodos y resultado. Nunca declarar `BLOCKED` sin volver a comprobar Blender, MCP si está disponible, escena, objetos, modificadores y permisos.

## Comprobación mínima

Confirmar, cuando aplique, la existencia de `Cube` y `Empty_Z_Controller`, el modificador GN en el objeto correcto, el grupo enlazado, las conexiones esperadas y una salida de geometría visible. Si se cambia un control, comprobar que cambia la geometría evaluada y restaurar el estado original.

## Informe

Indicar siempre cambios, protocolo ejecutado, estado `PASS`/`PARTIAL`/`FAIL`/`BLOCKED`, evidencia y problemas pendientes.

## Raíz oficial del proyecto Blender Spatial AI

`C:\Users\IMAGENA3\Desktop\CODEX BLENDER`

La antigua subcarpeta `Blender` no es una ruta operativa. La infraestructura y `templates/` viven en esta raíz.
