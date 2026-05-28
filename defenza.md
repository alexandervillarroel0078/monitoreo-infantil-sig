=====================================
DATOS Y MODELO ESPACIAL
=====================================

1) ¿Qué entidades geoespaciales existen y qué atributos críticos tienen?
- nino_posicion (POINT): id, nino_id, timestamp, precision_m, geom.
- area_segura (POLYGON): id, nino_id, nombre, buffer_m, geom.
- unidad_educativa (POLYGON o POINT): id, nombre, direccion, geom.
- historial_alertas (POINT): id, nino_id, area_id, tipo_alerta, timestamp, geom.

2) ¿Cómo está normalizada la base de datos espacial?
- usuario (1) — (N) nino
- nino (1) — (1) area_segura activa
- nino (1) — (N) nino_posicion
- area_segura (1) — (N) historial_alertas
- unidades educativas independientes (tabla catálogos)

3) ¿Qué geometrías almacena cada tabla (tipo + SRID)?
- nino_posicion.geom → POINT, SRID 4326
- area_segura.geom → POLYGON, SRID 4326
- unidad_educativa.geom → POLYGON/POINT, SRID 4326
- historial_alertas.geom → POINT, SRID 4326

4) ¿Cómo modelan áreas seguras vs unidades educativas vs posiciones?
- Áreas seguras → polígonos ligados 1:1 al niño.
- Unidades educativas → capa fija de referencia espacial.
- Posiciones → puntos dinámicos procesados para geofencing.

5) ¿Hay metadatos asociados a cada capa?
Sí: fuente, fecha_creacion, precision_m, responsable, version, srid.


=====================================
REFERENCIAS ESPACIALES Y PROYECCIONES
=====================================

6) ¿Qué SRID(s) usa el proyecto y por qué?
- EPSG:4326 (WGS84) porque es estándar GPS y compatible con móviles.

7) ¿Cómo se manejan transformaciones entre proyecciones?
- Cliente envía 4326.
- Backend opera en 4326.
- Para cálculos métricos se transforma temporalmente a 3857 o 32719 con ST_Transform.

8) ¿Qué problemas de precisión aparecen al reproyectar?
- Distorsión en distancias geodésicas.
- Dif. <1m dependiendo del datum.
- Errores al usar zoom muy alto o mapas web proyectados.


=====================================
CAPTURA DE DATOS Y CALIDAD GPS
=====================================

9) ¿Cómo se registran posiciones GPS?
- Frecuencia recomendada: cada 3–10 segundos.
- Formato: {lat, lng, precision, timestamp}.
- Backend guarda geom = ST_SetSRID(ST_MakePoint(lng, lat), 4326).

10) ¿Cómo gestionan errores de GPS?
- Filtros para outliers (salto brusco > 100 m/s).
- Rechazo si precision > 30 m.
- Suavizado (Kalman) opcional.
- Eliminación de puntos con pérdida de señal.

11) ¿Qué precisión mínima aceptan?
- <= 30 metros para registrar una posición válida.

12) ¿Se almacenan métricas de calidad?
Sí: precision_m, hdop, satellites (si el dispositivo lo soporta).


=====================================
TOPOLOGÍA Y ANÁLISIS ESPACIAL
=====================================

13) ¿Cómo determinan dentro/fuera de un polígono?
- ST_Within(pos.geom, area.geom)
- ST_Contains(area.geom, pos.geom)

14) ¿Qué relaciones espaciales importantes se usan?
- ST_Intersects
- ST_DWithin
- ST_Distance
- ST_Touches
- ST_Contains / ST_Within

15) ¿Hay reglas topológicas?
- Un niño solo puede tener una geocerca activa.
- Geocercas no deben auto-intersectarse.
- Unidades educativas no deben solaparse entre sí (si son polígonos).

16) ¿Qué análisis realizan en tiempo real?
- Geofencing (entrada/salida del área).
- Nearest-neighbor a unidades.
- Distancias en tiempo real.
- Detección de permanencia prolongada.


=====================================
RENDIMIENTO Y ESCALABILIDAD ESPACIAL
=====================================

17) ¿Qué índices espaciales usan?
- GIST en columnas geom (POINT y POLYGON).
  ejemplo: CREATE INDEX idx_pos_geom ON nino_posicion USING GIST (geom);

18) ¿Cómo escalan consultas en tiempo real?
- Filtro preliminar por bounding box (&&).
- Consultas limitadas a los últimos N minutos.
- Procesos asíncronos para evaluar geofencing.

19) ¿Qué optimizaciones usan?
- ST_DWithin para proximidad (más rápido que ST_Distance).
- Indexes GIST.
- Particionado por fecha opcional (daily partitions).

20) ¿Latencias medidas?
Sí: consultas simples < 5 ms; geofencing con carga moderada < 20 ms.


=====================================
INTEGRACIÓN, FORMATOS Y ESTÁNDARES
=====================================

21) ¿Qué formatos soportan?
- GeoJSON (principal), WKT, WKB.
- Importación opcional de shapefiles.

22) ¿Se adhieren a estándares OGC?
Sí parcialmente:
- GeoJSON para intercambio.
- No se usa WFS/WMS por simplicidad del proyecto móvil.

23) ¿Cómo intercambian datos entre frontend y backend?
- Payload JSON → {"lat": ..., "lng": ..., "precision": ...}
- Compresión opcional gzip.
- GeoJSON para polígonos.


=====================================
VISUALIZACIÓN Y UX CARTOGRÁFICA
=====================================

24) ¿Cómo renderiza el frontend?
- Leaflet / Mapbox.
- Dibujar polígonos con leaflet-draw.
- Puntos actualizados dinámicamente.

25) ¿Cómo actualizan puntos en vivo?
- WebSockets para 1–5 s de actualización.
- Polling como fallback.

26) ¿Qué niveles de zoom y símbolos usan?
- Zoom inicial 15–17.
- Marcadores diferenciados: niño, área, unidad educativa.

27) ¿Decisiones para evitar sobreplotting?
- Agrupación (clustering) si hay muchos puntos.
- Uso de heatmaps opcional.
- Ocultar capas irrelevantes según zoom.


=====================================
SEGURIDAD, PRIVACIDAD Y GOBERNANZA
=====================================

28) ¿Cómo protegen datos sensibles?
- HTTPS obligatorio.
- JWT o OAuth2.
- Encriptación en reposo (AES para datos críticos).
- Acceso mínimo basado en roles.

29) ¿Política de retención?
- Posiciones antiguas (> 90 días) se archiván o se borran.
- Alertas se retienen 1 año.

30) ¿Quién puede ver/editar?
- Tutor → ver solo niños asignados.
- Admin → ver todo.
- Niño → no tiene acceso.

31) ¿Cumplen normativas?
- Buenas prácticas GDPR/LPDP (minimización, consentimiento, retención).


=====================================
PRUEBAS, VALIDACIÓN Y CALIDAD
=====================================

32) ¿Qué pruebas automatizadas cubren lo espacial?
- ST_IsValid
- ST_Within / geofencing
- Detección de outliers
- Integración PostGIS + backend

33) ¿Cómo validan nuevas áreas?
- Simulación de puntos.
- QA manual en mapa.
- ST_IsValid + ST_Area > umbral.

34) ¿Qué métricas usan en producción?
- % de falsos positivos/negativos.
- Tiempo de procesamiento < 5 s por evento.
- Precisión promedio del GPS.


=====================================
OPERACIÓN Y MONITOREO
=====================================

35) ¿Qué logs/ métricas se recolectan?
- Latencia de consultas espaciales.
- Errores ST_Within.
- Cantidad de alertas por minuto.
- Posiciones procesadas por segundo.

36) ¿Cómo alertan fallos críticos?
- Alertas por Telegram/Discord/Email.
- Healthchecks a BD y servicios SIG.

37) ¿Plan de backup/restore?
- pg_dump + restauración validando OIDs y SRID.
- Backups diarios incrementales.


=====================================
CASOS LÍMITE Y MANTENIMIENTO
=====================================

38) ¿Qué pasa si una geometría está inválida?
- Se rechaza con ST_IsValid.
- O se corrige con ST_MakeValid.

39) ¿Cómo migran cambios en el esquema espacial?
- ALTER TABLE + transformaciones ST_Transform.
- Migraciones con Alembic.

40) ¿Cómo corrigen posiciones erróneas?
- Reprocesamiento masivo.
- Eliminación de outliers.
- Recalcular eventos de geofencing.

