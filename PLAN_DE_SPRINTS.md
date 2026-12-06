# Plan de Sprints — Remediación Integral y Endurecimiento Técnico

**Proyecto:** Portal Escolar — Liceo Juan Bautista de Hualqui  
**Documento base:** `ANALISIS_COMPLETO_PROYECTO.md` y verificación directa del repositorio en disco  
**Cantidad total de sprints:** 11 sprints atómicos (`0`, `1A`, `1B`, `2A`, `2B`, `3A`, `3B`, `3C`, `4`, `5`, `6`)  
**Alcance:** Remediación técnica, seguridad AppSec, esquema de base de datos, escalabilidad e infraestructura. El rediseño visual total queda **FUERA** de estos sprints y solo podrá iniciar cuando el Sprint 6 obtenga veredicto `APROBADO` por `agy`.

---

## 1. Estándar de Ingeniería y Reglas del Equipo (Vinculante)

### 1.1 Protocolo de Trabajo Maker-Checker
1. **Programador (`Gemini 4 Hydrogen High`):**
   - Ejecuta estrictamente **un (1) sprint a la vez**, en el orden secuencial definido en este documento.
   - Solo puede crear, modificar o eliminar los archivos declarados explícitamente en la **Frontera Estricta de Archivos** del sprint activo.
   - Prohibido realizar refactorizaciones oportunistas fuera de la frontera del sprint, omitir validaciones de entrada o adelantar cambios visuales/CSS de rediseño.
   - Prohibido usar marcadores de posición, truncamientos o comentarios de pendiente en el código entregado.
2. **Auditor Senior / AppSec / QA (`agy` — `Gemini 4 Neon High`):**
   - Opera en **modo estrictamente solo lectura** sobre el código fuente del repositorio (prohibido editar código de aplicación).
   - Ejecuta íntegramente los comandos y verificaciones binarias de **Definition of Done (DoD)** del sprint auditado.
   - Registra su veredicto único (`APROBADO` o `RECHAZADO`) exclusivamente en `BITACORA_REVISION_AGY.md`, clasificando cualquier hallazgo por severidad (`CRÍTICO`, `ALTO`, `MEDIO`, `BAJO`).
   - Regla de cierre: un sprint se considera cerrado únicamente con veredicto **`APROBADO`** (**0 `CRÍTICO` y 0 `ALTO`**). Ante cualquier `CRÍTICO` o `ALTO`, el veredicto obligatorio es `RECHAZADO` y `Hydrogen High` debe corregirlo antes de avanzar al siguiente sprint.

### 1.2 Versiones Objetivo Unificadas (Entorno Local Windows + Docker)
1. **Runtime Python:** `3.14` (`3.14.2` verificado en Windows local; imagen base `python:3.14-slim` en `Dockerfile` y `Dockerfile.prod`, resolviendo la incompatibilidad de `python:3.11-slim` con Django 6.0 que exige Python 3.12 o superior).
   - **Cláusula de fallback Docker:** Si al fijar o instalar en contenedor `redis`, `django-redis`, `celery`, `psycopg2-binary` o `xhtml2pdf` alguna librería presenta incompatibilidad de wheels con `python:3.14-slim`, alinear `Dockerfile` y `Dockerfile.prod` a `python:3.12-slim` o `python:3.13-slim` (ambas compatibles con `Django==6.0`) y documentar el ajuste en `requirements.txt` y la bitácora del sprint.
2. **Framework Web:** `Django==6.0` (fijado con `==`, verificado en entorno local con 0 errores en `manage.py check`).
3. **Dependencias de producción fijadas (`requirements.txt`):**
   - `Django==6.0`
   - `python-decouple==3.8`
   - `django-crispy-forms==2.5`
   - `crispy-bootstrap5==2025.6`
   - `django-jazzmin==3.0.1`
   - `pillow==12.3.0`
   - `django-htmx==1.27.0`
   - `whitenoise==6.11.0`
   - `reportlab==4.4.6`
   - `gunicorn==23.0.0`
   - `dj-database-url==3.0.1`
   - `psycopg2-binary==2.9.11`
   - `openpyxl==3.1.5`
   - `xhtml2pdf==0.2.17`
   - **Retiradas en Sprint 0:** `djangorestframework`, `djangorestframework-simplejwt`, `django-cors-headers`, `drf-spectacular` (corresponden a `apps/api/` retirada).
   - **Incorporadas en Sprint 5 (fijadas con `==` tras verificar compatibilidad de wheels en Python 3.14):** `redis`, `django-redis`, `celery`.
4. **Dependencias de desarrollo/pruebas (`requirements-dev.txt`):**
   - `pytest==9.0.2`
   - `pytest-django==4.11.1`
   - `pytest-cov==7.0.0`
   - `coverage==7.13.0`
   - `Faker==40.1.0`

### 1.3 Convención Única de Imports
- Se mantiene `sys.path.insert(0, str(BASE_DIR / "apps"))` en `config/settings.py`.
- **Regla vinculante:** Todos los archivos Python del proyecto (aplicaciones, comandos, tests y configuración) deben importar con la **ruta corta sin prefijo `apps.`** (ejemplo: `from usuarios.models import PerfilUsuario`, `from academico.models import Curso`, `from core.utils import validar_rut`).
- Todos los `AppConfig` declaran `name = '<modulo>'` (verificado en los `apps.py` actuales).
- **Prohibido** escribir `from apps.<modulo>...` o `import apps.<modulo>...` en cualquier archivo nuevo o modificado.

### 1.4 Identidad, Roles Oficiales y Política de Contraseñas
1. **Roles oficiales únicos:** `estudiante`, `apoderado`, `profesor`, `administrativo`, `directivo` y superusuario Django (`is_superuser=True`).
2. **Desacoplo estricto `profesor` vs `is_staff`:**
   - El rol `profesor` tiene **siempre `is_staff=False`**.
   - El flag `is_staff=True` queda reservado exclusivamente a cuentas `administrativo`, `directivo` y superusuarios Django.
   - Ninguna vista operativa de negocio debe autorizar por `user.is_staff` sin pasar por los helpers centralizados en `apps/usuarios/permissions.py`.
3. **Cero auto-registro público:** Ningún usuario anónimo puede crear cuentas. Solo `administrativo`, `directivo` o superusuario pueden crear cuentas mediante matrícula rápida, creación rápida, importación en Admin o carga masiva Excel/CSV.
4. **Contraseñas temporales y primer ingreso:**
   - Prohibido generar contraseñas predecibles (como fragmentos del RUT) o contraseñas fijas en código productivo.
   - Toda creación de cuenta (matrícula rápida, Admin import, carga masiva y creación rápida cuando aplique temporal) genera una contraseña aleatoria criptográfica con `secrets.token_urlsafe(12)`, marca `PerfilUsuario.debe_cambiar_password = True`, entrega las credenciales **una única vez** al operador mediante descarga CSV en memoria (`Cache-Control: no-store`, `Pragma: no-cache`, protección anti CSV-Injection ante prefijos `=`, `+`, `-`, `@`, `\t`, `\r`, nunca persistida en disco ni logs) y/o envío SMTP real si existe correo institucional configurado.
   - El middleware `ForcePasswordChangeMiddleware` obliga al cambio de contraseña en el primer inicio de sesión antes de acceder a cualquier vista del portal.

### 1.5 Convención Unificada de Identificadores (`User` vs `PerfilUsuario` y `UUID` vs `PK`)
1. **Identificador de usuario/estudiante/pupilo en URLs:**
   - Todas las rutas parametrizadas que referencian a un usuario, estudiante o pupilo en `usuarios`, `apoderado` y `academico` deben usar **`<uuid:perfil_uuid>`** correspondiente a `PerfilUsuario.uuid`.
   - Cada vista resuelve `perfil = get_object_or_404(PerfilUsuario.objects.select_related('user'), uuid=perfil_uuid)` y obtiene `user = perfil.user` cuando el modelo subyacente (`Calificacion`, `InscripcionCurso`, `Anotacion`) tenga FK a `auth.User`. Esto elimina la divergencia actual entre `PerfilUsuario.id` y `auth.User.id` y previene enumeración secuencial.
2. **Criterio oficial `UUID` vs `PK`:**
   - **Usan `<uuid:...>` en rutas públicas/privadas:** `PerfilUsuario`, `Curso`, `Asignatura`, `Notificacion`, `Tarea`, `Entrega`, `Documento`, `RecursoAcademico`, `Conversacion`, `Mensaje`, `Evento`.
   - **Conservan `<int:pk>`:** Recursos puramente públicos o catálogos administrativos sin PII (`Noticia` pública en `/noticias/<int:pk>/` y `CategoriaDocumento`).

### 1.6 Política de Archivos Subidos y `/media/` Protegido
1. **Validación centralizada (`apps/core/storage.py`):**
   - Whitelist estricta de extensiones seguras por categoría (documentos/tareas/recursos/mensajería: `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`, `.pptx`, `.jpg`, `.jpeg`, `.png`, `.txt`, `.zip`; imágenes de perfil/noticias: `.jpg`, `.jpeg`, `.png`, `.webp`).
   - Prohibición explícita de `.svg`, `.html`, `.htm`, `.js`, `.exe`, `.bat`, `.sh`, `.php`, `.phtml` y dobles extensiones peligrosas.
   - Validación de tamaño máximo (5 MB en perfiles/mensajería, 10 MB en documentos/tareas/recursos), verificación de firma/magic bytes e inspección de imágenes mediante `Pillow.Image.verify()`, sanitización de nombre con `os.path.basename` y bloqueo de secuencias `..` o separadores de ruta en nombres nuevos.
2. **Entrega protegida (`servir_archivo_protegido`):**
   - En producción (`USE_X_ACCEL_REDIRECT=True`): Django autentica, autoriza por rol/pertenencia y devuelve cabecera `X-Accel-Redirect: /protected-media/<ruta_relativa>` junto con `Content-Disposition` seguro y `X-Content-Type-Options: nosniff`, dejando que Nginx sirva el archivo desde una ubicación `internal`.
   - En desarrollo/test Windows (`USE_X_ACCEL_REDIRECT=False`): Django sirve el archivo con `FileResponse` tras validar autorización.
   - En Nginx de producción, el prefijo `/media/` queda bloqueado con `403`, exceptuando `/media/noticias/` (portadas de noticias públicas servidas solo como imagen estática con `nosniff`).
3. **Nota de escalado futuro multi-nodo:** La migración de `/media/` hacia Object Storage (S3 o MinIO mediante `django-storages`) queda intencionalmente fuera del alcance de estos sprints y documentada como fase posterior si la plataforma escala a múltiples nodos web.

### 1.7 Base de Datos, Migraciones, Infraestructura y Perfil Windows Local/Test
1. **Datos actuales de desarrollo:** Los registros existentes en `db.sqlite3` local son datos descartables de prueba; no se redactan migraciones de rescate sobre datos locales corruptos. Las migraciones deben quedar limpias y reproducibles desde cero en PostgreSQL 15.
2. **Infraestructura objetivo de producción:** `PostgreSQL 15 + Redis 7 + Celery + Gunicorn (gthread) + Nginx (X-Accel-Redirect)`.
3. **Perfil local/test ejecutable en Windows:**
   - `TESTING = 'test' in sys.argv or 'pytest' in sys.modules` en `config/settings.py`.
   - Base de datos: si `DATABASE_URL` está definida, usa PostgreSQL (`dj-database-url`); si `not DEBUG and not TESTING` y falta `DATABASE_URL`, falla en arranque (`ImproperlyConfigured`); solo cuando `DEBUG=True` o `TESTING=True` sin `DATABASE_URL` usa SQLite local/memoria.
   - Caché: si `REDIS_URL` está definida usa Redis; en local/test Windows sin `REDIS_URL` usa `LocMemCache`.
   - Celery: en desarrollo/test Windows sin `CELERY_BROKER_URL` (o cuando `TESTING=True`), corre con `CELERY_TASK_ALWAYS_EAGER=True` y `CELERY_TASK_EAGER_PROPAGATES=True` para ejecutar tareas de forma síncrona determinista.
   - Runner de pruebas: `pytest.ini` limita `testpaths = apps` y excluye carpetas residuales/estáticas, habilitando tanto `python manage.py test` como `pytest`.

### 1.8 Decisiones Vinculantes sobre Módulos Retirados y Piezas Incompletas
1. **Retiro limpio definitivo:**
   - `apps/talleres/` completo y tarjeta falsa `"Inscribir Talleres"` en `panel.html`.
   - `apps/api/` completo, montaje `/api/` en `config/urls.py` y dependencias DRF/SimpleJWT/CORS/Spectacular en `requirements.txt`.
   - Restos de "Schoolar OS": modelo `ColegioConfig` (`core/models.py`), comando `generate_school_code.py`, invocación en `docker/entrypoint.sh`, script `build.sh`, archivos de auditoría/contexto en raíz, carpeta `scripts/` completa y `templatetags/` duplicada en raíz.
   - Modelos y piezas muertas: `TipoExamen`, `Examen`, `PreguntaExamen` (`academico/models.py`, `admin.py` y `JAZZMIN_SETTINGS`), `CategoriaNoticia` (`comunicacion/models.py`, `admin.py`, `academico/models.py:6`), `subir_documento` y `examenes_calendario` (`documentos/views.py` y sus templates huérfanos), `reglamentos.html` placeholder (`core`).
2. **Completado de forma acotada (sin módulos sobredimensionados):**
   - `ConfirmacionLectura` + `Noticia.requiere_confirmacion`: se incorporan `urgente` y `requiere_confirmacion` en `NoticiaForm`, un endpoint `POST` `comunicacion:confirmar_lectura` y botón/conteo en `noticia_detalle.html`, `noticias_privadas.html` y `gestion_noticias.html`.
   - `core.views.contacto`: se conecta a `ContactoColegioForm`, se protege con rate limit por IP, persiste en `mensajeria.models.ContactoColegio` (registrado en Admin) y envía aviso por correo SMTP configurado.
   - Enlace `"Reglamentos"` en `templates/includes/navbar.html:14`: se dirige a `{% url 'documentos:documentos_list' %}` (donde viven los documentos oficiales y reglamentos).
   - `incluir_apoderados` en `academico/profesor_views.py:302,329-332`: se implementa consultando `Pupilo` vinculados en una consulta optimizada y enviando/encolando correos reales a apoderados con email válido.
   - `comunicado_padres` en `documentos/views.py:338-369`: se corrige la lógica de audiencia (`AND` en lugar de `OR`), se pagina y se dota de template dedicado `documentos/comunicados_list.html`.
   - Botón `"Exportar"` en `administrativo/dashboard.html`: se conecta a descarga CSV real del reporte SAT (`Cache-Control: no-store`, anti CSV-Injection) y se retira el botón decorativo `"Compartir"`.

---

## 2. Acciones Manuales Fuera del Código (Operaciones / Git)

Las siguientes acciones son responsabilidad exclusiva del dueño del repositorio (fuera del alcance de edición de `Hydrogen High`):

1. **Rotación inmediata de secretos y credenciales:**
   - Generar una nueva `SECRET_KEY` aleatoria de al menos 50 caracteres (sin prefijo `django-insecure-`) para `.env` y `.env.prod`.
   - Generar nuevas contraseñas fuertes para PostgreSQL (`POSTGRES_PASSWORD`), Redis (`REDIS_PASSWORD`), SMTP (`EMAIL_HOST_PASSWORD`) y superusuario inicial (`SUPERUSER_PASSWORD`).
   - Invalidar cualquier credencial que haya estado presente en `.env`, `docker-compose.yml` o `todos_los_usuarios.csv`.
2. **Limpieza del historial de Git:**
   - Ejecutar `git filter-repo` (o BFG Repo-Cleaner) para purgar de todo el historial de commits cualquier versión previa de `.env`, `.env.prod`, `todos_los_usuarios.csv`, `scripts/ruts_list.txt`, `scripts/ruts_output.txt` y `db.sqlite3`.
   - Coordinar `git push --force-with-lease` en los remotos y renovar clones locales antiguos del equipo.
3. **Resguardo operativo de despliegue:**
   - Almacenar `.env.prod` y certificados TLS en `docker/ssl/` exclusivamente en el servidor o gestor de secretos fuera de Git, con permisos restringidos (`chmod 600`).

---

## 3. Desglose Secuencial de Sprints

---

### Sprint 0 — Saneamiento del Repositorio, Retiro de Módulos Muertos y Base de Entorno/Tests

#### a. Objetivo y Frontera Estricta de Archivos
Retirar limpiamente módulos muertos (`talleres`, `api`), artefactos residuales ("Schoolar OS", `docs/` obsoletos, logs, PII en raíz y `scripts/`), colisiones de nombres y templates huérfanos/corruptos; normalizar `.cursorrules` e imports con prefijo `apps.`; fijar versiones compatibles Python 3.14 + Django 6.0; y establecer la base reproducible de `pytest` y `.gitignore`.

- **Crear:**
  - `pytest.ini`
  - `requirements-dev.txt`
- **Modificar:**
  - `.gitignore`
  - `.cursorrules` (reescribir por completo alineado únicamente al Estándar de la Sección 1: roles reales del sistema, sin "Schoolar OS", sin DRF/SimpleJWT, sin `force_fix_*`)
  - `requirements.txt`
  - `Dockerfile`
  - `config/settings.py` (únicamente retirar `'talleres'` de `INSTALLED_APPS` en línea 90)
  - `config/urls.py` (únicamente retirar `path('api/', include('api.urls', namespace='api'))` en línea 19)
  - `docker/entrypoint.sh` (únicamente retirar comentario y llamada a `generate_school_code` en líneas 4, 52-61 y 89)
  - `apps/usuarios/templates/usuarios/panel.html` (únicamente retirar tarjeta `"Inscribir Talleres"` con `alert('Próximamente disponible')` en líneas 53-65)
  - Archivos `.py` bajo `apps/` o `config/` donde la búsqueda global detecte imports con prefijo `from apps.` o `import apps.` (autorizado modificar **exclusivamente** la línea de `import`, prohibido alterar lógica)
- **Eliminar:**
  - `apps/talleres/` (directorio completo)
  - `apps/api/` (directorio completo)
  - `build.sh`
  - `docs/TECHNICAL_DOC.md`, `docs/api_spec.md`, `docs/AUDITORIA_CODIGO.md`, `docs/PLAN_REMEDIACION.md` (y el directorio `docs/` completo si queda vacío)
  - `apps/core/management/commands/generate_school_code.py`
  - `apps/usuarios/tests.py` (colisiona con paquete `apps/usuarios/tests/`)
  - `apps/usuarios/make_staff.py`
  - `templatetags/` en raíz (`templatetags/dict_extras.py`, `templatetags/mensajeria_extras.py`)
  - `apps/mensajeria/models` (archivo sin extensión)
  - `apps/mensajeria/templates/mens` (archivo sin extensión)
  - `apps/comunicacion/templates/comunicacion/noticias_list_clean.html`
  - `apps/academico/templates/academico/curso_inscripciones.html.bak`
  - `apps/academico/templates/academico/profesor_panel.html`
  - `apps/academico/templates/academico/pdf/informe_notas.html`
  - `apps/documentos/templates/documentos/examenes_calendario.html`
  - `apps/documentos/templates/documentos/subir_documento.html`
  - `apps/core/templates/core/reglamentos.html`
  - Archivos vacíos de 0 bytes: `apps/comunicacion/services.py`, `apps/core/services.py`, `apps/documentos/services.py`, `apps/mensajeria/services.py`
  - Archivos residuales/PII en raíz: `todos_los_usuarios.csv`, `audit_output.txt`, `audit_report.txt`, `audit_results.txt`, `backend_context.json`, `backend_context.md`, `test_output.txt`, `test_output_python.txt`, `tmp_scan.log`, `validation_report.txt`, `validation_results.txt`
  - `scripts/` (directorio completo, incluyendo `scripts/ruts_list.txt`, `scripts/ruts_output.txt`, `scripts/force_fix_*.py` y `scripts/maintenance/`)
- **PROHIBIDO TOCAR:**
  - Cualquier archivo `models.py` o `migrations/` (el retiro en BD de `ColegioConfig`, `CategoriaNoticia` y `*Examen` ocurre en Sprint 1B).
  - Lógica de vistas de negocio (`views.py`, `profesor_views.py`, `apoderado_views.py`, `core/urls.py`), incluida la referencia de código muerto `'documentos/subir_documento.html'` dentro de `apps/documentos/views.py:394` (salvo líneas estrictas de `from apps.` / `import apps.` si existieran).
  - `templates/base.html`, `docker/nginx.conf`, `docker-compose.prod.yml`.

#### b. Checklist Técnico Accionable
- [ ] Verificar con búsqueda global antes de borrar que no existan imports o referencias activas en rutas vivas a `talleres`, `api.`, `generate_school_code`, `mensajeria_extras`, `profesor_panel.html`, `examenes_calendario.html` o `reglamentos.html`. Confirmar que la única referencia a `'documentos/subir_documento.html'` vive dentro de la vista huérfana `subir_documento` en `apps/documentos/views.py:394` (sin ruta en `urls.py`), cuya eliminación completa queda asignada a Sprint 3B.
- [ ] Ejecutar búsqueda global `from apps.` e `import apps.` sobre `apps/` y `config/` y normalizar cualquier coincidencia hacia la ruta corta sin prefijo (modificando únicamente esa línea de import).
- [ ] Eliminar los archivos y directorios listados en la frontera de eliminación (incluidos los 4 documentos obsoletos de `docs/` y la carpeta `docs/` si queda vacía).
- [ ] Reescribir `.cursorrules` reflejando únicamente el Estándar de la Sección 1 (roles reales `estudiante`, `apoderado`, `profesor`, `administrativo`, `directivo`, superusuario; sin "Schoolar OS", sin DRF/JWT, sin scripts `force_fix_*`, imports cortos sin `apps.` y convención UUID).
- [ ] Confirmar que `apps/usuarios/tests/__init__.py` exista tras borrar `apps/usuarios/tests.py` para preservar el descubrimiento de `test_import.py` y `test_login.py`.
- [ ] Actualizar `.gitignore` para cubrir: `.env`, `.env.*`, `!.env.example`, `db.sqlite3`, `db.sqlite3-journal`, `__pycache__/`, `*.pyc`, `*.pyo`, `staticfiles/`, `media/`, `*.csv`, `*.log`, `.pytest_cache/`, `.coverage`, `htmlcov/`, `.venv/`, `venv/`.
- [ ] Reescribir `requirements.txt` fijando con `==` las 14 librerías productivas activas (sin DRF/SimpleJWT/CORS/Spectacular) y crear `requirements-dev.txt` con las herramientas de test fijadas con `==`.
- [ ] Corregir `Dockerfile:1` eliminando el prefijo corrupto `67` y actualizando la imagen base a `python:3.14-slim`.
- [ ] Crear `pytest.ini` con `DJANGO_SETTINGS_MODULE = config.settings`, `python_files = test_*.py tests.py`, `testpaths = apps`, `norecursedirs = .git staticfiles media`.
- [ ] Retirar `'talleres'` de `config/settings.py:90`, `path('api/', ...)` de `config/urls.py:19`, la invocación a `generate_school_code` en `docker/entrypoint.sh:4,52-61,89`, y el bloque `"Inscribir Talleres"` en `apps/usuarios/templates/usuarios/panel.html:53-65`.

#### c. Base de Datos y Migraciones
- Sin cambios de esquema ni migraciones (`apps/talleres/` y `apps/api/` no tenían migraciones; `ColegioConfig` permanece intacto en `core/models.py` hasta Sprint 1B).

#### d. Criterios de Aceptación Binarios para `agy` (Definition of Done)
1. Ejecutar `python manage.py check` -> resultado exacto `System check identified no issues (0 silenced).`.
2. Ejecutar `python -m pytest --collect-only -q` -> recolección finaliza en < 5 segundos sin colgarse y descubre los tests de `apps/`.
3. Verificar por búsqueda en `apps/`, `config/`, `templates/` y `docker/`:
   - 0 referencias a `talleres`, `api.urls`, `api.views`, `generate_school_code`, `mensajeria_extras`, `build.sh`.
   - 0 imports con prefijo `from apps.` o `import apps.`.
   - `Dockerfile` comienza exactamente con `FROM python:3.14-slim`.
   - `requirements.txt` no contiene líneas sin `==` ni paquetes DRF/SimpleJWT/CORS.
   - `.cursorrules` no menciona `"Schoolar OS"`, `DRF`, `SimpleJWT` ni `admin_alto`/`admin_bajo`.
   - `todos_los_usuarios.csv`, `scripts/`, `docs/`, `apps/talleres/`, `apps/api/`, `apps/usuarios/tests.py` y `templatetags/` en raíz no existen en disco.
4. Confirmar que solo se modificaron/eliminaron/crearon archivos dentro de la frontera de Sprint 0 (`git status`).
5. Veredicto en `BITACORA_REVISION_AGY.md`: `APROBADO` únicamente si hay **0 `CRÍTICO` y 0 `ALTO`**.

#### e. Trampas y Dependencias Críticas
- **Coexistencia temporal de `/api/notificaciones/`:** En este sprint `templates/base.html:476,531,546` sigue llamando a `/api/notificaciones/`, pero `core/urls.py:15-17` aún provee esas rutas en raíz (`''`), por lo que la barra de notificaciones NO se rompe al retirar `apps/api/`. Su migración segura a rutas con CSRF/`POST` ocurre en Sprint 2B.
- **Referencia muerta `'documentos/subir_documento.html'`:** Existe en `apps/documentos/views.py:394` dentro de una función sin ruta registrada en `apps/documentos/urls.py`; dicha vista se retira recién en Sprint 3B, por lo que no bloquea el borrado del template huérfano ni exige tocar `apps/documentos/views.py` en Sprint 0.
- **No tocar `ColegioConfig` ni `CategoriaNoticia` todavía:** `apps/core/migrations/0005_colegioconfig.py` y `apps/academico/models.py:6` siguen presentes; eliminar modelos sin migraciones en Sprint 0 rompería el estado de migraciones antes de Sprint 1B.

---

### Sprint 1A — Hardening de `config/settings.py`, PostgreSQL/Redis, SMTP y Utilidades Base de Seguridad

#### a. Objetivo y Frontera Estricta de Archivos
Eliminar las auto-anulaciones de seguridad de `config/settings.py`, conectar `DATABASE_URL` (PostgreSQL), configurar `STORAGES` de Django 6.0, parametrizar SMTP y caché Redis/local-test, y construir las utilidades centrales de archivos subidos e IP confiable de cliente.

- **Crear:**
  - `apps/core/storage.py`
  - `apps/core/network.py`
- **Modificar:**
  - `config/settings.py`
  - `docker/env.example`
- **Eliminar:** Ninguno.
- **PROHIBIDO TOCAR:** Modelos, migraciones, vistas de apps, templates HTML, `docker/nginx.conf`, `docker-compose*.yml`.

#### b. Checklist Técnico Accionable
- [ ] Crear `apps/core/network.py` con `get_client_ip(request)`:
  - Leer `settings.TRUSTED_PROXY_IPS` (lista/set configurable por env).
  - Tomar `REMOTE_ADDR`; únicamente si `REMOTE_ADDR` pertenece a `TRUSTED_PROXY_IPS` y existe `HTTP_X_FORWARDED_FOR`, tomar el cliente real confiable (primer IP válida con `ipaddress.ip_address`) y en cualquier otro caso retornar `REMOTE_ADDR` sanitizada.
- [ ] Crear `apps/core/storage.py` con:
  - Conjuntos explícitos `EXTENSIONES_DOCUMENTOS`, `EXTENSIONES_IMAGENES`, `EXTENSIONES_PROHIBIDAS` (incluyendo `.svg`, `.html`, `.htm`, `.js`, `.exe`, `.bat`, `.sh`, `.php`).
  - `validar_archivo_subido(archivo, *, max_bytes, extensiones_permitidas, solo_imagen=False)`: valida nombre con `os.path.basename`, rechaza `..`, `/` y `\`, valida tamaño > 0 y `<= max_bytes`, valida extensión en minúsculas; aplica verificación de firma/magic bytes únicamente a formatos binarios/contenedores (`.pdf` `%PDF-`, `.zip`/OOXML `PK`, OLE `.doc`/`.xls`/`.ppt`, imágenes), valida `.txt` como texto plano sin byte nulo (`\x00`), y cuando `solo_imagen=True` ejecuta `Image.open(...).verify()` con Pillow.
  - `servir_archivo_protegido(file_field, *, nombre_descarga=None, inline=False)`: valida existencia del archivo; si `settings.USE_X_ACCEL_REDIRECT` es `True`, construye `HttpResponse` con cabecera `X-Accel-Redirect` apuntando a `f"{settings.X_ACCEL_REDIRECT_PREFIX}{file_field.name}"`, `Content-Type` seguro, `X-Content-Type-Options: nosniff` y `Content-Disposition` sanitizado; si es `False` (Windows local/test), retorna `FileResponse` abriendo el descriptor de forma segura y lanzando `Http404` si falta en disco.
- [ ] En `config/settings.py`:
  - Definir `TESTING = ('test' in sys.argv) or ('pytest' in sys.modules)`.
  - Agregar validación explícita de arranque productivo: cuando `not DEBUG and not TESTING`, verificar que `SECRET_KEY` no comience con `'django-insecure-'` y tenga longitud `>= 50` caracteres, lanzando `ImproperlyConfigured` en caso contrario.
  - Configurar `DATABASES`: usar `dj_database_url.config(conn_max_age=config('DB_CONN_MAX_AGE', default=60, cast=int), conn_health_checks=True)` si `DATABASE_URL` está en entorno; exigir `DATABASE_URL` lanzando `ImproperlyConfigured` si `not DEBUG and not TESTING`; permitir fallback SQLite únicamente cuando `DEBUG=True` o `TESTING=True`.
  - Eliminar por completo el bloque `"SAFETY NET"` (`líneas 248-267`) y las referencias por defecto a `.onrender.com` (`líneas 31, 35`).
  - Mantener `CSRF_COOKIE_SECURE = True`, `SESSION_COOKIE_SECURE = True`, `SECURE_SSL_REDIRECT = config('SECURE_SSL_REDIRECT', default=True, cast=bool)`, `SECURE_HSTS_SECONDS = 31536000`, `SECURE_HSTS_INCLUDE_SUBDOMAINS = True`, `SECURE_HSTS_PRELOAD = True`, `SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')`, `X_FRAME_OPTIONS = 'DENY'` cuando `not DEBUG and not TESTING`.
  - Eliminar las variables `CSP_*` inertes (`líneas 229-233`, la política CSP real se emitirá en Nginx en Sprint 5).
  - Reemplazar `STATICFILES_STORAGE` (`línea 179`) por el diccionario `STORAGES` compatible con Django 6.0 (`default`: `FileSystemStorage`, `staticfiles`: `whitenoise.storage.CompressedManifestStaticFilesStorage`, usando `StaticFilesStorage` simple cuando `TESTING=True`).
  - Configurar `CACHES`: si `REDIS_URL` está definido usar `django_redis.cache.RedisCache`; si `REDIS_URL` está vacío (local/test Windows), usar `LocMemCache`.
  - Configurar `EMAIL_BACKEND`, `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USE_TLS`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` y `DEFAULT_FROM_EMAIL` mediante `decouple.config` (en `TESTING=True` usar `locmem.EmailBackend`; en `DEBUG=True` por defecto `console.EmailBackend`; en producción por defecto `smtp.EmailBackend`).
  - Definir `TRUSTED_PROXY_IPS`, `USE_X_ACCEL_REDIRECT = config('USE_X_ACCEL_REDIRECT', default=not DEBUG and not TESTING, cast=bool)` y `X_ACCEL_REDIRECT_PREFIX = '/protected-media/'`.
- [ ] Actualizar `docker/env.example` documentando todas las variables reales (`SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, `DATABASE_URL`, `REDIS_URL`, `CELERY_BROKER_URL`, `TRUSTED_PROXY_IPS`, `USE_X_ACCEL_REDIRECT`, `EMAIL_*`, `DEFAULT_FROM_EMAIL`).

#### c. Base de Datos y Migraciones
- Sin cambios de modelos ni migraciones.

#### d. Criterios de Aceptación Binarios para `agy` (Definition of Done)
1. Ejecutar `python manage.py check` -> `0 issues`.
2. Verificar por inspección estática de `config/settings.py`:
   - No existe `"SAFETY NET"`, no existe `STATICFILES_STORAGE`, no existe `.onrender.com`, no existen `CSP_*` inertes ni `EMAIL_BACKEND` hardcodeado a consola en producción.
   - Simulando entorno de producción en memoria (`python -c` de solo lectura con `DEBUG=False`, `SECRET_KEY` aleatoria de 60 chars, `DATABASE_URL=postgres://...`, `ALLOWED_HOSTS=liceo.cl,localhost`), verificar que `CSRF_COOKIE_SECURE`, `SESSION_COOKIE_SECURE` y `SECURE_SSL_REDIRECT` permanecen en `True`.
   - Simulando `DEBUG=False` sin `DATABASE_URL`, o con `SECRET_KEY` menor a 50 chars / prefijo `django-insecure-`, verificar que `config.settings` rechaza el arranque (`ImproperlyConfigured`).
   - Verificar en `config/settings.py` que `dj_database_url.config(...)` incluya `conn_max_age` y `conn_health_checks=True`.
3. Ejecutar `python -m pytest apps/core/tests.py -q` y `python -m pytest apps/usuarios/tests/ -q` en Windows -> 100% en verde.
4. Verificar `apps/core/storage.py` (incluyendo manejo de magic bytes en binarios y validación sin `\x00` en `.txt`) y `apps/core/network.py` sin errores de sintaxis ni placeholders.
5. Veredicto en `BITACORA_REVISION_AGY.md`: `APROBADO` con **0 `CRÍTICO` y 0 `ALTO`**.

#### e. Trampas y Dependencias Críticas
- **Uso de `CompressedManifestStaticFilesStorage` durante tests:** Si `STORAGES['staticfiles']` usa `CompressedManifestStaticFilesStorage` con `DEBUG=False` en tests sin `collectstatic`, los templates que usen `{% static %}` fallarán con `ValueError: Missing staticfiles manifest entry`. Por ello `TESTING=True` debe usar `django.contrib.staticfiles.storage.StaticFilesStorage`.
- **Import condicional de Redis:** En Sprint 1A `django-redis` aún no se agrega a `requirements.txt` (se instala/fija en Sprint 5 con Celery); solo referenciar el string de backend dentro de `if REDIS_URL:` para no exigir el paquete en Windows local/test cuando `REDIS_URL` esté vacío.

---

### Sprint 1B — Esquema de BD Limpio, Índices Compuestos, UUIDs y `populate_data` Seguro

#### a. Objetivo y Frontera Estricta de Archivos
Sanear los modelos de datos, retirar modelos muertos (`ColegioConfig`, `CategoriaNoticia`, `TipoExamen`, `Examen`, `PreguntaExamen`), incorporar `UUID` donde faltaba, corregir `Calificacion.unique_together` y `Mensaje._validar_archivo_adjunto`, añadir índices compuestos de alto tráfico, registrar modelos faltantes en Admin, regenerar migraciones limpias reproducibles desde cero en PostgreSQL y asegurar `populate_data`.

- **Modificar:**
  - `apps/core/models.py`, `apps/core/admin.py`, `apps/core/management/commands/populate_data.py`
  - `apps/usuarios/models.py`
  - `apps/academico/models.py`, `apps/academico/admin.py`, `apps/academico/management/commands/setup_professors_permissions.py` (solo retirar `Examen` de imports/permisos)
  - `apps/comunicacion/models.py`, `apps/comunicacion/admin.py`, `apps/comunicacion/views.py` (solo reemplazar `CategoriaNoticia` por `Noticia.CATEGORIAS`), `apps/comunicacion/templates/comunicacion/noticias_list.html` (únicamente actualizar `<select name="categoria">` a tuplas `Noticia.CATEGORIAS`), `apps/comunicacion/tests.py` (retirar `CategoriaNoticia`)
  - `apps/administrativo/models.py`, `apps/administrativo/admin.py`
  - `apps/calendario/models.py`
  - `apps/documentos/models.py`
  - `apps/mensajeria/models.py`, `apps/mensajeria/admin.py`, `apps/mensajeria/management/commands/setup_mensajeria.py`
  - `apps/mensajeria/fixtures/seed_mensajeria.json` (actualizar o retirar si queda obsoleto tras regenerar migraciones limpias)
  - `apps/tareas/models.py`
  - `config/settings.py` (solo limpiar `JAZZMIN_SETTINGS` en líneas 315-316 y 331-333 quitando `*Examen`)
  - Tests con fixtures inválidos para PostgreSQL (`nivel='1_medio'` en `apps/usuarios/tests/test_import.py:15`, `apps/academico/tests/test_views.py:40`, `apps/academico/tests/test_validaciones.py:53`, `apps/academico/tests/test_verification_suites.py:18-19`)
- **Crear / Regenerar:**
  - `apps/*/migrations/0001_initial.py` (migraciones limpias iniciales de las 9 apps con modelos: `core`, `usuarios`, `academico`, `comunicacion`, `documentos`, `mensajeria`, `calendario`, `tareas`, `administrativo`, manteniendo `__init__.py` en cada carpeta).
- **PROHIBIDO TOCAR:**
  - Lógica funcional de vistas web (salvo el reemplazo mínimo de `CategoriaNoticia` en `comunicacion/views.py` para no romper imports).
  - Templates HTML (excepto el ajuste puntual de `<select name="categoria">` en `apps/comunicacion/templates/comunicacion/noticias_list.html`), Dockerfiles, Nginx.

#### b. Checklist Técnico Accionable
- [ ] `apps/core/models.py` y `admin.py`:
  - Eliminar modelo `ColegioConfig` (`líneas 49-110`).
  - Reemplazar `default=2024` en `ConfiguracionAcademica.año_actual` por una función serializable de nivel de módulo definida en el propio `apps/core/models.py` (ejemplo: `def anio_actual_default(): return timezone.localdate().year`; prohibido usar `lambda` o importar desde `academico` para evitar dependencias circulares).
  - Añadir índice compuesto `models.Index(fields=['usuario', 'leida', '-created_at'])` en `Notificacion`.
  - Registrar `Notificacion` en `core/admin.py`.
- [ ] `apps/usuarios/models.py`:
  - Agregar `debe_cambiar_password = models.BooleanField(default=False)` a `PerfilUsuario`.
  - Añadir índice compuesto `models.Index(fields=['tipo_usuario', 'activo'])` en `PerfilUsuario.Meta.indexes`.
- [ ] `apps/academico/models.py`, `admin.py` y `setup_professors_permissions.py`:
  - Eliminar import muerto `from comunicacion.models import CategoriaNoticia` (`models.py:6`).
  - Eliminar el campo desnormalizado sin sincronizar `Curso.total_alumnos` (`models.py:49`) y su columna en `academico/admin.py:176` (**no** crear `@property` con `.count()` para evitar N+1); verificar con `grep` cualquier referencia previa a `total_alumnos` para reemplazarla con conteo anotado (`annotate`).
  - Eliminar modelos `TipoExamen`, `Examen`, `PreguntaExamen` (`models.py:208-279`) y sus registros en `academico/admin.py:4,347-409`, `config/settings.py:315-316,331-333` y `setup_professors_permissions.py:5,26`.
  - Reemplazar `Calificacion.Meta.unique_together` (`models.py:135`) por `models.UniqueConstraint(fields=['estudiante', 'asignatura', 'curso', 'semestre', 'numero_evaluacion'], name='uniq_calificacion_est_asig_curso_sem_num')`.
  - Agregar `uuid = models.UUIDField(default=uuid.uuid4, editable=False, unique=True, db_index=True)` a `RecursoAcademico`.
  - Añadir `models.Index` compuestos en:
    - `InscripcionCurso`: `(curso, año, estado)` y `(estudiante, año, estado)`
    - `Calificacion`: `(estudiante, fecha_evaluacion)` y `(curso, asignatura, semestre)`
    - `HorarioClases`: `(profesor, activo)` y `(curso, activo)`
    - `Asistencia`: `(estudiante, fecha)` y `(curso, fecha, estado)`
    - `Anotacion`: `(estudiante, -fecha)`
  - Registrar `Anotacion` y `RecursoAcademico` en `academico/admin.py`.
- [ ] `apps/comunicacion/models.py`, `admin.py`, `views.py`, `noticias_list.html`, `tests.py`:
  - Eliminar `CategoriaNoticia` (`models.py:4-17`) y su registro en `comunicacion/admin.py:3-7`.
  - Añadir índice `models.Index(fields=['es_publica', '-creado'])` y `models.Index(fields=['categoria', 'es_publica'])` en `Noticia`.
  - En `comunicacion/views.py:6,43`, `comunicacion/templates/comunicacion/noticias_list.html:59-63` y `comunicacion/tests.py:4,17-19`, reemplazar `CategoriaNoticia` por las tuplas `Noticia.CATEGORIAS`.
- [ ] `apps/administrativo/models.py` y `admin.py`:
  - Añadir `models.Index(fields=['-fecha'])` y `models.Index(fields=['tipo_accion', '-fecha'])` en `RegistroActividad`.
  - Registrar `RegistroActividad` en `administrativo/admin.py` en modo solo lectura (`has_add_permission=False`, `has_change_permission=False`, `has_delete_permission=False`).
- [ ] `apps/documentos/models.py`, `apps/calendario/models.py`, `apps/tareas/models.py`:
  - Añadir `uuid = models.UUIDField(default=uuid.uuid4, editable=False, unique=True, db_index=True)` a `Documento` y `Evento`.
  - Añadir `models.Index` compuestos en `Documento` (`(publicado, visibilidad, -fecha_creacion)`), `Evento` (`(activo, visible_para_todos, fecha_inicio)`), `Tarea` (`(curso, estado, fecha_entrega)` y `(profesor, estado, fecha_entrega)`).
- [ ] `apps/mensajeria/models.py`, `admin.py`, `setup_mensajeria.py` y `fixtures/seed_mensajeria.json`:
  - Añadir `uuid = models.UUIDField(default=uuid.uuid4, editable=False, unique=True, db_index=True)` a `Conversacion` y `Mensaje`.
  - Corregir `Mensaje._validar_archivo_adjunto()` (`líneas 179-195`): validar únicamente el nombre base `os.path.basename(self.adjunto.name)` contra `..` o separadores ilegales cuando el archivo aún no ha sido guardado en `mensajeria/adjuntos/`, permitiendo re-guardar instancias ya almacenadas sin lanzar `ValidationError`.
  - Registrar `ContactoColegio` en `mensajeria/admin.py`.
  - Revisar `apps/mensajeria/fixtures/seed_mensajeria.json` y `apps/mensajeria/management/commands/setup_mensajeria.py`: verificar compatibilidad con los nuevos campos `uuid` de `Conversacion`/`Mensaje`, los nombres reales de grupos (`Estudiantes`/`Profesores` en plural) y la ausencia de hashes/claves estáticas débiles; corregirlos o retirar el fixture obsoleto tras regenerar migraciones limpias.
- [ ] `apps/core/management/commands/populate_data.py`:
  - Añadir argumento obligatorio `--force` (abortar si falta `--force` o si `not settings.DEBUG`).
  - Eliminar toda contraseña hardcodeada (`admin123`, `profesor123`, `estudiante123`), generar contraseñas vía `secrets.token_urlsafe(12)` o variable de entorno en dev, marcar `debe_cambiar_password=False` solo para seed dev y eliminar el `print` de RUTs en `línea 100`.
- [ ] Corregir en los 4 archivos de tests (`test_import.py:15`, `test_views.py:40`, `test_validaciones.py:53`, `test_verification_suites.py:18-19`) el valor `nivel='1_medio'` (que excede `max_length=1` en PostgreSQL) por `nivel='1', letra='A'`, y en `test_verification_suites.py:19` pasar `codigo='HIST-01'` en `Asignatura`.
- [ ] Regenerar migraciones limpias (`0001_initial.py`) en las 9 apps con modelos y recrear la BD de desarrollo local desde cero.

#### c. Base de Datos y Migraciones
Orden exacto de generación/aplicación tras limpiar las migraciones históricas rotas:
1. `core` (`0001_initial`)
2. `usuarios` (`0001_initial`)
3. `academico` (`0001_initial`)
4. `comunicacion` (`0001_initial`)
5. `documentos` (`0001_initial`)
6. `mensajeria` (`0001_initial`)
7. `calendario` (`0001_initial`)
8. `tareas` (`0001_initial`)
9. `administrativo` (`0001_initial`)

Validar consistencia con `python manage.py makemigrations --check --dry-run`.

#### d. Criterios de Aceptación Binarios para `agy` (Definition of Done)
1. `python manage.py check` -> `0 issues`.
2. `python manage.py makemigrations --check --dry-run` -> salida `No changes detected`.
3. `python -m pytest -q` -> todos los tests existentes (54+ tests) pasan sin `DataError`, `IntegrityError` ni `ImportError`.
4. Verificar por inspección:
   - 0 ocurrencias de `ColegioConfig`, `TipoExamen`, `PreguntaExamen`, `class Examen`, `CategoriaNoticia`, `total_alumnos` (en `academico/models.py` o `admin.py`) en el código.
   - `ConfiguracionAcademica.año_actual` usa función serializable de nivel de módulo en `apps/core/models.py` (sin `lambda` ni imports circulares).
   - `Calificacion._meta.constraints` contiene `semestre` en su restricción única.
   - `apps/comunicacion/templates/comunicacion/noticias_list.html` filtra usando `Noticia.CATEGORIAS`.
   - `populate_data.py` rechaza ejecución sin `--force` o con `DEBUG=False`, y no contiene contraseñas hardcoded.
   - `setup_mensajeria.py` y `seed_mensajeria.json` (si se mantiene) cargan sin fallar por `uuid` ni usar grupos `'Alumno'`/`'Profesor'` en singular.
   - `Mensaje` con adjunto guardado puede re-guardarse con `save()` sin lanzar `ValidationError`.
5. Veredicto en `BITACORA_REVISION_AGY.md`: `APROBADO` con **0 `CRÍTICO` y 0 `ALTO`**.

#### e. Trampas y Dependencias Críticas
- **Longitud de `Curso.nivel` en PostgreSQL:** SQLite ignora `max_length=1` en `VARCHAR(1)`, pero PostgreSQL rechaza `'1_medio'` con `DataError: value too long for type character varying(1)`. Por eso los fixtures de tests existentes deben corregirse en este mismo sprint.
- **Referencias cruzadas a modelos eliminados:** `setup_professors_permissions.py:5` importa `Examen`, `academico/models.py:6` importa `CategoriaNoticia`, y `comunicacion/views.py:6,43` + `comunicacion/tests.py:4` usan `CategoriaNoticia`. Todo debe actualizarse atómicamente en Sprint 1B.

---

### Sprint 2A — Identidad, Desacoplo `profesor`/`is_staff`, Cero Auto-Registro y Flujo de Contraseña Temporal (`apps/usuarios/`)

#### a. Objetivo y Frontera Estricta de Archivos
Cerrar el escalamiento de privilegios en el auto-registro público, desacoplar completamente el rol `profesor` de `is_staff`, centralizar la capa de autorización por rol, corregir el rate limiting de login, implementar el flujo completo de contraseñas temporales aleatorias con cambio obligatorio en primer ingreso, unificar identificadores a `PerfilUsuario.uuid`, reparar el vínculo `Pupilo` en matrícula rápida y corregir los templates y mutaciones GET globales de `usuarios`, `navbar` y `modal_confirmacion`.

- **Crear:**
  - `apps/usuarios/permissions.py`
  - `apps/usuarios/middleware.py`
  - `apps/usuarios/templates/usuarios/apoderado/sin_pupilos.html`
- **Modificar:**
  - `apps/usuarios/services.py`
  - `apps/usuarios/forms.py`
  - `apps/usuarios/views.py`
  - `apps/usuarios/apoderado_views.py`
  - `apps/usuarios/mixins.py`
  - `apps/usuarios/urls.py`
  - `apps/usuarios/admin.py`
  - `apps/academico/management/commands/setup_professors_permissions.py` (desacoplar `is_staff=True`)
  - `config/settings.py` (registrar `usuarios.middleware.ForcePasswordChangeMiddleware` en `MIDDLEWARE`)
  - `templates/includes/navbar.html`
  - `templates/includes/modal_confirmacion.html`
  - `apps/usuarios/templates/usuarios/panel.html`
  - `apps/usuarios/templates/usuarios/panel_profesor.html`
  - `apps/usuarios/templates/usuarios/gestion_usuarios.html`
  - `apps/usuarios/templates/usuarios/matricular_alumno.html`
  - `apps/usuarios/templates/usuarios/cambiar_password.html`
  - `apps/usuarios/templates/usuarios/apoderado/panel_apoderado.html`
  - `apps/usuarios/templates/usuarios/apoderado/resumen_pupilo.html`
  - `apps/usuarios/templates/usuarios/apoderado/notas_pupilo.html`
  - `apps/usuarios/templates/usuarios/apoderado/asistencia_pupilo.html`
  - `apps/usuarios/tests/test_login.py`
  - `apps/usuarios/tests/test_import.py`
  - Templates o vistas de otras apps donde la búsqueda global `usuarios:` encuentre tags `{% url 'usuarios:...' %}` o `reverse('usuarios:...')` cuyas rutas migren a UUID (autorizado modificar **exclusivamente** la línea del tag/reverse afectado, prohibido alterar otra lógica)
- **Eliminar:**
  - `apps/usuarios/templates/usuarios/registrar.html`
- **PROHIBIDO TOCAR:**
  - Modelos y migraciones.
  - Vistas de `academico`, `administrativo`, `tareas`, `documentos`, `comunicacion`, `mensajeria`, `calendario`, `core` (salvo actualización estricta de referencias `reverse('usuarios:...')` si el `grep` global detecta alguna migrada a UUID).

#### b. Checklist Técnico Accionable
- [ ] Crear `apps/usuarios/permissions.py` con helpers y decoradores reutilizables:
  - `obtener_perfil(user)`, `es_administrativo(user)` (`is_superuser` o `perfil.tipo_usuario in ('administrativo', 'directivo')` — nunca solo `is_staff` en profesores), `es_profesor(user)`, `es_docente_o_admin(user)`, `es_estudiante(user)`, `es_apoderado(user)`, `profesor_tiene_curso(user, curso)`.
  - Decoradores `@administrativo_required`, `@profesor_required`, `@docente_o_admin_required`, `@estudiante_required`.
- [ ] Actualizar `apps/academico/management/commands/setup_professors_permissions.py`:
  - Mantener la asignación al grupo `'Profesores'`, pero fijar `user.is_staff = False` para todo `tipo_usuario='profesor'` (revocar `is_staff=True` existente).
- [ ] Crear `apps/usuarios/middleware.py` (`ForcePasswordChangeMiddleware`):
  - Utilizar `obtener_perfil(request.user)` de forma segura (sin lanzar `RelatedObjectDoesNotExist` cuando un superusuario creado vía `createsuperuser` no tenga `PerfilUsuario`).
  - Mantener acceso libre a `/admin/` para superusuarios (`request.user.is_superuser`) y verificar `perfil.debe_cambiar_password` solo cuando exista perfil activo.
  - Permitir exclusivamente las rutas whitelist (`usuarios:cambiar_password`, `usuarios:logout`, `/static/`, `/admin/logout/`).
  - Redirigir cualquier otra petición a `usuarios:cambiar_password` con mensaje informativo.
  - Registrar el middleware en `config/settings.py` después de `AuthenticationMiddleware`.
- [ ] En `apps/usuarios/services.py`:
  - Agregar `generar_password_temporal() -> str` (`secrets.token_urlsafe(12)`), `sanitizar_celda_csv(valor)` (antepone `'` si inicia con `=`, `+`, `-`, `@`, `\t`, `\r`) y `construir_respuesta_csv_credenciales(filas, nombre_archivo)` con `Cache-Control: no-store, no-cache, must-revalidate`, `Pragma: no-cache`.
  - Implementar helper reutilizable de entrega única por caché:
    - `guardar_credenciales_temporales(usuario_operador_id, filas) -> uuid.UUID`: guarda el payload en `cache` bajo token UUID único (`f'usuarios:credenciales:{token}'`, TTL `300s`) ligado al `usuario_operador_id`.
    - `consumir_credenciales_temporales(token, usuario_operador_id) -> list | None`: valida que `usuario_operador_id` coincida con el propietario y borra la clave inmediatamente al consumirla (`cache.get` + `cache.delete`).
- [ ] En `apps/usuarios/urls.py` y `apps/usuarios/views.py`:
  - Registrar la ruta única compartida `path('credenciales/<uuid:token>/', views.descargar_credenciales, name='descargar_credenciales')` protegida con `@login_required`, `@administrativo_required` y `@require_GET`, reutilizable por matrícula rápida, Admin import y carga masiva (Sprint 4), respondiendo CSV `no-store` de un solo uso (o `404` si el token expiró, ya fue consumido o pertenece a otro operador).
- [ ] En `apps/usuarios/forms.py`:
  - Eliminar `UserRegistrationForm` (`líneas 6-18`) y `PerfilUsuarioRegistrationForm` (`líneas 20-23`).
  - Corregir `QuickStudentCreationForm` (`líneas 58-100`): validar `rut` con `validar_rut()`, eliminar comentarios engañosos sobre `is_staff` en profesores (`línea 133`) y garantizar `is_staff = tipo_usuario in ('administrativo', 'directivo')`.
  - En `MatriculaForm`, añadir campo `vinculo` (`Pupilo.VINCULO_CHOICES`) para soportar el vínculo formal apoderado-estudiante.
- [ ] En `apps/usuarios/views.py`:
  - Eliminar `registrar_usuario` (`líneas 91-123`) y su ruta en `usuarios/urls.py:30`.
  - Reemplazar `get_client_ip` (`líneas 33-40`) importando `core.network.get_client_ip` y aplicar bloqueo combinado por IP y por identificador normalizado.
  - Convertir `logout_usuario` (`líneas 268-270`) y `eliminar_usuario` (`líneas 721-760`) en `@require_POST`, protegiendo que un usuario no pueda eliminarse a sí mismo ni eliminar superusuarios si no es superusuario.
  - En `cambiar_password`, actualizar sesión (`update_session_auth_hash`) y limpiar `perfil.debe_cambiar_password = False` al guardar.
  - En `panel()` (`líneas 278-396`): eliminar el `ctx.update(...)` duplicado (`líneas 378-390`), desacoplar `es_profesor` de `user.is_staff` y redirigir explícitamente a `usuarios:panel_apoderado` cuando `perfil.tipo_usuario == 'apoderado'`.
  - En `matricular_alumno_administrativo` (`líneas 461-548`): validar RUT, usar `generar_password_temporal()`, marcar `debe_cambiar_password=True` tanto en estudiante como en apoderado nuevo, crear el registro `Pupilo.objects.get_or_create(apoderado=perfil_apod, estudiante=perfil_est, defaults={'vinculo': ...})` (`línea 533` comentada), y ofrecer descarga única de credenciales en memoria (`no-store`) o envío por correo si hay SMTP configurado.
  - Migrar `editar_usuario` y `eliminar_usuario` para recibir `<uuid:usuario_uuid>` (`PerfilUsuario.uuid`).
  - Eliminar cualquier `messages.error(request, f"... {str(e)}")` que filtre trazas internas (`líneas 107, 544`), loggeando en `logger.exception` y mostrando mensaje genérico seguro.
- [ ] En `apps/usuarios/admin.py` (`líneas 161-228`):
  - Validar cada RUT con `validar_rut()` (rechazando inválidos con mensaje claro en fila).
  - Reemplazar `password = rut_limpio[:6]` (`línea 187`) por `generar_password_temporal()`, marcar `debe_cambiar_password=True` y retornar CSV único en memoria (`no-store`, sanitizado contra CSV-Injection) al completar la importación.
- [ ] En `apps/usuarios/apoderado_views.py`, `mixins.py` y `urls.py`:
  - Migrar rutas `apoderado/pupilo/<int:estudiante_id>/...` a `<uuid:estudiante_uuid>/` (`PerfilUsuario.uuid`).
  - Actualizar `ApoderadoRequiredMixin` y `AccesoEstudianteMixin` (`mixins.py:48-106`) para validar por `estudiante__uuid`, capturar `ValueError`/`ValidationError` y reemplazar `user.is_staff` por `es_administrativo(user)`.
  - Crear `apps/usuarios/templates/usuarios/apoderado/sin_pupilos.html` (`apoderado_views.py:61`).
- [ ] Actualizar templates globales y de `usuarios`:
  - `templates/includes/navbar.html:14`: apuntar "Reglamentos" a `{% url 'documentos:documentos_list' %}`; `línea 19`: reemplazar enlace GET de logout por `<form method="post" action="{% url 'usuarios:logout' %}">{% csrf_token %}<button type="submit">...</button></form>`.
  - `templates/includes/modal_confirmacion.html`: reemplazar `<a id="modalConfirmacionBoton">` por un `<form method="post" id="modalConfirmacionForm">{% csrf_token %}<button type="submit" ...></button></form>` y usar `textContent` en lugar de `innerHTML` (`línea 52`) para erradicar XSS y mutaciones GET en toda la aplicación.
  - `apps/usuarios/templates/usuarios/panel.html`: corregir los 6 tags `{{ ... }}` partidos en múltiples líneas (`líneas 20-21, 177-180, 200-202, 263-264, 289-290, 341-342`) y cambiar `{% url 'calendario:calendario_usuario' %}` (`línea 102`) por `{% url 'calendario:mi_calendario' %}`.
  - `apps/usuarios/templates/usuarios/panel_profesor.html`: reemplazar el `3` hardcodeado (`línea 89`) por `{{ notificaciones.mensajes_no_leidos|default:0 }}`, eliminar la petición externa a `ui-avatars.com` (`línea 301`) por iniciales locales o foto de perfil, y corregir `bi bi- megaphone-fill` (`línea 328`) a `bi bi-megaphone-fill`.
  - `apps/usuarios/templates/usuarios/gestion_usuarios.html`: cambiar `?tipo=administrador` (`líneas 56-57`) por `?tipo=administrativo`, eliminar interpolación insegura en `onclick="..."` (`líneas 139, 158`) usando atributos `data-*` y listeners JS con `confirmarEliminar(...)` apuntando a `<uuid:usuario_uuid>` vía `POST`.
  - Corregir tags partidos en `apoderado/panel_apoderado.html:44-45`, `apoderado/notas_pupilo.html:11-12`, `apoderado/asistencia_pupilo.html:11-12` (y separar estado `'justificado'` en líneas 85-92) y `apoderado/resumen_pupilo.html:32-33,60,63` (eliminar expresión inválida `>= 85|yesno`).
- [ ] Actualizar `apps/usuarios/tests/test_login.py` y `apps/usuarios/tests/test_import.py` (corregir línea 49 `assertEqual(user.perfil.tipo_usuario, 'estudiante')`, usar RUT válido en tests y verificar `debe_cambiar_password=True` + bloqueo de `/usuarios/registrar/`).

#### c. Base de Datos y Migraciones
- Sin cambios de esquema ni migraciones (`debe_cambiar_password` fue agregado en Sprint 1B).

#### d. Criterios de Aceptación Binarios para `agy` (Definition of Done)
1. `python manage.py check` -> `0 issues`.
2. Compilación de 100% de templates de `templates/` y `apps/usuarios/` -> 0 `TemplateSyntaxError` y 0 `NoReverseMatch`.
3. `python -m pytest apps/usuarios/tests/ -q` -> 100% aprobado, validando:
   - `GET/POST /usuarios/registrar/` responde `404`.
   - `GET /usuarios/logout/` y `GET /usuarios/eliminar/.../` devuelven `405`.
   - Usuario con `debe_cambiar_password=True` queda forzado a `usuarios:cambiar_password` hasta cambiarla; superusuario sin `PerfilUsuario` accede a `/admin/` sin error `RelatedObjectDoesNotExist`.
   - Matrícula rápida crea el vínculo `Pupilo` y entrega credenciales mediante token único `usuarios:descargar_credenciales` (`Cache-Control: no-store`, segundo intento retorna `404`, otro operador recibe `404`).
   - `profesor` tiene `is_staff=False` y no puede acceder a vistas administrativas.
4. Verificación estática: 0 ocurrencias de `rut_limpio[:6]`, `ui-avatars.com`, `calendario:calendario_usuario`, `innerHTML` en `modal_confirmacion.html`.
5. Veredicto en `BITACORA_REVISION_AGY.md`: `APROBADO` con **0 `CRÍTICO` y 0 `ALTO`**.

#### e. Trampas y Dependencias Críticas
- **Compatibilidad de `modal_confirmacion.html` con otras apps:** Como `modal_confirmacion.html` pasa de `<a href>` (`GET`) a `<form method="post">`, mantener exactamente la firma JS `confirmarAccion(mensaje, url, tipo, textoBoton)` y `confirmarEliminar(mensaje, url)`. Las vistas destructivas de `academico`, `documentos` y `administrativo` que aún aceptan `GET` seguirán funcionando temporalmente con el `POST` del modal hasta que en Sprints 3A, 3B y 4 se cierren con `@require_POST`.
- **RUTs de prueba inválidos:** Al activar `validar_rut()` en importación y matrícula rápida, los tests que usaban RUTs ficticios matemáticamente inválidos deben usar RUTs válidos módulo 11 (ej. `11.111.111-1` es válido en módulo 11 chileno, `22.222.222-2` es válido, `12.345.678-5` es válido; verificar antes de escribir tests).

---

### Sprint 2B — Notificaciones Internas Seguras, XSS Global, `core` y `calendario`

#### a. Objetivo y Frontera Estricta de Archivos
Resolver la colisión residual de `/api/notificaciones/`, erradicar las mutaciones GET y el XSS vía `innerHTML` en `base.html`, cachear `context_processors.py`, completar de forma acotada el formulario `contacto`, validar `configuracion_sistema`, eliminar el N+1 y fallo de filtro en `calendario` y dotar al calendario de modal funcional de creación vía `POST` + CSRF.

- **Modificar:**
  - `apps/core/urls.py`
  - `apps/core/views.py`
  - `apps/core/context_processors.py`
  - `apps/core/models.py` (únicamente invalidación de caché en `ConfiguracionAcademica.save()`; sin cambios de campos)
  - `apps/core/templates/core/contacto.html`
  - `apps/core/templates/core/configuracion_sistema.html`
  - `templates/base.html`
  - `templates/admin/includes/fieldset.html`
  - `apps/calendario/urls.py`
  - `apps/calendario/views.py`
  - `apps/calendario/models.py` (únicamente `to_fullcalendar()` retornando `str(self.uuid)` en lugar de `self.id`)
  - `apps/calendario/templates/calendario/calendario.html`
  - `apps/core/tests.py`
  - `apps/calendario/tests.py`
- **Eliminar:** Ninguno.
- **PROHIBIDO TOCAR:** Migraciones, apps `academico`, `administrativo`, `tareas`, `documentos`, `comunicacion`, `mensajeria`, `usuarios`.

#### b. Checklist Técnico Accionable
- [ ] En `apps/core/urls.py` y `apps/core/views.py`:
  - Renombrar y asegurar las rutas JSON internas de notificaciones:
    - `notificaciones/json/` (`@login_required`, `@require_GET`, `name='notificaciones_json'`)
    - `notificaciones/<uuid:notificacion_uuid>/leer/` (`@login_required`, `@require_POST`, `name='marcar_notificacion_leida'`)
    - `notificaciones/leer-todas/` (`@login_required`, `@require_POST`, `name='marcar_todas_leidas'`)
  - En `notificaciones_json`: construir el queryset base ordenado (`Notificacion.objects.filter(usuario=request.user).order_by('-created_at')`), calcular `no_leidas` (`Notificacion.no_leidas_count(request.user)` o `.filter(leida=False).count()`) **ANTES** de aplicar el slice `[:20]` (evitando `AssertionError: Cannot filter a query once a slice has been taken`), devolver `str(n.uuid)` como identificador y validar `n.url` permitiendo solo rutas internas seguras que inicien con `/` y no con `//` (descartando `javascript:`, `data:`, etc.).
- [ ] En `templates/base.html:468-552`:
  - Pasar el patrón de URL de lectura en atributo HTML `data-leer-url-template="{% url 'marcar_notificacion_leida' '00000000-0000-0000-0000-000000000000' %}"` junto con `{% url 'notificaciones_json' %}` y `{% url 'marcar_todas_leidas' %}`, reemplazando en JavaScript el UUID nulo por `n.uuid` (evita `NoReverseMatch` contra `<uuid:notificacion_uuid>` y evita rutas hardcodeadas).
  - Reemplazar toda construcción con `innerHTML` (`líneas 489-525`) por creación programática de elementos DOM (`document.createElement`) y asignación mediante `textContent`, validando `url` relativa segura.
  - Enviar peticiones de marcado de lectura mediante `fetch(..., { method: 'POST', headers: { 'X-CSRFToken': getCookie('csrftoken') } })`.
  - Reducir la frecuencia de polling a 120 segundos y pausarlo automáticamente cuando `document.hidden === true` (reanudando con evento `visibilitychange`).
- [ ] En `templates/admin/includes/fieldset.html:45`: retirar `|safe` del texto de ayuda de campo (renderizar texto escapado o `|linebreaksbr`).
- [ ] En `apps/core/views.py` y `core/templates/core/contacto.html`:
  - Conectar `contacto(request)` a `mensajeria.forms.ContactoColegioForm`, aplicar rate limit por IP (usando `core.network.get_client_ip` + `cache`, máx. 5 envíos/hora), guardar en `ContactoColegio` (asociando `request.user` si autenticado) y enviar notificación por email a `settings.INSTITUCION_INFO['email']` usando `send_mail(..., fail_silently=True)` con registro en log si falla SMTP.
  - Actualizar `contacto.html` para renderizar `form` y errores de validación reales (`email` -> `correo` o compatibilidad explícita en campos).
- [ ] En `apps/core/views.py` (`configuracion_sistema`, `líneas 29-58`):
  - Reemplazar check manual `is_staff` por `@administrativo_required`.
  - Validar que `anio` sea entero entre `2000` y `2100` y `semestre` esté en `('1', '2')`, rechazando entradas inválidas con mensaje de error sin lanzar 500.
- [ ] En `apps/core/context_processors.py` y `apps/core/models.py`:
  - Cachear `ConfiguracionAcademica.get_actual()` en `cache` (clave `'core:config_academica'`, TTL 300s) e invalidar la clave dentro de `ConfiguracionAcademica.save()`.
  - Cachear `total_no_leidos` de mensajería por usuario (clave `f'mensajeria:no_leidos:{request.user.id}'`, TTL 60s), evitando ejecutar `COUNT(*)` en cada render HTML.
- [ ] En `apps/calendario/views.py`, `models.py`, `urls.py` y `calendario.html`:
  - Extraer helper de filtro de rango `start`/`end` y aplicarlo **también** a `eventos_curso` (corrige el bug de `línea 83` donde `eventos | eventos_curso` ignoraba el rango) y a las consultas de `Tarea`.
  - Añadir `.select_related('asignatura', 'curso')` en las consultas de `Tarea` (líneas 86 y 121) eliminando el N+1 en líneas 107 y 136-137.
  - Usar `reverse('tareas:entregar_tarea', args=[tarea.id])` (línea 104) y `reverse('tareas:ver_entregas', args=[tarea.id])` (corrigiendo el enlace roto `/tareas/ver-entregas/{tarea.id}/` de línea 133).
  - En `crear_evento` (`líneas 150-178`): usar `@administrativo_required` + `@require_POST` (eliminar `from django.views.decorators.csrf import csrf_exempt` línea 157), validar `titulo` no vacío, `tipo` válido en `Evento.TIPO_CHOICES`, parsear fechas `YYYY-MM-DD`, validar `fecha_fin >= fecha_inicio` y devolver JSON sin `str(e)` crudo.
  - En `calendario.html`: pasar `es_admin_calendario` en el contexto de `calendario_publico`/`calendario_usuario` (sin depender de `user.is_staff` en template ni acceder sin guarda a `request.user.perfil` en línea 74), e implementar el modal `#modalNuevoEvento` (`línea 58`) enviando `POST` JSON con `X-CSRFToken` a `{% url 'calendario:crear_evento' %}`.

#### c. Base de Datos y Migraciones
- Sin cambios de esquema ni migraciones (`ConfiguracionAcademica` y `Evento` conservan exactamente sus columnas).

#### d. Criterios de Aceptación Binarios para `agy` (Definition of Done)
1. `python manage.py check` -> `0 issues`.
2. `python -m pytest apps/core/tests.py apps/calendario/tests.py -q` -> 100% aprobado, cubriendo:
   - `GET` a marcar notificación leída/todas devuelve `405`; `POST` con otro usuario devuelve `404`; `notificaciones_json` con > 20 notificaciones calcula `no_leidas` antes del slice sin `AssertionError`.
   - `templates/base.html` usa `data-leer-url-template` con UUID nulo reemplazado en JS (0 `NoReverseMatch` y 0 rutas hardcodeadas).
   - `POST /contacto/` persiste en `ContactoColegio` y aplica rate limit.
   - `POST /configuracion/` con `anio='abc'` no lanza `500`.
   - `calendario:eventos_json` respeta `start`/`end` para `eventos_curso`, usa `select_related` y devuelve URLs válidas de tareas.
   - `calendario:crear_evento` rechaza a profesores (`403`/redirect) y `GET` (`405`), y crea evento válido por `POST`.
3. Verificación en `templates/base.html`: 0 usos de `innerHTML` en notificaciones, 0 llamadas a `/api/notificaciones/`.
4. Veredicto en `BITACORA_REVISION_AGY.md`: `APROBADO` con **0 `CRÍTICO` y 0 `ALTO`**.

#### e. Trampas y Dependencias Críticas
- **Acoplamiento temporal con rutas de `tareas`:** En Sprint 2B `tareas/urls.py` todavía espera `<int:tarea_id>`; por eso `calendario/views.py` debe usar `reverse(..., args=[tarea.id])` ahora y actualizarse a `tarea.uuid` dentro del Sprint 3B cuando `tareas/urls.py` migre a UUID.
- **Nombre de campo en `ContactoColegioForm`:** Verificar que el `POST` de `core/templates/core/contacto.html` coincida con los campos reales de `ContactoColegioForm` (`nombre`, `correo`, `asunto`, `mensaje`; el template actual usa `name="email"` en línea 96 -> ajustarlo a `name="correo"` o usar `{{ form }}`).

---

### Sprint 3A — Núcleo Académico: Errores Fatales, IDOR Docente, CSRF y Optimización (`apps/academico/`)

#### a. Objetivo y Frontera Estricta de Archivos
Reparar todos los errores fatales de ejecución en `academico`, cerrar las brechas IDOR y de falta de autorización en asistencia/calificaciones/recursos/anotaciones, eliminar mutaciones vía `GET`, completar de forma acotada `incluir_apoderados`, migrar rutas a UUIDs públicos, corregir los templates con `TemplateSyntaxError`/lógica rota y eliminar los N+1 en vistas y servicios.

- **Modificar:**
  - `apps/academico/urls.py`
  - `apps/academico/forms.py`
  - `apps/academico/views.py`
  - `apps/academico/profesor_views.py`
  - `apps/academico/services.py`
  - `apps/academico/utils.py`
  - `apps/documentos/views.py` (únicamente actualizar línea 486 `reverse('academico:descargar_recurso', args=[rec.uuid])` para mantener consistencia inmediata)
  - Templates o vistas de otras apps (`usuarios`, `administrativo`, `templates/includes/`) donde la búsqueda global `Select-String "academico:"` encuentre tags `{% url 'academico:...' %}` o `reverse('academico:...')` cuyas rutas migren a UUID (autorizado modificar **exclusivamente** la línea de enlace/reverse afectado, prohibido alterar otra lógica)
  - Templates de `apps/academico/templates/academico/`: `registrar_notas_curso.html`, `estudiante_dashboard.html`, `anotaciones/lista_anotaciones.html`, `mis_cursos.html`, `profesor_gestionar_calificaciones.html`, `gestion_cursos.html`, `editar_curso.html`, `mis_asistencias.html`, `profesor_enviar_correos.html`, `profesor_mis_estudiantes.html`, `gestion_asignaturas.html`, `recursos/gestionar_recursos.html`, y cualquier otro template de `academico` que enlace URLs migradas a UUID
  - `apps/academico/tests/test_views.py`
  - `apps/academico/tests/test_validaciones.py`
  - `apps/academico/tests/test_verification_suites.py`
- **Eliminar:** Ninguno.
- **PROHIBIDO TOCAR:** `apps/academico/signals.py` (su desacople asíncrono con Celery pertenece a Sprint 5), modelos, migraciones, y lógica de negocio en otras apps (salvo la actualización exclusiva de líneas `{% url 'academico:...' %}` y `reverse('academico:...')` migradas a UUID).

#### b. Checklist Técnico Accionable
- [ ] **Migrar `apps/academico/urls.py` a UUIDs:**
  - `curso/<uuid:curso_uuid>/notas/`, `curso/<uuid:curso_uuid>/asistencia/`, `estudiante/<uuid:perfil_uuid>/`, `profesor/calificaciones/<uuid:perfil_uuid>/`, `profesor/asistencias/<uuid:curso_uuid>/`, `profesor/recursos/eliminar/<uuid:recurso_uuid>/`, `recursos/descargar/<uuid:recurso_uuid>/`, `anotaciones/crear/<uuid:perfil_uuid>/`, `anotaciones/historial/<uuid:perfil_uuid>/`, `gestion-cursos/editar/<uuid:curso_uuid>/`, `gestion-cursos/inscripciones/<uuid:curso_uuid>/`, `asignaturas/<uuid:asignatura_uuid>/editar/`, `asignaturas/<uuid:asignatura_uuid>/eliminar/`.
  - Ejecutar búsqueda global `Select-String "academico:"` en todo `apps/` y `templates/` para actualizar cada `{% url %}` y `reverse()` afectado.
- [ ] **Reparar errores fatales y bugs en `utils.py`, `views.py` y `forms.py`:**
  - `apps/academico/utils.py:112`: reemplazar `Asignatura.objects.filter(curso__inscripciones__estudiante=alumno)` por consulta válida vía `HorarioClases` (`Asignatura.objects.filter(horarioclases__curso__estudiantes__estudiante=alumno, horarioclases__curso__estudiantes__estado='activo').distinct()`).
  - `apps/academico/views.py:490` (`mis_asignaturas`): reemplazar `horario__curso__in=...` por `horarioclases__curso__in=...`.
  - `apps/academico/views.py:894` (`gestion_asignaturas`): crear `AsignaturaForm` en `academico/forms.py` exigiendo `nombre` y `codigo` único (validación case-insensitive) para evitar `IntegrityError` al crear la segunda asignatura.
  - `apps/academico/views.py:949-1029` (`mis_anotaciones`, `crear_anotacion`, `historial_anotaciones_estudiante`): reemplazar `'core:home'` por `'home'` y proteger acceso a `getattr(request.user, 'perfil', None)`.
- [ ] **Cerrar IDOR, desacoplar `is_staff` y asegurar archivos/mutaciones:**
  - Reemplazar todos los checks manuales de `is_staff` en `views.py` y `profesor_views.py` por `usuarios.permissions` (`es_administrativo`, `es_profesor`, `profesor_tiene_curso`).
  - Validar `profesor_tiene_curso(request.user, curso)` (o `es_administrativo`) en `tomar_asistencia`, `registrar_notas_curso`, `registro_asistencias`, `gestionar_calificaciones`, `crear_anotacion`, `historial_anotaciones_estudiante`, `detalle_estudiante` y `subir_recurso`.
  - En `subir_recurso` (`profesor_views.py:568-600`): exigir `@profesor_required` + `@require_POST`, validar pertenencia del `curso`, validar archivo con `core.storage.validar_archivo_subido(..., max_bytes=10*1024*1024, extensiones_permitidas=EXTENSIONES_DOCUMENTOS)`.
  - En `descargar_recurso` (`profesor_views.py:611-629`): usar `core.storage.servir_archivo_protegido(recurso.archivo)`.
  - En `eliminar_recurso` (`profesor_views.py:603-608`) y `eliminar_asignatura` (`views.py:924-941`): exigir `@require_POST` y actualizar los botones/modales en templates.
- [ ] **Corregir notas, correos masivos y N+1:**
  - `gestionar_calificaciones` (`profesor_views.py:174-284`): obtener semestre activo desde `ConfiguracionAcademica.get_actual().semestre_actual` o parámetro validado (`'1'/'2'`), envolver en `transaction.atomic()` y validar `nota` entre `1.0` y `7.0`.
  - `enviar_correos` (`profesor_views.py:287-383`): filtrar `destinatarios` únicamente dentro de estudiantes matriculados en `cursos_profesor` (cierra IDOR); implementar `incluir_apoderados` consultando `Pupilo.objects.filter(estudiante__user_id__in=estudiantes_ids).select_related('apoderado__user')`; extraer el envío a `AcademicoService.enviar_correos_curso(...)` usando `EmailMessage`/`send_mass_mail` seguro.
  - `importar_estudiantes` (`views.py:683-778`): exigir `@administrativo_required` y redirigir a `administrativo:carga_masiva_estudiantes` (unificando el flujo antes de Sprint 4 para no mantener un segundo importador CSV roto sin atomicidad).
  - Optimizar N+1 en `dashboard_profesor` (`views.py:220-237`), `detalle_estudiante` (`views.py:647-674`), `gestion_cursos` (`annotate(num_estudiantes=Count('estudiantes', filter=Q(estudiantes__estado='activo')))`) y `AcademicoService.obtener_asistencia_curso` (`services.py`: 1 query con `Count('id', filter=Q(...))`).
- [ ] **Corregir templates de `academico`:**
  - `registrar_notas_curso.html:42-43`: corregir `{% if %}` partido y espacios alrededor de `==`.
  - `estudiante_dashboard.html:13-14,77-78,291-292`: unir tags `{{ ... }}` y eliminar los 2 `</div>` sobrantes.
  - `anotaciones/lista_anotaciones.html:63-67,72-73`, `mis_cursos.html:45-47`, `profesor_gestionar_calificaciones.html:26-27,40-41,45-46`: unir tags `{{ ... }}` partidos.
  - `gestion_cursos.html:38`: usar `curso.num_estudiantes` (anotado) o `curso.estudiantes.count`.
  - `editar_curso.html:28-38`: restringir opciones de nivel a `('1', '1° Medio')` .. `('4', '4° Medio')` alineadas con `Curso.NIVEL_CHOICES`.
  - `mis_asistencias.html:121,134,146,159`: usar porcentajes reales calculados en la vista en lugar de conteos brutos como `width: {{ ... }}%`.
  - `profesor_enviar_correos.html:53,68`: eliminar `estudiante.cursos_inscrito.first` dentro del loop usando mapa precargado en la vista.

#### c. Base de Datos y Migraciones
- Sin cambios de esquema ni migraciones.

#### d. Criterios de Aceptación Binarios para `agy` (Definition of Done)
1. `python manage.py check` -> `0 issues`.
2. Compilación de 100% de templates de `apps/academico/` -> 0 `TemplateSyntaxError` y 0 `NoReverseMatch`.
3. `python -m pytest apps/academico/tests/ -q` -> 100% aprobado, incluyendo verificación de:
   - `profesor` no asignado al curso recibe rechazo al intentar tomar asistencia, subir recurso o ver/crear anotaciones.
   - `GET` a eliminar recurso o asignatura devuelve `405`.
   - Creación de 2 asignaturas distintas funciona sin `IntegrityError`.
   - `mis_asignaturas`, `generar_certificado_notas` / `utils.py` e historial de anotaciones ejecutan sin `FieldError` ni `NoReverseMatch`.
   - `enviar_correos` con `incluir_apoderados=on` incluye el correo del apoderado vinculado en `Pupilo`.
4. Veredicto en `BITACORA_REVISION_AGY.md`: `APROBADO` con **0 `CRÍTICO` y 0 `ALTO`**.

#### e. Trampas y Dependencias Críticas
- **Llamada cruzada desde `documentos/views.py:486`:** `material_estudio` invoca `reverse('academico:descargar_recurso', args=[rec.id])`. Al migrar esa ruta a `<uuid:recurso_uuid>` en Sprint 3A, debe actualizarse esa línea en `apps/documentos/views.py:486` simultáneamente o fallará `NoReverseMatch` al abrir `/documentos/material-estudio/`.
- **Tests existentes que crean `Curso` o llaman `tomar_asistencia`:** `apps/academico/tests/test_views.py:62-70` prueba `tomar_asistencia` sin haber asignado horario al profesor; actualizar ese test asignando `HorarioClases` al profesor y probando además el caso negativo de profesor ajeno al curso.

---

### Sprint 3B — Tareas y Documentos: Flujos Faltantes, Concurrencia y Descarga Protegida (`apps/tareas/`, `apps/documentos/`)

#### a. Objetivo y Frontera Estricta de Archivos
Completar los 3 templates faltantes de `tareas`, reemplazar la lectura cruda de `request.POST` por `ModelForm`s validados, proteger la concurrencia de entregas con `select_for_update()`, resolver el `KeyError: 'curso'` de `DocumentoForm`, cerrar el bypass de visibilidad documental sin perfil, convertir eliminaciones a `POST`, corregir `comunicado_padres`, migrar rutas a UUID y unificar descargas bajo `core.storage.servir_archivo_protegido()`.

- **Crear:**
  - `apps/tareas/forms.py`
  - `apps/tareas/templates/tareas/profesor/ver_entregas.html`
  - `apps/tareas/templates/tareas/profesor/calificar_entrega.html`
  - `apps/tareas/templates/tareas/estudiante/entregar_tarea.html`
  - `apps/documentos/templates/documentos/comunicados_list.html`
- **Modificar:**
  - `apps/tareas/models.py` (únicamente ajustar la lógica de fecha/hora local en `Tarea.esta_vencida`; prohibido alterar columnas o migraciones)
  - `apps/tareas/urls.py`
  - `apps/tareas/views.py`
  - `apps/tareas/templates/tareas/profesor/lista_tareas.html`
  - `apps/tareas/templates/tareas/profesor/crear_tarea.html`
  - `apps/tareas/templates/tareas/estudiante/mis_tareas.html`
  - `apps/tareas/tests.py`
  - `apps/calendario/views.py` (únicamente actualizar `reverse` de `tareas:entregar_tarea` y `tareas:ver_entregas` de `tarea.id` a `tarea.uuid`)
  - `apps/documentos/urls.py`
  - `apps/documentos/forms.py`
  - `apps/documentos/views.py`
  - `apps/documentos/templates/documentos/gestion_documentos.html`
  - `apps/documentos/templates/documentos/documentos_list.html`
  - `apps/documentos/templates/documentos/documento_detalle.html`
  - `apps/documentos/templates/documentos/material_estudio.html`
  - `apps/documentos/templates/documentos/gestion_categorias.html`
  - `apps/documentos/tests.py`
  - Templates o vistas de otras apps donde la búsqueda global encuentre tags `{% url 'tareas:...' %}` / `{% url 'documentos:...' %}` o `reverse(...)` migrados a UUID (modificar **exclusivamente** la línea del enlace/reverse afectado)
- **Eliminar:** Ninguno.
- **PROHIBIDO TOCAR:** Cambios de columnas/campos o migraciones en modelos, `academico`, `usuarios`, `comunicacion`, `mensajeria`, `administrativo` (salvo actualización estricta de líneas `{% url %}`/`reverse` si surgieran referencias cruzadas a rutas migradas a UUID).

#### b. Checklist Técnico Accionable
- [ ] **Módulo `tareas` (`apps/tareas/`):**
  - En `apps/tareas/models.py` (`Tarea.esta_vencida`, `líneas 81-83`): reemplazar `date.today()` por `timezone.localdate()` y, cuando `self.hora_limite` esté configurada, evaluar en zona local `America/Santiago` mediante `timezone.localtime()` comparando fecha y hora (`ahora_local.date() > self.fecha_entrega` o `ahora_local.date() == self.fecha_entrega and ahora_local.time() > self.hora_limite`).
  - Crear `apps/tareas/forms.py`:
    - `TareaForm`: recibe `profesor`, restringe `curso` y `asignatura` únicamente a los asignados al profesor (`HorarioClases` o `profesor_jefe`), valida `puntaje_maximo > 0` y valida `archivo_adjunto` con `core.storage.validar_archivo_subido(..., max_bytes=10*1024*1024, extensiones_permitidas=EXTENSIONES_DOCUMENTOS)`.
    - `EntregaForm`: valida `archivo` obligatorio con `validar_archivo_subido(...)`.
    - `CalificarEntregaForm`: valida `puntaje` decimal con `0 <= puntaje <= entrega.tarea.puntaje_maximo`, `estado` en `Entrega.ESTADO_CHOICES` y `comentario_profesor`.
  - Migrar `apps/tareas/urls.py` a UUID:
    - `profesor/tarea/<uuid:tarea_uuid>/entregas/`, `profesor/entrega/<uuid:entrega_uuid>/calificar/`, `entregar/<uuid:tarea_uuid>/`, más rutas de descarga protegida `archivo/<uuid:tarea_uuid>/` (`descargar_adjunto_tarea`) y `entrega/<uuid:entrega_uuid>/descargar/` (`descargar_entrega`).
  - Actualizar `apps/calendario/views.py:104,133` usando `tarea.uuid` en `reverse(...)`.
  - En `apps/tareas/views.py`:
    - Reemplazar validación manual de rol por `usuarios.permissions` (`@profesor_required`, `@estudiante_required`).
    - `crear_tarea`: usar `TareaForm`, asignar `profesor=request.user`.
    - `ver_entregas`: validar `tarea.profesor == request.user` o `es_administrativo(request.user)`, usar `.select_related('estudiante', 'estudiante__perfil')`.
    - `calificar_entrega`: validar propiedad de la tarea, usar `CalificarEntregaForm`, registrar `fecha_revision=timezone.now()`.
    - `entregar_tarea`: verificar que el estudiante esté inscrito activo en `tarea.curso`; validar `if tarea.esta_vencida and not tarea.permite_entrega_tardia:` bloqueando la entrega; ejecutar creación/re-entrega dentro de `transaction.atomic()` con `Entrega.objects.select_for_update().filter(tarea=tarea, estudiante=request.user).first()` (usando `select_for_update()` plano sin `nowait=True` ni `skip_locked=True` para mantener compatibilidad con SQLite en tests Windows), recalculando `entrega_tardia = tarea.esta_vencida` en zona local `America/Santiago` en cada envío o re-envío.
    - Implementar `descargar_adjunto_tarea` y `descargar_entrega` validando autorización y delegando en `core.storage.servir_archivo_protegido(...)`.
  - Crear los 3 templates faltantes (`ver_entregas.html`, `calificar_entrega.html`, `entregar_tarea.html`) y corregir `lista_tareas.html:111,115` para preservar `&estado={{ estado_filtro }}` en la paginación y actualizar enlaces de descarga a las vistas protegidas.
- [ ] **Módulo `documentos` (`apps/documentos/`):**
  - `apps/documentos/forms.py`:
    - Agregar `'curso'` a `DocumentoForm.Meta.fields` (`líneas 13-25`, corrigiendo el `KeyError: 'curso'` en líneas 57-60 y 81).
    - Reemplazar `self.usuario.is_staff` (`línea 45`) por `es_administrativo(self.usuario)`.
    - Reemplazar validación manual de archivo en `clean_archivo()` (`líneas 87-105`) por `core.storage.validar_archivo_subido(..., max_bytes=10*1024*1024, extensiones_permitidas=EXTENSIONES_DOCUMENTOS)`.
  - `apps/documentos/urls.py`: migrar rutas de `Documento` a `<uuid:doc_uuid>` (`<uuid:doc_uuid>/`, `<uuid:doc_uuid>/descargar/`, `gestion/<uuid:doc_uuid>/eliminar/`); conservar `<int:pk>` en categorías (`CategoriaDocumento` no tiene PII).
  - `apps/documentos/views.py`:
    - Corregir bypass de visibilidad (`líneas 110-122`): cuando `request.user.is_authenticated` y `perfil is None`, restringir estrictamente a `visibilidad='publico'` (nunca omitir filtro).
    - Validar `?categoria=` con `if categoria.isdigit():` (`línea 133`) antes de filtrar por `categoria__id` (evita `ValueError` -> 500).
    - Convertir `eliminar_documento` (`líneas 43-55`) y `eliminar_categoria` (`líneas 78-94`) a `@require_POST` + `@administrativo_required`.
    - Eliminar código muerto `subir_documento` (`líneas 372-394`) y bloque comentado `examenes_calendario` (`líneas 281-335`).
    - Corregir `comunicado_padres` (`líneas 338-369`): reemplazar la unión `OR` defectuosa por intersección (`AND`) entre audiencia permitida (`dirigido_a`) y cursos del usuario (`Q(cursos_objetivo__isnull=True) | Q(cursos_objetivo__in=mis_cursos)`), usar `.distinct().prefetch_related('cursos_objetivo')`, paginar con `Paginator` y renderizar `documentos/comunicados_list.html`.
    - En `descargar_documento`: usar `F('descargar_count') + 1` atómico, registrar `core.network.get_client_ip(request)` en `HistorialDescargas` y servir con `core.storage.servir_archivo_protegido(documento.archivo)`.
    - En `material_estudio` (`líneas 396-503`): añadir `.select_related('curso', 'categoria', 'creado_por')` a `qs`, paginar resultados combinados, eliminar la lectura de `rec.archivo.size` en bucle desde disco y eliminar exposición directa de `archivo_url` a `/media/` (usar siempre `url_descarga` protegida).
  - Actualizar templates de `documentos`: cerrar `<td class="text-end">` y agregar acciones `POST` en `gestion_documentos.html:68-69`, actualizar enlaces UUID en `documentos_list.html`, `documento_detalle.html`, `material_estudio.html`, `gestion_categorias.html`, y crear `comunicados_list.html`.

#### c. Base de Datos y Migraciones
- Sin cambios de esquema ni migraciones (`Documento.uuid` ya fue agregado en Sprint 1B).

#### d. Criterios de Aceptación Binarios para `agy` (Definition of Done)
1. `python manage.py check` -> `0 issues`.
2. Compilación de 100% de templates de `apps/tareas/` y `apps/documentos/` -> 0 `TemplateSyntaxError` y 0 `NoReverseMatch`.
3. `python -m pytest apps/tareas/tests.py apps/documentos/tests.py apps/calendario/tests.py -q` -> 100% aprobado, cubriendo:
   - Flujo completo de `tareas`: profesor asignado crea tarea -> estudiante entrega -> profesor ve entregas y califica; profesor no asignado es rechazado; entrega tardía bloqueada si `permite_entrega_tardia=False` (evaluando fecha y `hora_limite` en `America/Santiago` vía `timezone.localtime()`); `select_for_update()` ejecuta sin `nowait`/`skip_locked` en SQLite Windows; puntaje fuera de rango rechazado; subida de `.svg`/`.html` rechazada.
   - Flujo completo de `documentos`: `DocumentoForm` instancia y guarda sin `KeyError`; usuario sin perfil solo ve documentos `'publico'`; `?categoria=abc` no lanza `500`; `comunicado_padres` no filtra comunicados ajenos; `GET` a eliminar documento/categoría devuelve `405`; descarga responde `FileResponse` / `X-Accel-Redirect` según configuración.
4. Veredicto en `BITACORA_REVISION_AGY.md`: `APROBADO` con **0 `CRÍTICO` y 0 `ALTO`**.

#### e. Trampas y Dependencias Críticas
- **Links de `calendario` hacia `tareas`:** Cambiar `tareas/urls.py` a `<uuid:tarea_uuid>` rompe `calendario/views.py` si no se actualizan en el mismo sprint las líneas `104` y `133` de `apps/calendario/views.py`.
- **`DocumentoForm` sin curso para profesores:** Si un profesor tiene `0` cursos asignados en `HorarioClases` o `profesor_jefe`, validar el caso vacío amigable en el formulario sin lanzar excepción.

---

### Sprint 3C — Comunicación y Mensajería: Confirmación de Lectura, Apoderados y Adjuntos Protegidos (`apps/comunicacion/`, `apps/mensajeria/`)

#### a. Objetivo y Frontera Estricta de Archivos
Reparar los filtros e interfaces rotas de `comunicacion`, restringir el acceso a `noticias_privadas`, completar de forma acotada `ConfirmacionLectura`, reparar los bugs críticos de `mensajeria` (`mensajeria_otro_participante`, nombres de grupos, `RateLimit` con IP real, filtro `adjunto`, polling HTML de 30s), habilitar mensajería para el rol `apoderado` y proteger los adjuntos bajo descarga autenticada con UUID.

- **Modificar:**
  - `apps/comunicacion/urls.py`
  - `apps/comunicacion/forms.py`
  - `apps/comunicacion/views.py`
  - `apps/comunicacion/templates/comunicacion/noticias_list.html`
  - `apps/comunicacion/templates/comunicacion/noticia_detalle.html`
  - `apps/comunicacion/templates/comunicacion/noticias_privadas.html`
  - `apps/comunicacion/templates/comunicacion/gestion_noticias.html`
  - `apps/comunicacion/templates/comunicacion/form_noticia.html`
  - `apps/comunicacion/tests.py`
  - `apps/mensajeria/models.py` (únicamente revisar/ajustar `clean()` y `puede_acceder()` si restringen `alumno` al rol `estudiante` e impiden operar al rol `apoderado`; prohibido alterar columnas o migraciones)
  - `apps/mensajeria/urls.py`
  - `apps/mensajeria/forms.py`
  - `apps/mensajeria/views.py`
  - `apps/mensajeria/templatetags/mensajeria_tags.py`
  - `apps/mensajeria/templates/mensajeria/conversacion_detail.html`
  - `apps/mensajeria/templates/mensajeria/conversaciones_list.html`
  - `apps/mensajeria/templates/mensajeria/mensajes_destacados.html`
  - `apps/mensajeria/templates/mensajeria/gestion_mensajeria.html`
  - `apps/mensajeria/tests.py`
  - Templates o vistas de otras apps donde la búsqueda global encuentre tags `{% url 'mensajeria:...' %}` o `reverse('mensajeria:...')` migrados a UUID (modificar **exclusivamente** la línea del enlace/reverse afectado)
- **Eliminar:** Ninguno.
- **PROHIBIDO TOCAR:** Cambios de columnas/campos o migraciones en modelos, `academico`, `usuarios`, `administrativo`, `tareas`, `documentos` (salvo actualización estricta de líneas `{% url %}`/`reverse` si surgieran referencias cruzadas a rutas migradas a UUID).

#### b. Checklist Técnico Accionable
- [ ] **Módulo `comunicacion` (`apps/comunicacion/`):**
  - `noticias_list` y `noticias_list.html:59-63`: poblar `<select name="categoria">` directamente desde `Noticia.CATEGORIAS` (`(clave, etiqueta)`) eliminando la incompatibilidad de mayúsculas/tildes.
  - `noticias_privadas` (`views.py:81-85`): aplicar control por rol: `profesor`, `administrativo` y `directivo` ven noticias internas incluyendo `categoria='consejo'`; `estudiante` y `apoderado` solo ven comunicados internos públicos/generales (excluyendo `'consejo'` y borradores privados administrativos).
  - `NoticiaForm` (`forms.py:4-20`): incluir `'urgente'` y `'requiere_confirmacion'`, y validar `portada` con `core.storage.validar_archivo_subido(..., max_bytes=5*1024*1024, extensiones_permitidas=EXTENSIONES_IMAGENES, solo_imagen=True)`.
  - Completar `ConfirmacionLectura` de forma acotada:
    - Agregar ruta `path('<int:pk>/confirmar/', views.confirmar_lectura, name='confirmar_lectura')` (`@login_required`, `@require_POST`).
    - Vista ejecuta `ConfirmacionLectura.objects.get_or_create(noticia=noticia, usuario=request.user)` y redirige con mensaje de confirmación.
    - Mostrar botón `POST` de confirmación cuando `noticia.requiere_confirmacion` en `noticia_detalle.html` / `noticias_privadas.html` y conteo en `gestion_noticias.html`.
  - Corregir `gestion_noticias.html:47` (`noticia.destacada` -> `noticia.destacado`) y reemplazar checks `is_staff` en `views.py:90,113,128,153,177` por `usuarios.permissions.es_administrativo`.
- [ ] **Módulo `mensajeria` (`apps/mensajeria/`):**
  - `apps/mensajeria/models.py`: revisar `Conversacion.clean()`, `Conversacion.puede_acceder()`, `Mensaje.clean()` y `limit_choices_to` en lógica de validación para asegurar que acepten tanto `estudiante` como `apoderado` en el participante `alumno` sin rechazar conversaciones legítimas de apoderados (sin cambiar columnas de BD ni generar migraciones).
  - `apps/mensajeria/templatetags/mensajeria_tags.py:13-18`: implementar `return` real en `mensajeria_otro_participante(conversacion, usuario)` retornando `conversacion.profesor` si `conversacion.alumno_id == getattr(usuario, 'id', None)` y `conversacion.alumno` en caso contrario (retornar `None` solo si argumentos inválidos).
  - `apps/mensajeria/views.py`:
    - `verificar_rol_mensajeria` (`líneas 22-27`): habilitar `['estudiante', 'apoderado', 'profesor']`.
    - Agregar helper `_profesores_de_apoderado(apoderado_user)` consultando `Pupilo` -> `InscripcionCurso` -> `HorarioClases` con `select_related`/`distinct`, permitiendo a apoderados iniciar y responder conversaciones con docentes de sus pupilos.
    - Eliminar los checks muertos `groups.filter(name="Alumno")` / `name="Profesor"` (`líneas 70-71`) determinando rol desde `perfil.tipo_usuario`.
    - En `profesor_redactar` (`líneas 216-222`): invocar `form.registrar_actividad(request=request)` tras guardar mensaje para hacer efectivo el rate limit.
    - En `mensajes_destacados` (`línea 498`): reemplazar `Q(adjunto__isnull=False)` por `Q(adjunto__isnull=False) & ~Q(adjunto='')` y reemplazar `is_staff` por `es_docente_o_admin`.
    - Invalidar caché `cache.delete(f'mensajeria:no_leidos:{receptor.id}')` al enviar mensaje y al marcar leído (`marcar_leido` y `conversacion_detail`).
    - En `gestion_mensajeria` (`líneas 551-567`): usar `@administrativo_required` e incluir `'recientes': Mensaje.objects.select_related('autor', 'receptor').order_by('-fecha_creacion')[:10]` en el contexto (`gestion_mensajeria.html:59`).
    - Agregar vista `descargar_adjunto` (`<uuid:mensaje_uuid>`) validando `mensaje.conversacion.puede_acceder(request.user)` o `es_administrativo(request.user)` y sirviendo vía `core.storage.servir_archivo_protegido(mensaje.adjunto)`.
  - `apps/mensajeria/forms.py`:
    - Reemplazar `'127.0.0.1'` hardcodeado (`líneas 123, 131, 252, 328, 341`) recibiendo `request` opcional en `__init__`/`registrar_actividad` y obteniendo la IP mediante `core.network.get_client_ip(request)`.
    - Validar adjuntos usando `core.storage.validar_archivo_subido(...)`.
  - `apps/mensajeria/urls.py` y templates:
    - Migrar rutas `conversacion/<int:conversacion_id>/...` y `mensaje/<int:mensaje_id>/` a `<uuid:conversacion_uuid>` y `<uuid:mensaje_uuid>`, añadiendo `adjunto/<uuid:mensaje_uuid>/descargar/`.
    - Corregir `conversacion_detail.html:192,353-356`: convertir el botón "Marcar como leído" en `<form method="post">` + CSRF; corregir `conversacion.get_contador_no_leidos` usando `{{ conversacion|mensajeria_no_leidos:request.user }}`; eliminar el polling cada 30s de `fetch(window.location.href)` (`líneas 424-444`) sustituyéndolo por actualización manual o fetch ligero solo si la pestaña está visible (`!document.hidden`) con intervalo >= 60s.
    - Actualizar enlaces de adjuntos en templates para usar `{% url 'mensajeria:descargar_adjunto' mensaje.uuid %}` en lugar de `mensaje.adjunto.url`.
- [ ] Actualizar `apps/comunicacion/tests.py` y `apps/mensajeria/tests.py` (adaptar llamadas de rutas a UUID y añadir pruebas de `ConfirmacionLectura`, `apoderado` en mensajería, `mensajeria_otro_participante`, `RateLimit` IP y descarga protegida).

#### c. Base de Datos y Migraciones
- Sin cambios de esquema ni migraciones (`Conversacion.uuid` y `Mensaje.uuid` fueron agregados en Sprint 1B).

#### d. Criterios de Aceptación Binarios para `agy` (Definition of Done)
1. `python manage.py check` -> `0 issues`.
2. Compilación de 100% de templates de `apps/comunicacion/` y `apps/mensajeria/` -> 0 `TemplateSyntaxError` y 0 `NoReverseMatch`.
3. `python -m pytest apps/comunicacion/tests.py apps/mensajeria/tests.py -q` -> 100% aprobado (26+ tests de mensajería + nuevos tests de comunicación).
4. Verificaciones específicas:
   - `mensajeria_otro_participante` retorna objeto `User` válido (nunca `None` en una conversación válida).
   - Apoderado puede listar conversaciones y enviar mensaje a profesor de su pupilo (validando `Conversacion.clean()`, `puede_acceder()` y `Mensaje.clean()`), pero es rechazado (`403`) si intenta escribir a un profesor sin relación con sus pupilos.
   - `noticias_privadas` oculta noticias `categoria='consejo'` a estudiantes/apoderados.
   - `confirmar_lectura` requiere `POST` (`GET` -> `405`) y registra `ConfirmacionLectura` idempotente.
   - Descarga de adjunto de mensajería por usuario ajeno a la conversación es rechazada (`403`/redirect).
5. Veredicto en `BITACORA_REVISION_AGY.md`: `APROBADO` con **0 `CRÍTICO` y 0 `ALTO`**.

#### e. Trampas y Dependencias Críticas
- **Suite existente de `apps/mensajeria/tests.py` (589 líneas):** Es la suite más grande del repo y probablemente construye URLs con `conversacion.id` o `mensaje.id`. Cada `reverse(...)` en `apps/mensajeria/tests.py` debe revisarse y migrarse a `.uuid` dentro de este mismo sprint.
- **`Conversacion` para apoderados:** El campo `Conversacion.alumno` en BD apunta a `auth.User`; en `Conversacion.puede_acceder(usuario)` ya funciona por igualdad `usuario == self.alumno or usuario == self.profesor`. Verificar que `_profesores_de_apoderado` permita abrir `Conversacion(alumno=apoderado_user, profesor=profesor_user)` sin asumir `tipo_usuario == 'estudiante'` en `NuevaConversacionForm`.

---

### Sprint 4 — Panel Administrativo, SAT O(1) y Servicio Único de Carga Masiva (`apps/administrativo/`)

#### a. Objetivo y Frontera Estricta de Archivos
Cerrar el acceso de profesores al panel administrativo, corregir el `NameError` en `gestion_cursos`, reescribir el Sistema de Alerta Temprana (`SAT`) de 9.000+ queries a agregación SQL O(1) cacheada, construir el servicio único y atómico de carga masiva Excel/CSV (`importers.py`) con validación real de RUT y entrega única de contraseñas aleatorias, corregir los bugs de paginación y conectar la exportación CSV real del dashboard.

- **Crear:**
  - `apps/administrativo/importers.py`
- **Modificar:**
  - `apps/administrativo/urls.py`
  - `apps/administrativo/views.py`
  - `apps/administrativo/services.py`
  - `apps/administrativo/forms.py`
  - `apps/academico/views.py` (únicamente en `importar_estudiantes`: delegar al servicio unificado o redirigir a `administrativo:carga_masiva_estudiantes` manteniendo `@administrativo_required`)
  - `apps/administrativo/templates/administrativo/dashboard.html`
  - `apps/administrativo/templates/administrativo/gestion_cursos.html`
  - `apps/administrativo/templates/administrativo/carga_masiva.html`
  - `apps/administrativo/templates/administrativo/carga_masiva_profesores.html`
  - `apps/administrativo/templates/administrativo/historial_actividad.html`
  - `apps/administrativo/templates/administrativo/monitor_recursos.html`
  - `apps/administrativo/tests.py`
- **Eliminar:** Ninguno.
- **PROHIBIDO TOCAR:** Modelos, migraciones, Dockerfiles, Nginx, `academico/signals.py`.

#### b. Checklist Técnico Accionable
- [ ] En `apps/administrativo/views.py` y `urls.py`:
  - Reemplazar `es_administrativo_check` (`línea 14`) usando exclusivamente `usuarios.permissions.es_administrativo` (prohibido autorizar por `user.is_staff` genérico).
  - Importar `Q` desde `django.db.models` para corregir el `NameError` en `gestion_cursos` (`líneas 69-74`).
  - Migrar rutas `cursos/editar/<int:pk>/` y `cursos/eliminar/<int:pk>/` a `<uuid:curso_uuid>/`, y convertir `curso_eliminar` en `@require_POST`.
  - Validar filtros numéricos en `historial_actividad` (`línea 471`) y `monitor_recursos` (`líneas 531, 540`) comprobando `.isdigit()` antes de convertir a `int`, evitando `ValueError` cuando la paginación pasa vacío o texto inválido.
  - Agregar endpoint `exportar_sat_csv` (`path('sat/exportar/', views.exportar_sat_csv, name='exportar_sat_csv')`) retornando CSV del SAT con `Cache-Control: no-store` y sanitización anti CSV-Injection.
  - Para la descarga única de credenciales recién generadas en carga masiva, reutilizar exclusivamente el helper `usuarios.services.guardar_credenciales_temporales(...)` y la ruta única `usuarios:descargar_credenciales` definida en Sprint 2A (prohibido duplicar endpoints de descarga de credenciales en `administrativo`).
- [ ] En `apps/administrativo/services.py`:
  - Reescribir `LiceoOSService.detectar_riesgo_academico()` (`líneas 38-93`):
    - Eliminar el bucle de 3 queries por alumno.
    - Calcular promedios anuales por `estudiante_id` en **1 query agregada** alineada con el ciclo de `InscripcionCurso` (`Calificacion.objects.filter(curso__año=anio_actual).values('estudiante_id').annotate(promedio=Avg('nota'))`).
    - Calcular conteo de asistencias y presentes por `estudiante_id` en **1 query agregada** (`Asistencia.objects.filter(fecha__year=anio_actual).values('estudiante_id').annotate(total=Count('id'), presentes=Count('id', filter=Q(estado='presente')))`).
    - Cruzar en memoria por `estudiante_id` sobre `InscripcionCurso.objects.filter(año=anio_actual, estado='activo').select_related('estudiante', 'estudiante__perfil', 'curso')`.
    - Cachear el resultado bajo clave `f'administrativo:sat:{anio_actual}'` con TTL 300s (y parámetro `forzar_refresco=False`).
  - En `registrar_evento` (`líneas 103-110`): reemplazar lectura manual de `HTTP_X_FORWARDED_FOR` por `core.network.get_client_ip(request)`.
- [ ] Crear `apps/administrativo/importers.py`:
  - Clase/funciones dedicadas `ImportadorMasivoService` para estudiantes y profesores soportando `.xlsx` (vía `openpyxl`, `read_only=True`) y `.csv` (`utf-8-sig`).
  - Límite explícito de filas por ejecución síncrona web de **100 a 150 filas máximo** por lote (evitando timeouts de Gunicorn por el costo de CPU del hashing PBKDF2 de Django; lotes mayores quedan preparados para encolarse en Celery en Sprint 5), validación previa de columnas requeridas (`RUT`, `Nombres`, `Apellidos`, `Email` y opcional `Curso`).
  - Validación real de cada RUT mediante `core.utils.validar_rut` y normalización con `formatear_rut`.
  - Precarga previa de `User` y `Curso` existentes en memoria (`in_bulk`) para evitar queries repetidas por fila.
  - Ejecución dentro de `transaction.atomic()` (con savepoints por fila inválida opcional o reporte estructurado de errores sin inflar falsamente `creados`).
  - Generación de contraseñas aleatorias vía `usuarios.services.generar_password_temporal()`, marcando `debe_cambiar_password=True` y publicando las credenciales mediante `usuarios.services.guardar_credenciales_temporales(...)` para descarga única en `usuarios:descargar_credenciales` (`no-store`).
  - Conectar `carga_masiva_estudiantes` y `carga_masiva_profesores` en `administrativo/views.py` (y redirigir `academico:importar_estudiantes`) a este servicio único.
- [ ] Actualizar templates de `administrativo`:
  - `dashboard.html`: eliminar `</div>` sobrante (`línea 241`), conectar botón `"Exportar"` a `{% url 'administrativo:exportar_sat_csv' %}`, eliminar el botón decorativo `"Compartir"`, y paginar/limitar alertas SAT mostradas en pantalla.
  - `historial_actividad.html:144,149-150,155` y `monitor_recursos.html:103-104,138,143-144,149`: unir tags `{{ ... }}` partidos y cambiar `&usuario={{ filtros.usuario }}` por `{{ filtros.usuario|default:'' }}` (y equivalentes para `tipo`, `profesor`, `curso`).
  - `carga_masiva.html:31` y `carga_masiva_profesores.html:32`: corregir la documentación UI falsa (eliminar referencia a "primeros 6 dígitos del RUT" e indicar que el sistema genera contraseñas temporales aleatorias descargables una sola vez y exige cambio en primer ingreso).
  - `gestion_cursos.html`: usar `<uuid:curso_uuid>` en acciones de edición y modal `POST` de eliminación.

#### c. Base de Datos y Migraciones
- Sin cambios de esquema ni migraciones.

#### d. Criterios de Aceptación Binarios para `agy` (Definition of Done)
1. `python manage.py check` -> `0 issues`.
2. Compilación de 100% de templates de `apps/administrativo/` -> 0 `TemplateSyntaxError` y 0 `NoReverseMatch`.
3. `python -m pytest apps/administrativo/tests.py -q` -> 100% aprobado, validando:
   - Usuario `profesor` autenticado recibe rechazo (`403`/redirect) en `/panel-administrativo/`.
   - `gestion_cursos/?q=1` funciona sin `NameError`.
   - `historial_actividad/?usuario=None` y `monitor_recursos/?curso=abc` responden `200` sin `ValueError`.
   - `LiceoOSService.detectar_riesgo_academico()` con 25 alumnos ejecuta `<= 5` queries SQL totales (`assertNumQueries`) y alinea `Calificacion` por `curso__año=anio_actual` junto con `InscripcionCurso(año=anio_actual)`.
   - Carga masiva de estudiantes y profesores rechaza RUTs inválidos, aplica el tope síncrono de `100-150` filas, crea usuarios con `debe_cambiar_password=True`, no infla `creados` ante duplicados y entrega CSV `no-store` con contraseñas temporales aleatorias vía `usuarios:descargar_credenciales`.
   - `GET` a `curso_eliminar` devuelve `405`.
4. Veredicto en `BITACORA_REVISION_AGY.md`: `APROBADO` con **0 `CRÍTICO` y 0 `ALTO`**.

#### e. Trampas y Dependencias Críticas
- **Contaminación de caché SAT en tests:** Si `detectar_riesgo_academico()` cachea resultados por 300s, limpiar `cache.clear()` en `setUp`/`tearDown` de los tests o invalidar la clave `administrativo:sat:{anio}` al registrar notas/asistencias.
- **No guardar contraseñas temporales en sesión sin expiración:** Si se almacenan temporalmente para el botón de descarga inmediata tras `POST`, guardarlas en `cache` bajo token UUID único de un solo uso (`cache.get` + `cache.delete` inmediato) con TTL máximo de 300s, nunca en BD ni en logs.

---

### Sprint 5 — Infraestructura de Producción, Escalabilidad Asíncrona y Nginx `X-Accel-Redirect`

#### a. Objetivo y Frontera Estricta de Archivos
Implementar la infraestructura productiva para miles de alumnos concurrentes (`PostgreSQL 15 + Redis 7 + Celery + Gunicorn gthread + Nginx`), desacoplar `academico/signals.py` y el envío masivo de correos hacia tareas Celery asíncronas (manteniendo ejecución síncrona determinista `CELERY_TASK_ALWAYS_EAGER=True` en el perfil local/test Windows), proteger `/media/` mediante `X-Accel-Redirect` en Nginx y eliminar contraseñas por defecto y CORS huérfano de despliegue.

- **Crear:**
  - `config/celery.py`
  - `apps/academico/tasks.py`
  - `apps/administrativo/tasks.py`
  - `apps/core/tasks.py`
- **Modificar:**
  - `config/__init__.py`
  - `config/settings.py` (añadir configuración Celery y `CELERY_TASK_ALWAYS_EAGER` para Windows dev/test)
  - `requirements.txt` (fijar `redis`, `django-redis`, `celery` con `==` compatibles con Python 3.14)
  - `apps/academico/signals.py`
  - `apps/academico/services.py` (agregar context manager/helper de lote para evitar cascada N+1 al guardar múltiples calificaciones)
  - `apps/academico/views.py` (usar cálculo batch en `registrar_notas_curso`)
  - `apps/academico/profesor_views.py` (encolar envío de correos con `enviar_correos_masivos_task.delay(...)` y usar batch en `gestionar_calificaciones`)
  - `apps/administrativo/views.py` (encolar refresco SAT y carga masiva en Celery cuando supere el tope síncrono de `100-150` filas, más endpoint/estado para recoger el token único de credenciales)
  - `Dockerfile`
  - `Dockerfile.prod`
  - `docker-compose.yml`
  - `docker-compose.prod.yml`
  - `docker/entrypoint.sh`
  - `docker/nginx.conf`
  - `docker/env.example`
- **Eliminar:** Ninguno.
- **PROHIBIDO TOCAR:** Modelos, migraciones, permisos, lógica de vistas no vinculadas a tareas Celery, templates HTML.

#### b. Checklist Técnico Accionable
- [ ] **Configurar Celery + Redis compatible con Windows local/test:**
  - Actualizar `requirements.txt` agregando versiones exactas (`==`) de `redis`, `django-redis` y `celery` verificadas para Python 3.14.
  - Crear `config/celery.py` cargando settings con prefijo `CELERY_` y `autodiscover_tasks()`.
  - Exportar `celery_app` en `config/__init__.py` (actualmente de 0 bytes).
  - En `config/settings.py`:
    - Configurar `CELERY_BROKER_URL = config('CELERY_BROKER_URL', default='')` y `CELERY_RESULT_BACKEND = config('CELERY_RESULT_BACKEND', default='')`.
    - Configurar `CELERY_TASK_ALWAYS_EAGER = TESTING or (DEBUG and not CELERY_BROKER_URL)` y `CELERY_TASK_EAGER_PROPAGATES = TESTING or DEBUG` para garantizar ejecución directa en Windows local y tests sin broker Redis levantado.
    - Configurar serialización estrictamente JSON (`CELERY_ACCEPT_CONTENT = ['json']`, `CELERY_TASK_SERIALIZER = 'json'`, `CELERY_RESULT_SERIALIZER = 'json'`).
- [ ] **Desacoplar `academico/signals.py` y tareas pesadas:**
  - Crear `apps/academico/tasks.py`:
    - `recalcular_promedios_estudiante_task(estudiante_id, curso_id=None)`: recalcula en una sola transacción atómica `InscripcionCurso.promedio` y `PerfilUsuario.promedio_general` usando lock de deduplicación en caché (`cache.add(...)`) para colapsar ráfagas.
    - `recalcular_promedios_lote_task(pares_estudiante_curso)`: recalcula promedios por lote tras carga masiva de notas en un curso.
    - `enviar_correos_masivos_task(asunto, mensaje, destinatarios_emails, remitente_email)`: envía correos en lote por SMTP reutilizando conexión (`get_connection()`).
  - Crear `apps/administrativo/tasks.py` con:
    - `refrescar_cache_sat_task(anio=None)`
    - `procesar_carga_masiva_task(ruta_relativa, tipo_carga, operador_user_id, curso_id=None)`: procesa lotes que superen el tope síncrono web (`100-150` filas) leyendo el archivo guardado temporalmente dentro de la subcarpeta privada `MEDIA_ROOT/tmp_imports/` (bloqueada al público en Nginx), pasando únicamente la ruta relativa a Celery, eliminando obligatoriamente el archivo temporal en un bloque `finally:`, publicando el resultado y el token único en caché compartida vía `usuarios.services.guardar_credenciales_temporales(operador_user_id, ...)` para descarga en `usuarios:descargar_credenciales`.
  - Crear `apps/core/tasks.py` con `enviar_email_contacto_task(asunto, cuerpo, destinatario)` para no bloquear `/contacto/`.
  - En `apps/academico/signals.py`: usar `threading.local()` / context manager `desactivar_recalculo_signal()` durante cargas en lote (`registrar_notas_curso`, `gestionar_calificaciones`) y fuera de lote delegar con `transaction.on_commit(lambda: recalcular_promedios_estudiante_task.delay(...))`.
  - Conectar `profesor_views.enviar_correos` a `enviar_correos_masivos_task.delay(...)` (en `ALWAYS_EAGER=True` en dev/test se ejecuta al instante sin cambiar comportamiento en tests).
- [ ] **Endurecer Dockerfiles, Compose y Entrypoint:**
  - `Dockerfile` y `Dockerfile.prod`: fijar `FROM python:3.14-slim` (aplicando el fallback documentado en Sección 1.2 a `python:3.12-slim` o `python:3.13-slim` si alguna dependencia de `requirements.txt` carece de wheel compatible en `3.14-slim`), renombrar usuario no-root a `liceo` (retirar branding residual `schoolar`), mantener `curl` para healthcheck.
  - `docker-compose.yml`: agregar servicio `redis:7-alpine` para desarrollo Docker, alinear credenciales por env/ejemplo sin secretos fijos en producción.
  - `docker-compose.prod.yml`: agregar servicios `redis:7-alpine` (con `healthcheck`, `requirepass` vía `${REDIS_PASSWORD}` y política `maxmemory-policy allkeys-lru`), `celery_worker` (`celery -A config worker -l info --concurrency=4`) y `celery_beat` (si aplica tareas periódicas) compartiendo `app-network`, `env_file: .env.prod` y `media_volume`.
  - `docker/entrypoint.sh`:
    - Eliminar fallback inseguro `'${SUPERUSER_PASSWORD:-admin123}'` (`línea 74`): si `CREATE_SUPERUSER=true`, exigir que `SUPERUSER_PASSWORD` exista y tenga longitud >= 12 o abortar con error explícito; nunca crear cuentas con claves débiles.
    - Permitir arranque limpio también cuando el comando pasado al contenedor sea Celery (no ejecutar `migrate`/`collectstatic` duplicados si el `CMD` es `celery`).
    - Cambiar Gunicorn a `--worker-class gthread --workers ${GUNICORN_WORKERS:-4} --threads ${GUNICORN_THREADS:-4} --timeout 60`.
- [ ] **Endurecer `docker/nginx.conf`:**
  - Eliminar el bloque completo `location /api/` (`líneas 87-105`, incluyendo los headers CORS reflejados con `$http_origin`).
  - Reemplazar `location /media/` (`líneas 80-84`):
    - Bloquear acceso público directo en `location /media/ { return 403; }` (esto cubre también `tmp_imports/`).
    - Permitir exclusivamente portadas públicas en `location /media/noticias/ { alias /var/www/media/noticias/; expires 7d; add_header X-Content-Type-Options "nosniff" always; }` restringido a imágenes.
    - Crear `location /protected-media/ { internal; alias /var/www/media/; add_header X-Content-Type-Options "nosniff" always; }` para servir descargas autorizadas vía `X-Accel-Redirect` desde Django.
  - Configurar `client_max_body_size 15M;` y cabeceras de seguridad reales: `X-Frame-Options "DENY" always;`, `X-Content-Type-Options "nosniff" always;`, `Referrer-Policy "strict-origin-when-cross-origin" always;`, y una **CSP de transición** (`Content-Security-Policy`) compatible con los CDNs actuales del proyecto (Bootstrap, Font Awesome, Bootstrap Icons, FullCalendar, Chart.js, Google Fonts) y `'unsafe-inline'` temporal para no romper los scripts inline existentes antes del futuro rediseño visual.
  - Ajustar rate limiting Nginx en `location = /usuarios/login/` y `location = /contacto/`.
  - Actualizar `docker/env.example` con `REDIS_PASSWORD`, `CELERY_BROKER_URL`, `GUNICORN_THREADS`.

#### c. Base de Datos y Migraciones
- Sin cambios de esquema ni migraciones.

#### d. Criterios de Aceptación Binarios para `agy` (Definition of Done)
1. `python manage.py check` -> `0 issues`.
2. `python -m pytest -q` en Windows (usando `CELERY_TASK_ALWAYS_EAGER=True`) -> 100% aprobado sin requerir Redis activo en Windows.
3. Validación de guardado masivo de calificaciones (`assertNumQueries`) y carga masiva asíncrona (> 150 filas): guardar 30 notas de un curso en lote no dispara 30 recálculos individuales en cascada; `procesar_carga_masiva_task` elimina el archivo en `MEDIA_ROOT/tmp_imports/` dentro de `finally:` incluso ante error y publica token único en caché.
4. Validación estática de infraestructura:
   - `Dockerfile` y `Dockerfile.prod` usan `python:3.14-slim` (o fallback documentado `3.12-slim`/`3.13-slim` compatible con Django 6.0) y usuario no-root `liceo`.
   - `docker/entrypoint.sh` no contiene `admin123` ni contraseñas por defecto.
   - `docker/nginx.conf` contiene `location /protected-media/` con `internal;`, bloquea `/media/` privado (incluyendo `tmp_imports/`) con `403`, incluye `Content-Security-Policy` de transición compatible con los CDNs vigentes, y no contiene `location /api/` ni `Access-Control-Allow-Origin $http_origin`.
   - `docker-compose.prod.yml` declara `postgres`, `redis`, `web`, `celery_worker` y `nginx`.
   - Si Docker Compose CLI está disponible, `docker compose -f docker-compose.prod.yml config -q` valida sin errores de sintaxis.
5. Veredicto en `BITACORA_REVISION_AGY.md`: `APROBADO` con **0 `CRÍTICO` y 0 `ALTO`**.

#### e. Trampas y Dependencias Críticas
- **Compatibilidad de Celery con Python 3.14:** Verificar al fijar versiones en `requirements.txt` que `celery`, `kombu`, `redis`, `django-redis`, `psycopg2-binary` y `xhtml2pdf` instalen y arranquen sin errores en `python:3.14-slim`; si alguna falla por ausencia de wheel, aplicar el fallback de Sección 1.2 a `python:3.12-slim` o `python:3.13-slim`.
- **Escalado horizontal multi-nodo (nota futura):** El volumen compartido `media_volume` entre `web`, `celery_worker` y `nginx` soporta perfectamente un despliegue single-host de alta concurrencia para miles de alumnos; si en el futuro se despliegan múltiples nodos físicos/VMs independientes, deberá migrarse a Object Storage (S3/MinIO) fuera de este plan.

---

### Sprint 6 — Cobertura Integral de Tests, Auditoría de Seguridad Automatizada y Certificación Pre-Rediseño

#### a. Objetivo y Frontera Estricta de Archivos
Eliminar el déficit de cobertura en todas las apps vivas (`administrativo`, `calendario`, `documentos`, `tareas`, además de ampliar `core`, `comunicacion`, `usuarios`, `academico` y `mensajeria`), construir una suite automatizada de seguridad OWASP, rendimiento (`assertNumQueries`) y compilación de templates/URLs, y certificar el repositorio para habilitar el rediseño visual.

- **Crear / Ampliar (exclusivamente archivos de tests):**
  - `apps/administrativo/tests.py`
  - `apps/calendario/tests.py`
  - `apps/documentos/tests.py`
  - `apps/tareas/tests.py`
  - `apps/core/tests.py`
  - `apps/core/tests_templates_and_security.py`
  - `apps/comunicacion/tests.py`
  - `apps/mensajeria/tests.py`
  - `apps/usuarios/tests/test_login.py`
  - `apps/usuarios/tests/test_import.py`
  - `apps/usuarios/tests/test_permissions_and_onboarding.py`
  - `apps/academico/tests/test_views.py`
  - `apps/academico/tests/test_validaciones.py`
  - `apps/academico/tests/test_verification_suites.py`
- **Eliminar:** Ninguno.
- **PROHIBIDO TOCAR:** Código de producción (`models.py`, `views.py`, `forms.py`, `services.py`, `settings.py`, templates HTML, Dockerfiles, Nginx). Si las pruebas descubren un bug real en código productivo, `agy` dictará `RECHAZADO` documentando el defecto para su corrección puntual previa al cierre.

#### b. Checklist Técnico Accionable
- [ ] **Cobertura por app viva (0 apps sin tests):**
  - `administrativo/tests.py`: KPIs, SAT con `assertNumQueries`, exportación CSV SAT (`no-store` y anti CSV-Injection), carga masiva `.xlsx` y `.csv` de estudiantes y profesores (RUT válido/inválido, duplicados, `debe_cambiar_password=True`, descarga única de credenciales), historial y monitor con query params malformados, rechazo a rol `profesor`.
  - `tareas/tests.py`: creación con `TareaForm` (bloqueo de curso ajeno), listado y preservación de `?estado=` en paginación, entrega por alumno inscrito vs rechazo a alumno ajeno, bloqueo de entrega tardía cuando `permite_entrega_tardia=False`, recálculo de `entrega_tardia` en re-entrega, calificación dentro/fuera de rango `puntaje_maximo`, descarga protegida de adjunto y entrega.
  - `documentos/tests.py`: `DocumentoForm` con `'curso'` (profesor ve solo sus cursos, admin ve todos), filtrado de visibilidad con/sin `PerfilUsuario`, `?categoria=` no numérico, `comunicado_padres` sin fuga `OR`, descarga protegida + incremento atómico `F('descargar_count')`, `material_estudio` paginado y `POST`-only en eliminaciones.
  - `calendario/tests.py`: `eventos_json` filtrando `start`/`end` también en `eventos_curso`, `assertNumQueries` sobre tareas, creación de evento `POST` con validación de fechas y rechazo a profesores/anónimos.
  - `core/tests.py`: `contacto` persistiendo en `ContactoColegio` + rate limit, `configuracion_sistema` validando año/semestre, notificaciones JSON (`GET` lista, `POST` leer individual por UUID, `POST` leer todas, aislamiento por usuario, rechazo `GET` -> `405`), invalidación de caché en `context_processors`.
  - `comunicacion/tests.py`: filtro por categoría de `Noticia.CATEGORIAS`, restricción de `noticias_privadas` (`consejo` oculto a estudiantes/apoderados), `ConfirmacionLectura` idempotente por `POST` y subida validada de `portada`.
  - `usuarios/tests/test_permissions_and_onboarding.py`: desacoplo `profesor` (`is_staff=False`) vs `administrativo` (`is_staff=True`), bloqueo `404` de `/usuarios/registrar/`, `ForcePasswordChangeMiddleware` en primer ingreso, matrícula rápida creando vínculo `Pupilo`, portal apoderado (con 0, 1 y múltiples pupilos usando `PerfilUsuario.uuid`, bloqueo IDOR entre apoderados), anti-spoofing `X-Forwarded-For` en `login`.
  - `academico/tests/`: `incluir_apoderados` en `enviar_correos`, cierre IDOR en `tomar_asistencia` / `subir_recurso` / `crear_anotacion` / `detalle_estudiante`, creación múltiple de asignaturas sin `IntegrityError`, generación PDF de certificado de notas e informe sin `FieldError`, `Calificacion` en 1.er y 2.º semestre con mismo `numero_evaluacion`.
  - `mensajeria/tests.py`: consolidación de pruebas de apoderado, `mensajeria_otro_participante`, `RateLimit` con IP real, re-save de `Mensaje` con adjunto sin `ValidationError`, descarga protegida de adjunto.
- [ ] **Suite transversal `apps/core/tests_templates_and_security.py`:**
  - Compilar dinámicamente el 100% de archivos `.html` bajo `templates/` y `apps/*/templates/` detectando cualquier `TemplateSyntaxError`.
  - Verificar ausencia de rutas con mutaciones destructivas en `GET` (retornan `405`).
  - Verificar `@override_settings(USE_X_ACCEL_REDIRECT=True)` en descargas protegidas (`documentos`, `academico`, `tareas`, `mensajeria`) comprobando cabecera `X-Accel-Redirect: /protected-media/...` y `X-Content-Type-Options: nosniff`.
  - Verificar rechazo de archivos maliciosos (`.svg`, `.html`, `.exe`) en los 4 módulos de carga.
  - Verificar protección anti CSV-Injection (`=cmd|...`, `+...`, `@...`) en descargas CSV.

#### c. Base de Datos y Migraciones
- Sin cambios de esquema ni migraciones.

#### d. Criterios de Aceptación Binarios para `agy` (Definition of Done)
1. `python manage.py check` -> `0 issues`.
2. `python manage.py makemigrations --check --dry-run` -> `No changes detected`.
3. Simulación de `manage.py check --deploy` en modo producción (con `DEBUG=False`, `SECRET_KEY` aleatoria de 60 chars, `DATABASE_URL` y flags productivos): **0 errores y 0 advertencias críticas/altas** (`W004, W008, W009, W012, W016, W018, W019` resueltas).
4. Ejecución completa de suite: `python -m pytest --cov=apps --cov-report=term-missing` -> **100% de tests en verde (0 fallos, 0 skips injustificados)** y **0 apps vivas sin tests**.
5. Búsquedas de auditoría en solo lectura sobre todo el repositorio:
   - 0 imports con prefijo `from apps.` o `import apps.`.
   - 0 usos de `is_staff` como autorización directa en vistas de negocio fuera de `usuarios/permissions.py`.
   - 0 ocurrencias de `innerHTML` no sanitizado con datos dinámicos en `templates/` y `apps/`.
   - 0 contraseñas hardcoded o fragmentos `rut[:6]` en código productivo.
6. Veredicto final en `BITACORA_REVISION_AGY.md`: **`APROBADO — LISTO PARA FASE DE REDISEÑO VISUAL`** (únicamente con 0 `CRÍTICO` y 0 `ALTO`).

#### e. Trampas y Dependencias Críticas
- **Pruebas `X-Accel-Redirect` en Windows:** En Windows local `USE_X_ACCEL_REDIRECT` es `False` por defecto; usar `@override_settings(USE_X_ACCEL_REDIRECT=True)` en el test específico para validar la cabecera Nginx sin depender de Linux/Docker.
- **No modificar código productivo dentro de Sprint 6:** Si durante el desarrollo de los tests aparece un bug remanente, detener el cierre del sprint y reportarlo en `BITACORA_REVISION_AGY.md` para remediación explícita antes de aprobar.

---

## 4. Matriz de Trazabilidad Completa (Cero Puntos Ciegos)

### 4.1 Los 13 Errores Fatales (`ANALISIS_COMPLETO_PROYECTO.md` — Sección 3.2)

| ID | Módulo | Ubicación Exacta en Origen | Error | Sprint que lo Resuelve | Mecanismo de Resolución |
|---|---|---|---|---|---|
| EF-01 | `academico` | `apps/academico/templates/academico/registrar_notas_curso.html:42-43` | `TemplateSyntaxError` | **Sprint 3A** | Unir etiqueta `{% if %}` en una línea y corregir espacios alrededor de `==`. |
| EF-02 | `usuarios` | `apps/usuarios/templates/usuarios/apoderado/resumen_pupilo.html:60,63` | `TemplateSyntaxError` | **Sprint 2A** | Reemplazar expresión inválida `>= 85\|yesno` por condicional Django válido (`{% if porcentaje_asistencia >= 85 %}`). |
| EF-03 | `usuarios` | `apps/usuarios/templates/usuarios/panel.html:102` | `NoReverseMatch` | **Sprint 2A** | Corregir `{% url 'calendario:calendario_usuario' %}` a `{% url 'calendario:mi_calendario' %}`. |
| EF-04 | `academico` | `apps/academico/views.py:949-1029` | `NoReverseMatch` | **Sprint 3A** | Reemplazar redirecciones `'core:home'` por `'home'` en las 3 vistas de anotaciones. |
| EF-05 | `academico` | `apps/academico/utils.py:112` | `FieldError` | **Sprint 3A** | Corregir consulta de asignaturas del estudiante vía `horarioclases__curso__estudiantes__estudiante=alumno`. |
| EF-06 | `academico` | `apps/academico/views.py:490` | `FieldError` | **Sprint 3A** | Corregir lookup `horario__curso__in` a `horarioclases__curso__in`. |
| EF-07 | `academico` | `apps/academico/views.py:894` | `IntegrityError` | **Sprint 3A** | Crear `AsignaturaForm` exigiendo `codigo` único y validar en `gestion_asignaturas`. |
| EF-08 | `administrativo` | `apps/administrativo/views.py:69-74` | `NameError` | **Sprint 4** | Importar `Q` desde `django.db.models` en `administrativo/views.py`. |
| EF-09 | `documentos` | `apps/documentos/forms.py:13-25,57-60,81` | `KeyError` | **Sprint 3B** | Incluir `'curso'` en `DocumentoForm.Meta.fields`. |
| EF-10 | `api` | `apps/api/views.py:268-282` (línea 277) | `AssertionError` | **Sprint 0** | Retiro limpio completo de `apps/api/` y `/api/` de `config/urls.py`. |
| EF-11 | `mensajeria` | `apps/mensajeria/models.py:193-194` | `ValidationError` | **Sprint 1B** | Validar nombre base en `_validar_archivo_adjunto()` sin rechazar rutas ya almacenadas en `mensajeria/adjuntos/`. |
| EF-12 | `tareas` | `apps/tareas/views.py:132,158,259` | `TemplateDoesNotExist` | **Sprint 3B** | Crear los 3 templates faltantes: `ver_entregas.html`, `calificar_entrega.html`, `entregar_tarea.html`. |
| EF-13 | `usuarios` | `apps/usuarios/apoderado_views.py:61` | `TemplateDoesNotExist` | **Sprint 2A** | Crear el template `apps/usuarios/templates/usuarios/apoderado/sin_pupilos.html`. |

### 4.2 Las 10 Categorías de Vulnerabilidades (`ANALISIS_COMPLETO_PROYECTO.md` — Sección 4)

| ID | Categoría | Ubicación / Evidencia Principal | Sprints que la Resuelven | Verificación Binaria de Cierre |
|---|---|---|---|---|
| SEC-01 | Escalamiento de privilegios en auto-registro público | `usuarios/forms.py:20-23`, `usuarios/views.py:91-123` | **Sprint 2A** | `registrar_usuario`, forms de registro y ruta `/usuarios/registrar/` eliminados (`404`). |
| SEC-02 | Profesores promovidos a administradores vía `is_staff` | `setup_professors_permissions.py`, `administrativo/views.py` | **Sprint 2A, 3A, 3B, 3C, 4** | `profesor` tiene `is_staff=False`; autorización centralizada en `usuarios/permissions.py`. |
| SEC-03 | Safety Net en `settings.py` y secretos débiles | `config/settings.py:214-267`, `.env:1,3,5` | **Sprint 1A + Acción Manual Git/Env** | Bloque `"SAFETY NET"` eliminado; `check --deploy` en prod simulado con 0 warnings de cookies/SSL. |
| SEC-04 | Exposición de hashes, PII y claves hardcoded | `todos_los_usuarios.csv`, `scripts/ruts_*.txt`, `populate_data.py`, `usuarios/admin.py:186-187`, `entrypoint.sh:74`, `.gitignore` | **Sprint 0, 1B, 2A, 4, 5 + Acción Manual Git** | Archivos PII eliminados e ignorados en `.gitignore`; 0 claves predecibles/hardcodeadas; CSV único `no-store` + cambio obligatorio. |
| SEC-05 | Bypass de Rate Limiting por `X-Forwarded-For` | `usuarios/views.py:33-40,126-177`, `administrativo/services.py:105`, `mensajeria/forms.py:123` | **Sprint 1A, 2A, 3C, 4** | `core.network.get_client_ip` basado en `TRUSTED_PROXY_IPS`; Redis compartido en prod (Sprint 5). |
| SEC-06 | Fallas de Control de Acceso / IDOR | `documentos/views.py:110-121,338-369`, `academico/views.py:265-328`, `profesor_views.py:568-600`, `tareas/views.py:78-105`, `comunicacion/views.py:81-85` | **Sprint 2B, 3A, 3B, 3C** | Sin perfil -> solo `'publico'`; validación de curso asignado y vínculo apoderado-pupilo; `consejo` bloqueado a alumnos; UUIDs en rutas. |
| SEC-07 | Mutaciones y eliminaciones vía `GET` | `usuarios/views.py:268,721`, `profesor_views.py:603`, `documentos/views.py:43,78`, `core/views.py:104,118`, `modal_confirmacion.html:66`, `navbar.html:19` | **Sprint 2A, 2B, 3A, 3B, 3C, 4** | Todas las mutaciones exigen `@require_POST` + CSRF; `GET` retorna `405`. |
| SEC-08 | Vectores XSS y CSP inerte | `base.html:494-510`, `modal_confirmacion.html:52`, `gestion_usuarios.html:139,158`, `fieldset.html:45`, `settings.py:229-233` | **Sprint 1A, 2A, 2B, 5** | Eliminado `innerHTML` y `onclick` interpolado; retirado `|safe`; CSP real emitida por `docker/nginx.conf`. |
| SEC-09 | Subida de archivos sin validar y `/media/` público | `tareas/views.py:90,234`, `profesor_views.py:568`, `docker/nginx.conf:80-84` | **Sprint 1A, 3A, 3B, 3C, 5** | `core.storage.validar_archivo_subido` + `servir_archivo_protegido` + Nginx `/protected-media/ internal` y `/media/` `403`. |
| SEC-10 | API REST desprotegida en diseño | `apps/api/`, `config/urls.py:19`, `usuarios/views.py:106-107` | **Sprint 0, 2A, 2B** | Retiro limpio de `apps/api/` y DRF; eliminada filtración de `str(e)` en mensajes al usuario. |

### 4.3 Los 10 Cuellos de Botella de Escalabilidad (`ANALISIS_COMPLETO_PROYECTO.md` — Sección 5)

| ID | Cuello de Botella | Ubicación Principal | Sprint que lo Resuelve | Resolución Aplicada |
|---|---|---|---|---|
| ESC-01 | SQLite efectivo en producción por ignorar `DATABASE_URL` | `config/settings.py:133-138` | **Sprint 1A** | Conexión obligatoria a PostgreSQL vía `dj_database_url` en producción (fallback SQLite solo dev/test Windows). |
| ESC-02 | Concurrencia HTTP limitada (4 workers `sync`, timeout 30s) | `docker/entrypoint.sh:100-111` | **Sprint 5** | Gunicorn `--worker-class gthread --workers 4 --threads 4 --timeout 60` + descarga estática por Nginx (`X-Accel-Redirect`). |
| ESC-03 | Queries N+1 severos en dashboards y vistas | `administrativo/services.py:38-93`, `academico/views.py:226,647`, `calendario/views.py:107,136`, `profesor_enviar_correos.html:53,68`, `api/views.py:442` | **Sprint 0, 2B, 3A, 4** | SAT reescrito en 2 queries agregadas O(1) + caché; `select_related`/precarga en `calendario` y `academico`; `api` retirada. |
| ESC-04 | Sobrecarga por request HTML en `context_processors.py` | `apps/core/context_processors.py:10-57` | **Sprint 2B, 3C** | Cacheo de `ConfiguracionAcademica` (300s) y contador de no leídos (60s con invalidación al enviar/leer). |
| ESC-05 | Recálculo síncrono en cascada en `Calificacion` signal | `apps/academico/signals.py:7-35` | **Sprint 5** | `transaction.on_commit` + tarea Celery con deduplicación + supresión en guardados en lote. |
| ESC-06 | Endpoints sin paginación y lectura de disco en loop | `documentos/views.py:396-503` (`material_estudio`), `api/views.py` | **Sprint 0, 3B** | Paginación en `material_estudio` y `comunicado_padres` sin `archivo.size` en loop; `api` retirada. |
| ESC-07 | Cargas masivas, correos y tareas pesadas 100% síncronas | `profesor_views.py:287-383`, `administrativo/views.py:240-437`, `academico/views.py:683-778` | **Sprint 4, 5** | `importers.py` atómico con `in_bulk` y límite por lote; envío de correos masivos y tareas pesadas en Celery + Redis. |
| ESC-08 | Polling agresivo desde frontend | `templates/base.html:549` (60s), `conversacion_detail.html:424-444` (30s HTML completo) | **Sprint 2B, 3C** | `base.html` reducido a 120s pausado con `document.hidden`; eliminado polling de HTML completo cada 30s en mensajería. |
| ESC-09 | Ausencia de caché compartida Redis e índices compuestos | `config/settings.py`, `docker-compose.prod.yml`, `apps/*/models.py` | **Sprint 1A, 1B, 5** | Índices compuestos en Sprint 1B; Redis 7 + `django-redis` configurado y acoplado en Compose en Sprint 5. |
| ESC-10 | Almacenamiento local de `media/` en un único volumen | `docker-compose.prod.yml:23,64` | **FUERA DE ALCANCE INTENCIONALMENTE (Fase Multi-Nodo)** | Mitigado en single-host mediante Nginx `X-Accel-Redirect` (Sprint 5). La migración a Object Storage (S3/MinIO vía `django-storages`) se reserva intencionalmente para cuando exista escalado horizontal multi-nodo, cumpliendo la arquitectura fija del proyecto. |

### 4.4 Las 6 Apps Sin Tests (`ANALISIS_COMPLETO_PROYECTO.md` — Sección 6.2)

| ID | App | Estado Actual | Sprint que la Resuelve | Acción / Cobertura Final |
|---|---|---|---|---|
| TEST-01 | `administrativo` | 0 tests (`tests.py` vacío) | **Sprint 4 (base) + Sprint 6 (integral)** | Suite completa: permisos, SAT O(1), exportación CSV, carga masiva `.xlsx`/`.csv`, historial y monitor. |
| TEST-02 | `api` | 0 tests (`tests.py` vacío) | **Sprint 0 (Retiro Limpio)** | **Retirada intencionalmente:** la app `api` se elimina en Sprint 0 junto con sus dependencias DRF; no requiere tests. |
| TEST-03 | `calendario` | 0 tests (`tests.py` vacío) | **Sprint 2B (base) + Sprint 6 (integral)** | Suite completa: filtro `start`/`end` en `eventos_curso`, `select_related` tareas, creación `POST` por administrativos. |
| TEST-04 | `documentos` | 0 tests (`tests.py` vacío) | **Sprint 3B (base) + Sprint 6 (integral)** | Suite completa: `DocumentoForm`, visibilidad con/sin perfil, `comunicado_padres`, `material_estudio`, descarga `X-Accel-Redirect` y `POST`-only. |
| TEST-05 | `talleres` | 0 tests (app vacía) | **Sprint 0 (Retiro Limpio)** | **Retirada intencionalmente:** cascarón vacío eliminado en Sprint 0; no requiere tests. |
| TEST-06 | `tareas` | 0 tests (`tests.py` vacío) | **Sprint 3B (base) + Sprint 6 (integral)** | Suite completa: `TareaForm`, entregas, bloqueo tardío, re-entrega atómica, `CalificarEntregaForm`, templates y descargas protegidas. |
