# Cierre de la entrega de software por PMV

**Fecha de cierre documental:** 26 de noviembre de 2026 (America/Lima)  
**Decisión de alcance:** la entrega académica de software de Alerta Satipo concluye con PMV1 y PMV2 implementados, documentados y verificados mediante suites automatizadas. PMV3 no forma parte de la entrega culminada: se conserva como backlog futuro y no se presenta como funcionalidad implementada.

## Evidencia de cierre ejecutada

La verificación local de esta versión produjo los siguientes resultados:

| Suite | Comando ejecutado | Resultado |
| --- | --- | --- |
| Núcleo, API, datos y PMV1 | `npm test` | 49 pruebas aprobadas; 0 fallos. |
| Datos, scripts y validaciones Python | `npm run test:python` | 49 pruebas aprobadas; 0 fallos. |
| Aplicación Flutter, PMV1 y PMV2 | `flutter test` desde `mobile/` | 18 pruebas aprobadas; 0 fallos. |

Las 116 pruebas corresponden a suites de software. No se interpretan como 116 ensayos de campo ni como validación de incendios reales.

## Estado final de los incrementos

| Incremento | Resultado de cierre | Alcance acreditado | Límite que se conserva explícitamente |
| --- | --- | --- | --- |
| PMV1 | Culminado para el alcance de software. | Ingreso de cinco variables, clasificación local Normal/Advertencia/Emergencia, persistencia controlada, evaluación reproducible y paridad entre implementaciones. | Datos sintéticos; no acredita desempeño forestal, sensores calibrados ni una detección de incendio real. |
| PMV2 | Culminado para el alcance de software. | Estado, historial, alertas generales, filtros, sesión local, control de acceso y visualización móvil de los tres niveles. | No acredita BLE físico, LED, buzzer, notificaciones de fondo ni comunicación con ESP32-S3. |
| PMV3 | Excluido del alcance de cierre. | Se conserva como catálogo y backlog de evolución. | Las HU01, HU02, HU03, HU12, HU14, HU16, HU17 y HU18 no cuentan con implementación y aceptación integral que permita declararlas culminadas. |

## Declaración de culminación

El proyecto queda **culminado como entrega de software PMV1-PMV2**. La documentación, el modelo triclase, las aplicaciones web y móvil, la persistencia local/remota y las pruebas automatizadas conforman el artefacto entregable.

Las integraciones físicas y el backlog PMV3 no se ocultan ni se reinterpretan como terminados. Constituyen posibles trabajos posteriores; no invalidan el cierre de la entrega de software, pero tampoco deben usarse para afirmar validación de campo o cobertura funcional inexistente.

## Documentos relacionados

- [Herramientas por PMV](HERRAMIENTAS_POR_PMV.md)
- [Trazabilidad de historias y pruebas PMV1-PMV2](TRAZABILIDAD_HU_PMV1_PMV2.md)
- [Pruebas detalladas de PMV1 y PMV2 con ML](PRUEBAS_DETALLADAS_PMV1_PMV2_ML.md)
- [Limitaciones y mitigaciones](LIMITACIONES_Y_MITIGACIONES.md)

## Matriz completa de cierre por PMV

### PMV1 — adquisición, clasificación y persistencia local

**Propósito del incremento.** PMV1 recibe cinco variables ambientales —temperatura, humedad, humo, gas y partículas PM2.5—, valida el registro y ejecuta el modelo `pmv1-synthetic-tree-v2`. El resultado se conserva con su fuente y fecha, y emite una alerta de software solo para Advertencia o Emergencia.

**Dónde se muestra.**

1. En el panel web de administrador: abrir `/web/` e ingresar a **PMV1 · Lectura local**. Allí se muestran el selector de escenario, las cinco variables, el nivel calculado, el historial local, la importación JSON y el estado de sincronización.
2. En la aplicación Flutter: con un rol autorizado, abrir **Dispositivo** para crear o importar lecturas simuladas y luego **Estado** para ver la última clasificación con fecha, fuente y cinco variables.
3. En el informe técnico del panel: abrir **Informe y API**; la vista presenta la trazabilidad de requisitos, evidencia y archivos del modelo.

| HU y resultado | Implementación verificable | Cómo se demuestra | Prueba actual |
| --- | --- | --- | --- |
| HU04-HU05 — cinco variables válidas | `backend/domain/pmv1.mjs`, `mobile/lib/domain/measurement.dart` y validadores compartidos. | Se ingresa una lectura simulada completa; la interfaz lista temperatura, humedad, humo, gas, partículas, fecha y fuente. | `npm test` valida rangos, campos obligatorios y rechazo de duplicados. |
| HU06 — procesamiento y conservación local | `mobile/lib/application/mobile_service.dart`, SQLite y cola local. | Desconectar la red después de cargar la pantalla, generar una lectura y revisar el historial local al reabrir. | `flutter test` verifica transacción, reintento, rollback y reapertura. |
| HU07 — clasificación conjunta | Modelo versionado en `colab/pmv1/`, `backend/domain/pmv1.mjs` y `mobile/assets/pmv1-model.json`. | En PMV1 o Dispositivo seleccionar Normal, Advertencia o Emergencia; la etiqueta se calcula desde las cinco entradas. | 3 000 casos reservados reproducen matriz, errores y paridad web/backend. |
| HU08 — nivel visible | `mobile/lib/ui/app.dart` y la vista web `frontend/web/js/pmv1.js`. | Mostrar las tres salidas con etiqueta y color; indicar siempre que la fuente es simulada. | Las pruebas Flutter verifican Normal, Advertencia y Emergencia. |
| HU15 — persistencia y alerta de software | Migración `database/supabase/migrations/202610260001_pmv1.sql` y función `pmv1_store`. | Crear una Advertencia o Emergencia, sincronizar si hay sesión autorizada y comprobar historial/predicción/alerta. | `npm test` verifica transacción, RLS, unicidad y persistencia. |

**Resultado del modelo.** La evaluación reservada del modelo triclase contiene 3 000 casos sintéticos: accuracy 0.92767, F1 macro 0.92827, 45 falsas alarmas entre 990 casos Normal y 61 emergencias omitidas entre 966 casos Emergencia. Estas cifras acreditan reproducibilidad de software; no diagnostican un incendio real ni desempeño forestal en Satipo.

**Cierre PMV1.** La funcionalidad de software está culminada y demostrable en web y móvil. La conexión de sensores, calibración, ESP32-S3 y exportación real de Edge Impulse quedan fuera del alcance de esta entrega.

### PMV2 — estado, alertas y consulta comunitaria

**Propósito del incremento.** PMV2 comunica al poblador los resultados del PMV1 sin convertirlos en una afirmación de incendio. Presenta estado actual, alertas y el historial disponible, con controles de acceso y diferenciación clara de fuente local o remota.

**Dónde se muestra.**

1. En Flutter, pestaña **Estado**: nivel Normal, Advertencia o Emergencia; color; fecha; procedencia y cinco variables de la última lectura.
2. En Flutter, pestaña **Alertas**: selector **Alertas generales** para el feed autorizado, **Tus alertas** para datos locales y filtro por nivel. Las lecturas Normal no generan tarjeta de alerta.
3. En Flutter, pestaña **Historial**: lecturas conservadas localmente, con orden, origen y resultado del modelo.
4. En Supabase, la función `resident_pmv1_feed` entrega únicamente el feed comunitario autorizado y no expone números de nodo ni datos administrativos al poblador.

| HU y resultado | Implementación verificable | Cómo se demuestra | Prueba actual |
| --- | --- | --- | --- |
| HU11 — alertas comunitarias | `mobile/lib/adapters/cloud_records.dart`, `mobile/lib/ui/app.dart` y RPC `resident_pmv1_feed`. | Iniciar como poblador, abrir Alertas generales, filtrar Emergencia y comprobar que Normal no se liste como alerta. | Flutter valida filtro y lista vacía; ensayo de roles registra poblador HTTP 200, administrador HTTP 403 y sin sesión HTTP 401. |
| HU13 — estado actual | `mobile/lib/ui/app.dart` y modelo local. | Crear una lectura más reciente y volver a Estado; se muestra el nivel, color, fecha, fuente y cinco variables. | Flutter valida los tres niveles y la actualización al reanudar. |
| Sesión y consulta local/remota | `mobile/lib/adapters/local_database.dart` y `mobile/lib/adapters/cloud_records.dart`. | Cerrar y abrir la app para comprobar restauración local; conectarse para consultar el feed general autorizado. | `flutter test` verifica sesión, permisos, expiración y restauración sin red. |

**Cierre PMV2.** La aplicación de pobladores queda culminada para visualización, consulta y almacenamiento de software. El buzzer y los LED externos, BLE físico, notificaciones en segundo plano y comunicación real con ESP32-S3 no se reclasifican como terminados.

### PMV3 — catálogo de evolución y decisión de no entrega

**Propósito previsto.** El catálogo de requisitos asocia PMV3 con registro, inicio de sesión, acceso por rol, comunicación a largo alcance, historial, modo offline, exportación y evaluación de desempeño. Estos elementos están documentados en `frontend/src/adapters/out/report-catalog.json` y se muestran en **Informe y API** del panel web como trazabilidad de planificación.

**Dónde se muestra.** PMV3 se muestra únicamente como catálogo de alcance en **Informe y API** y en `report-catalog.json`; no existe una pantalla de PMV3 entregada al usuario como incremento cerrado.

| HU PMV3 | Estado real al cierre | Evidencia existente | Decisión de cierre |
| --- | --- | --- | --- |
| HU01 — registro de usuario | Pendiente. | Catálogo y caso de uso de navegador; no hay alta pública aprobada. | No se declara culminada. |
| HU02-HU03 — inicio y acceso por rol | Parcial. | Autenticación, autorización y cierre para las cuentas existentes. | No se declara culminada como recorrido final de usuarios. |
| HU12 — comunicación a largo alcance | Adaptada. | Transporte HTTP y cola de confirmación; no hay receptor físico LoRaWAN/BLE. | No se declara culminada. |
| HU14-HU16 — historial y consulta offline | Parcial. | SQLite local y pruebas de persistencia. | No se declara culminada como funcionalidad PMV3 independiente. |
| HU17 — exportación | Parcial. | Exportación JSON en los flujos existentes. | No se declara culminada como HU independiente. |
| HU18 — evaluación de desempeño | Parcial. | Métricas del modelo y 1 011 registros históricos. | No se declara culminada; no hay evaluación de campo. |

**Cierre PMV3.** PMV3 no es una omisión documental: se cerró formalmente como **fuera del alcance de la entrega actual**. Esta decisión evita convertir funcionalidades parciales, de soporte o planificadas en evidencias de una entrega inexistente. Si se abre una nueva etapa, debe comenzar con historias aprobadas, criterios de aceptación, pruebas y evidencias propias.

## Guion de demostración final

1. Ejecutar `npm test`, `npm run test:python`, `npm run test:browser` y `flutter test` desde `mobile/`; mostrar únicamente los resúmenes sin exponer secretos.
2. Abrir el panel web, ingresar como administrador autorizado y mostrar **PMV1 · Lectura local**: una lectura, las cinco variables, el nivel y el historial.
3. Abrir la app Flutter como poblador y mostrar **Estado**, **Alertas generales**, filtro de Emergencia y **Historial**. Identificar cada lectura como simulación o fuente remota, según corresponda.
4. Mostrar en **Informe y API** la trazabilidad de PMV1, PMV2 y el catálogo PMV3. Explicar que PMV3 fue excluido del alcance de la entrega, no declarado completo.
5. Cerrar con la matriz de pruebas y esta declaración: la entrega culmina como software PMV1-PMV2; no confirma incendios reales ni sustituye pruebas físicas futuras.
