# Análisis Completo del Proyecto — Portal Escolar / Schoolar OS (Liceo Juan Bautista de Hualqui)

**Fecha de auditoría:** 2026-12-06  
**Modalidad:** Lectura integral archivo por archivo (sin modificación del código ni alteración de base de datos)  
**Diagnóstico base:** Python 3.14.2 (`C:\Users\cris\AppData\Local\Python\bin\python.exe`), `python manage.py check` (0 errores), `python manage.py check --deploy` (7 advertencias de seguridad).

---

## 1. Radiografía General y Arquitectura

### 1.1 Stack Tecnológico Real
- **Lenguaje y Runtime:** Python `3.14.2` (entorno local Windows; contenedores Docker declaran `python:3.11-slim`).
- **Framework Web:** `Django==6.0` instalado en entorno local (`requirements.txt` declara `Django>=5.0`).
- **API REST (instalada pero deshabilitada/parcialmente rota en configuración):** `djangorestframework==3.16.1`, `djangorestframework_simplejwt==5.5.1`, `django-cors-headers==4.9.0`, `drf-spectacular==0.29.0`. **Nota crítica:** Ninguna de estas librerías está declarada en `INSTALLED_APPS` ni configurada en `config/settings.py`.
- **Base de Datos actual:** `django.db.backends.sqlite3` apuntando a `db.sqlite3` (`config/settings.py:133-138`). Aunque `dj-database-url==3.0.1` y `psycopg2-binary==2.9.11` están en `requirements.txt` y `docker-compose.prod.yml` inyecta `DATABASE_URL` para PostgreSQL 15, **`config/settings.py` ignora `DATABASE_URL` completamente**.
- **Frontend / Templates:** Django Templates + `django-crispy-forms==2.5` + `crispy-bootstrap5==2025.6` + `django-htmx==1.27.0` + Bootstrap 5.3.2 (CDN) + Font Awesome 6.0.0 (CDN) + Bootstrap Icons 1.11.1 (CDN) + Google Fonts (`Outfit`).
- **Admin:** `django-jazzmin==3.0.1` sobre `django.contrib.admin`.
- **Generación de Documentos / Reportes:** `reportlab==4.4.6`, `xhtml2pdf==0.2.17`, `openpyxl==3.1.5`, `Pillow==12.3.0`.
- **Servidor / Despliegue:** `gunicorn==23.0.0`, `whitenoise==6.11.0`, Docker (`Dockerfile`, `Dockerfile.prod`, `docker-compose.yml`, `docker-compose.prod.yml`), Nginx (`docker/nginx.conf`), script Render (`build.sh`).
- **Estáticos y Media:**
  - `STATIC_URL = "/static/"`, `STATICFILES_DIRS = [BASE_DIR / "static"]`, `STATIC_ROOT = BASE_DIR / "staticfiles"`.
  - `STATICFILES_STORAGE = "whitenoise.storage.CompressedManifestStaticFilesStorage"` (`config/settings.py:179`): usa una directiva eliminada/obsoleta en Django 5.1+/6.0 (reemplazada por `STORAGES["staticfiles"]`).
  - `MEDIA_URL = "/media/"`, `MEDIA_ROOT = BASE_DIR / "media"`. En desarrollo servido por Django si `DEBUG=True`; en producción montado en volumen Docker `media_volume` y servido directamente por Nginx sin control de acceso (`docker/nginx.conf:80-84`).
- **Correo:** `EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'` hardcodeado (`config/settings.py:270-275`), con `EMAIL_HOST='localhost'`, `EMAIL_HOST_USER=''`, `EMAIL_HOST_PASSWORD=''`. No lee variables de entorno; **no envía correos reales**.
- **Caché y Tareas Asíncronas:** **Inexistentes**. No hay `CACHES` configurado (usa `LocMemCache` por defecto por proceso), no hay Redis en `docker-compose.prod.yml` (pese a que el comentario en la cabecera dice `Stack: Django + PostgreSQL + Redis + Nginx`), ni Celery/RQ.

### 1.2 Cómo Arranca el Sistema y Topología Real
1. **Local / Desarrollo (`manage.py`):** Carga `config.settings`, inyecta `BASE_DIR / "apps"` en `sys.path` (`config/settings.py:19`), lee variables desde `.env` vía `python-decouple`, conecta a `db.sqlite3` y enruta tráfico desde `config/urls.py`.
2. **Producción Docker (`Dockerfile.prod` + `docker/entrypoint.sh`):**
   - Usa usuario no-root `schoolar`, espera a PostgreSQL con `pg_isready`, ejecuta `migrate --noinput`, `collectstatic --noinput --clear`, corre `python manage.py generate_school_code` (protocolo "Phone Home" para registrar el colegio en `api.schoolar-os.com` o generar código local), opcionalmente crea superusuario `admin` y levanta `gunicorn config.wsgi:application` con 4 workers `sync` y timeout de 30s (`docker/entrypoint.sh:100-111`).
   - **Contradicción crítica:** Al no usar `dj_database_url` en `settings.py`, el contenedor en producción seguirá escribiendo sobre un `db.sqlite3` efímero dentro del contenedor mientras Postgres queda vacío.
   - `Dockerfile` (desarrollo) está sintácticamente roto en la línea 1 (`67FROM python:3.11-slim`).

### 1.3 Roles de Usuario Reales vs Documentación
Existe una fractura severa entre la arquitectura proyectada en `.cursorrules` / `backend_context.md` ("Schoolar OS": `superusuario`, `admin_alto`, `admin_bajo`, `profesor`, `estudiante`, `apoderado`) y los roles implementados realmente en `apps/usuarios/models.py:8-14`:

| Rol Real (`PerfilUsuario.tipo_usuario`) | Flags `auth.User` asociados | Capacidades Reales en Código |
|---|---|---|
| `estudiante` | `is_staff=False` | Ve su panel académico, horario, notas, asistencias, anotaciones, tareas, certificados PDF, recursos y mensajería. |
| `apoderado` | `is_staff=False` | Vinculado vía modelo `Pupilo` (`apoderado` -> `estudiante`). Consulta resumen, notas, asistencia y mensajería de sus pupilos. |
| `profesor` | Variable (`setup_professors_permissions` o staff manual) | Gestiona notas, asistencia, anotaciones, recursos, tareas, envío de correos y mensajería para cursos/asignaturas asignados. |
| `administrativo` | Generalmente `is_staff=True` | Acceso a gestión de usuarios, matrícula, cursos, asignaturas, noticias, documentos y `panel-administrativo/`. |
| `directivo` | Generalmente `is_staff=True` | Equivalente a administrativo en la mayoría de permisos (`tipo_usuario in ['administrativo', 'directivo']` o `is_staff`). |
| Superusuario Django | `is_superuser=True`, `is_staff=True` | Acceso total al sistema y Django Admin (`/admin/`). |

*(Nota: Los roles `admin_alto` y `admin_bajo` de la documentación **no existen** en `PerfilUsuario.TIPO_USUARIO`.)*

### 1.4 Conexión Entre Apps (Mapa de Dependencias)

```mermaid
flowchart LR
    config["config (settings/urls)"] --> core
    config --> usuarios
    config --> academico
    config --> administrativo
    config --> comunicacion
    config --> documentos
    config --> mensajeria
    config --> tareas
    config --> calendario
    config --> api["api (NO en INSTALLED_APPS)"]

    usuarios["usuarios (PerfilUsuario, Pupilo)"] --> core
    academico["academico (Curso, Asignatura, Notas, Asistencia)"] --> usuarios
    academico --> core
    administrativo["administrativo (RegistroActividad, Dashboards)"] --> usuarios
    administrativo --> academico
    administrativo --> documentos
    administrativo --> mensajeria
    administrativo --> comunicacion
    tareas["tareas (Tarea, Entrega)"] --> academico
    tareas --> usuarios
    documentos["documentos (Documento, CategoriaDocumento)"] --> academico
    documentos --> usuarios
    calendario["calendario (Evento)"] --> academico
    calendario --> usuarios
    comunicacion["comunicacion (Noticia, ConfirmacionLectura)"] --> usuarios
    mensajeria["mensajeria (Conversacion, Mensaje)"] --> usuarios
    api --> usuarios
    api --> academico
    api --> comunicacion
    api --> calendario
    api --> mensajeria
    api --> core
    talleres["talleres (CASO VACÍO)"]
```

---

## 2. Extracción y Análisis Completo Módulo por Módulo

### 2.0 Configuración Central (`config/`), Raíz, Docker y Capa Global

#### Listado de archivos revisados
- **Raíz:** `manage.py`, `requirements.txt`, `.env`, `.gitignore`, `.flake8`, `.cursorrules`, `build.sh`, `Dockerfile`, `Dockerfile.prod`, `docker-compose.yml`, `docker-compose.prod.yml`.
- **Archivos residuales/basura en raíz:**
  - `audit_output.txt` (**0 bytes**, archivo muerto).
  - `audit_report.txt` (66 bytes, cabecera truncada).
  - `audit_results.txt`, `tmp_scan.log`, `test_output.txt`, `validation_report.txt`, `validation_results.txt` (logs de auditorías previas de IAs; contienen rutas del disco local).
  - `backend_context.json`, `backend_context.md` (especificación "Schoolar OS" parcialmente incumplida).
  - `todos_los_usuarios.csv` (**riesgo de seguridad/PII**: exportado en raíz con IDs, RUTs, emails, roles y hashes `pbkdf2_sha256` de 6 usuarios reales/de prueba).
- **`config/`:** `config/__init__.py` (0 bytes), `config/settings.py`, `config/urls.py`, `config/wsgi.py`, `config/asgi.py`.
- **`docker/`:** `docker/entrypoint.sh`, `docker/env.example`, `docker/nginx.conf`.
- **`static/`:** `static/css/carousel.css`, `static/css/landing.css`, `static/css/validaciones.css`, `static/js/validaciones.js`.
- **`templates/` globales:** `templates/base.html`, `templates/academico/pdf/certificado_regular.html`, `templates/academico/pdf/informe_notas.html`, `templates/admin/includes/fieldset.html`, `templates/includes/admin_sidebar.html`, `templates/includes/breadcrumbs.html`, `templates/includes/modal_confirmacion.html`, `templates/includes/navbar.html`.
- **`templatetags/` globales:** `templatetags/dict_extras.py`, `templatetags/mensajeria_extras.py` (nota: carpeta en raíz sin `__init__.py`, duplicada parcialmente con `apps/academico/templatetags/dict_extras.py` y `apps/mensajeria/templatetags/mensajeria_tags.py`).

#### Secretos y Variables Sensibles Detectadas (Enmascarados)
- `.env`:
  - Línea 1: `SECRET_KEY = "[ENMASCARADO - prefijo django-insecure-, longitud 37]"`
  - Línea 3: `DEBUG = True`
  - Línea 4: `CSRF_TRUSTED_ORIGINS` configurado con dominio productivo HTTPS.
  - Línea 5: `ALLOWED_HOSTS` incluye `.liceohualqui.cl,localhost,127.0.0.1`.
- `docker/env.example`:
  - Línea 7: `SECRET_KEY = "[ENMASCARADO - placeholder]"`
  - Línea 17: `POSTGRES_PASSWORD = "[ENMASCARADO - placeholder]"`
  - Línea 33: `SUPERUSER_PASSWORD = "[ENMASCARADO - placeholder]"`
- `docker/entrypoint.sh`:
  - Línea 74: fallback de contraseña por defecto para superusuario `admin` (`${SUPERUSER_PASSWORD:-[ENMASCARADO]}`).
- `docker-compose.yml`:
  - Línea 23: `POSTGRES_PASSWORD=[ENMASCARADO]` hardcodeado en compose de desarrollo.
- `todos_los_usuarios.csv`:
  - Líneas 2-7: hashes `pbkdf2_sha256` y correos/RUTs de cuentas (`admin`, `estudiante1` marcado como Super Admin, etc.).

#### Hallazgos Técnicos Clave en `config/` y Capa Global
1. **`config/settings.py:13-19`:** Agrega `apps/` a `sys.path`, permitiendo importar apps sin prefijo (`core`, `academico`, `usuarios`), aunque varios tests y documentos usan `apps.academico...`, generando inconsistencias en resolución de imports/migraciones si se mezclan estilos.
2. **`config/settings.py:74-96`:** `INSTALLED_APPS` incluye `'talleres'` (app vacía sin migraciones) pero **omite** `'api'`, `'rest_framework'`, `'rest_framework_simplejwt'` y `'corsheaders'`.
3. **`config/settings.py:214-267`:** Contradicción crítica de seguridad. Aunque entre líneas 214-227 endurece `CSRF_COOKIE_SECURE`, `SESSION_COOKIE_SECURE` y `SECURE_SSL_REDIRECT` cuando `not DEBUG`, el bloque "SAFETY NET" en líneas 264-267 desactiva los tres flags si `'localhost'` o `'127.0.0.1'` está presente en `ALLOWED_HOSTS`. Como el valor por defecto de `ALLOWED_HOSTS` (línea 31) y el `.env` contienen `localhost,127.0.0.1`, **en producción estas protecciones quedarían apagadas**.
4. **`config/settings.py:229-233`:** Declara variables `CSP_*` (`CSP_DEFAULT_SRC`, `CSP_STYLE_SRC`, etc.), pero `django-csp` no está instalado ni en `MIDDLEWARE`. Son variables inertes.
5. **`config/urls.py:19`:** Monta `path('api/', include('api.urls', namespace='api'))` pese a que `api` y DRF no están en `INSTALLED_APPS`.
6. **`.gitignore:1`:** Solo contiene `db.sqlite3`. No ignora `.env`, `.env.prod`, `__pycache__/`, `*.pyc`, `media/`, `staticfiles/`, ni `todos_los_usuarios.csv`.
7. **`templates/base.html:469-550`:** Ejecuta polling HTTP cada 60 segundos a `/api/notificaciones/` (que además falla o queda desprotegido según estado de `api`) y construye HTML con template literals e `innerHTML` sin escapar `n.titulo` ni `n.url`.
8. **`templates/includes/modal_confirmacion.html:52,66`:** Asigna `innerHTML = mensaje` y dispara acciones destructivas mediante enlaces `GET` (`boton.href = url`), exponiendo a CSRF y pérdida accidental de datos.
9. **`templates/includes/navbar.html:14,19`:** Contiene enlace muerto (`href="#"` para Reglamentos) y enlace `GET` a `usuarios:logout` (inoperable en Django 5/6 que exige `POST` para `LogoutView`).
10. **Duplicidad de templates PDF y templatetags:** Existen `templates/academico/pdf/informe_notas.html` (225 líneas) y `apps/academico/templates/academico/pdf/informe_notas.html` (diferente tamaño, 1986 bytes). Al estar `APP_DIRS=True` y `DIRS=[BASE_DIR / "templates"]`, prevalece el de la raíz `templates/` y oculta el de la app.

---

### 2.1 App `academico` (`apps/academico/`)

#### Propósito Real y Archivos
Núcleo de gestión escolar: cursos, asignaturas, matrículas (`InscripcionCurso`), calificaciones, horarios, asistencia, exámenes (modelos creados pero sin vistas web propias), hoja de vida (`Anotacion`), recursos académicos (`RecursoAcademico`), generación de certificados PDF y vistas separadas para estudiante, profesor y administración.

- **Archivos Python:** `apps.py`, `models.py`, `signals.py`, `urls.py`, `forms.py`, `services.py`, `utils.py`, `admin.py`, `views.py` (1085 líneas), `profesor_views.py` (630 líneas), `management/commands/setup_professors_permissions.py`, `templatetags/dict_extras.py`, `migrations/0001`..`0010`, `tests/test_validaciones.py`, `tests/test_verification_suites.py`, `tests/test_views.py`.
- **Archivos muertos / duplicados / `.bak`:**
  - `apps/academico/templates/academico/curso_inscripciones.html.bak` (archivo backup muerto con tag roto en líneas 44-45).
  - `apps/academico/templates/academico/profesor_panel.html` (template huérfano: `panel_profesor` en `profesor_views.py:24-26` solo redirige a `usuarios:panel`; además tiene tags rotos y atributos inexistentes `clase.hora_inicio`/`hora_fin`).
  - `apps/academico/templates/academico/pdf/informe_notas.html` (sombreado por `templates/academico/pdf/informe_notas.html` que tiene prioridad por `TEMPLATES['DIRS']`).
  - `apps/academico/templatetags/dict_extras.py` (duplicado de `templatetags/dict_extras.py` en raíz).
  - `apps/academico/models.py:6`: `from comunicacion.models import CategoriaNoticia` es import muerto sin uso.

#### Modelos, Relaciones, Índices y Signals (`apps/academico/models.py`, `signals.py`)
- **`Asignatura` (`models.py:16-33`):** `uuid` (UUIDField unique, `db_index=True`), `nombre` (CharField 100), `codigo` (CharField 10, `unique=True`), `descripcion`, `horas_semanales`, `activa`, `created_at`.
- **`Curso` (`models.py:34-60`):** `uuid`, `nombre` (50), `nivel` (`NIVEL_CHOICES` `'1'..'4'`, `max_length=1`), `letra` (1), `año` (default `obtener_año_actual`), `profesor_jefe` (FK `User`, `SET_NULL`), `total_alumnos` (campo desnormalizado sin sincronización automática), `activo`. Restricción `unique_together = ('nivel', 'letra', 'año')`.
- **`InscripcionCurso` (`models.py:62-93`):** FK `estudiante` (`related_name='cursos_inscrito'`), FK `curso` (`related_name='estudiantes'`), `año`, `estado` (`activo/retirado/egresado`), `promedio` (Decimal 4,1), `fecha_inscripcion`. Restricción `unique_together = ('estudiante', 'curso', 'año')`. Tiene `@property promedio_actual` que ejecuta una query `Avg` cada vez que se invoca.
- **`Calificacion` (`models.py:95-139`):** `uuid`, FK `estudiante` (`related_name='calificaciones'`), FK `asignatura` (`related_name='calificaciones'`), FK `curso` (`related_name='calificaciones'`), FK `profesor` (`related_name='evaluaciones'`), `tipo_evaluacion`, `semestre` (`'1'/'2'`), `fecha_evaluacion`, `numero_evaluacion`, `nota` (Decimal 4,2; `MinValueValidator(1.0)`, `MaxValueValidator(7.0)`), `descripcion`. Restricción `unique_together = ('estudiante', 'asignatura', 'curso', 'numero_evaluacion')` *(nota: no incluye `semestre` ni `año`, por lo que impide repetir `numero_evaluacion=1` en el 2° semestre o año siguiente)*.
- **`HorarioClases` (`models.py:142-179`):** FK `curso` (`related_name='horario'`), FK `asignatura` (sin `related_name`, reverse es `horarioclases`), FK `profesor`, `dia`, `hora` (`'1'..'8'`), `sala`, `activo`. Restricción `unique_together = ('curso', 'dia', 'hora')`.
- **`Asistencia` (`models.py:181-206`):** `uuid`, FK `estudiante` (`related_name='asistencias'`), FK `curso` (`related_name='asistencias'`), `fecha`, `estado` (`presente/ausente/tardanza/justificado`), `observacion`, `registrado_por`. Restricción `unique_together = ('estudiante', 'curso', 'fecha')`.
- **`TipoExamen`, `Examen`, `PreguntaExamen` (`models.py:208-279`):** Definidos y registrados en `admin.py`, pero sin vistas/URLs web de alumno/profesor para rendir o visualizar exámenes en `academico`.
- **`Anotacion` (`models.py:282-313`):** `uuid`, FK `estudiante` (`related_name='anotaciones_recibidas'`), FK `profesor` (`related_name='anotaciones_creadas'`), FK `curso` (`null=True`), `tipo` (`positiva/negativa`), `categoria`, `observacion`, `fecha`.
- **`RecursoAcademico` (`models.py:315-331`):** `titulo`, `descripcion`, `archivo` (`upload_to='recursos_academicos/%Y/%m/'`), FK `curso` (`related_name='recursos'`), FK `profesor`, FK `asignatura` (`null=True`). Sin `uuid`.
- **Signals (`apps/academico/signals.py:7-35`):**
  ```python
  @receiver([post_save, post_delete], sender=Calificacion)
  def actualizar_promedios(sender, instance, **kwargs):
      # Recalcula Avg('nota') de curso y general por CADA nota guardada/eliminada
      # Dispara InscripcionCurso.save() + PerfilUsuario.save() en cada iteración
  ```
- **Índices:** Aparte de los `unique_together`, `unique=True` y PKs/FKs implícitos, no hay `models.Index` compuestos para consultas frecuentes por `(estudiante, fecha_evaluacion)`, `(curso, fecha)` o `(profesor, curso)`.

#### URLs, Vistas, Forms, Services, Utils y Admin
- **URLs (`apps/academico/urls.py`, namespace `'academico'`):** 29 rutas bajo `/academico/`:
  - Estudiante: `dashboard/`, `calificaciones/`, `informe-notas/`, `certificado-regular/`, `certificados/`, `certificados/descargar/<str:tipo>/`, `horario/`, `asistencias/`, `cursos/`, `asignaturas/`, `anotaciones/mis-anotaciones/`.
  - Docente / Gestión: `curso/<int:curso_id>/notas/`, `curso/<int:curso_id>/asistencia/`, `estudiante/<int:pk>/`, `profesor/`, `profesor/estudiantes/`, `profesor/calificaciones/`, `profesor/calificaciones/<int:estudiante_id>/`, `profesor/correos/`, `profesor/asistencias/<int:curso_id>/`, `profesor/estadisticas/`, `profesor/recursos/`, `profesor/recursos/subir/`, `profesor/recursos/eliminar/<int:pk>/`, `recursos/descargar/<int:pk>/`, `anotaciones/crear/<int:estudiante_id>/`, `anotaciones/historial/<int:estudiante_id>/`.
  - Administración: `importar-estudiantes/`, `gestion-cursos/`, `gestion-cursos/editar/<int:curso_id>/`, `gestion-cursos/inscripciones/<int:curso_id>/`, `gestion-asignaturas/`, `asignaturas/<int:asignatura_id>/editar/`, `asignaturas/<int:asignatura_id>/eliminar/`.
  - *(Todas las rutas parametrizadas exponen IDs enteros `int:pk`/`curso_id`/`estudiante_id`, incumpliendo la regla de UUIDs públicos del proyecto).*
- **Services (`apps/academico/services.py`):** `AcademicoService` calcula promedios, asistencia y carga el dashboard de estudiante evitando N+1 en `get_estudiante_dashboard_data` (agrupa `calificaciones_anio` en memoria), aunque luego `obtener_asistencia_curso` ejecuta 2 queries `count()` separadas.
- **Utils (`apps/academico/utils.py`):**
  - `render_to_pdf` (`xhtml2pdf`): usa `pisa.pisaDocument`.
  - ReportLab: `generar_certificado_alumno_regular(alumno)`, `generar_certificado_notas(alumno)`, `generar_reporte_asistencia(alumno)`.
  - **Bug crítico en `utils.py:112`:** `Asignatura.objects.filter(curso__inscripciones__estudiante=alumno)` falla con `FieldError` porque `Asignatura` no tiene campo `curso` ni `InscripcionCurso` tiene `related_name='inscripciones'`.
- **Views (`apps/academico/views.py` y `profesor_views.py`):**
  - `dashboard_academico` (`views.py:20`): despacha por `tipo_usuario` a `dashboard_estudiante`, `dashboard_profesor` o `dashboard_administrativo`.
  - `mis_asignaturas` (`views.py:485-498`): **Bug crítico en línea 490** (`horario__curso__in=...` en `Asignatura`; el reverse real de `HorarioClases.asignatura` es `horarioclases`).
  - `tomar_asistencia` (`views.py:265-328`): permite a cualquier profesor pasar asistencia en cualquier `curso_id` sin validar relación con el curso.
  - `importar_estudiantes` (`views.py:683-778`): solo soporta CSV (rechaza Excel aunque el UI dice CSV o Excel), crea usuarios con `secrets.token_urlsafe(8)` sin comunicar la clave, sin `transaction.atomic()` y sin validar RUT.
  - `gestion_asignaturas` (`views.py:894`): crea `Asignatura(nombre=nombre)` sin `codigo`, colisionando en la 2.ª creación por `unique=True`.
  - `mis_anotaciones`, `crear_anotacion`, `historial_anotaciones_estudiante` (`views.py:949-1029`): redirigen a `'core:home'` (namespace inexistente -> `NoReverseMatch`).
  - `gestionar_calificaciones` (`profesor_views.py:174-284`): fija `'semestre': '1'` en `defaults` (línea 233) y captura excepciones sin rollback atómico.
  - `subir_recurso` (`profesor_views.py:568-600`): **sin verificación de rol ni propiedad del curso**, acepta cualquier extensión/MIME de archivo.
  - `eliminar_recurso` (`profesor_views.py:603-608`): ejecuta `recurso.delete()` en petición `GET`.
  - `enviar_correos` (`profesor_views.py:287-383`): envío síncrono uno a uno en un bucle `for`; la opción `incluir_apoderados` tiene solo `pass` (líneas 329-332).
- **Admin (`apps/academico/admin.py`):** Registra `Asignatura`, `Curso`, `InscripcionCurso`, `Calificacion`, `HorarioClases`, `Asistencia`, `TipoExamen`, `Examen`, `PreguntaExamen`. *(No registra `Anotacion` ni `RecursoAcademico`).* Incluye `enviar_correo_curso` usando `settings.DEFAULT_FROM_EMAIL`.
- **Management command:** `setup_professors_permissions.py` crea grupo `'Profesores'`, asigna permisos CRUD de modelos académicos/documentos y marca `is_staff=True` a todos los `tipo_usuario='profesor'`.

#### Templates y Frontend Asociado (`apps/academico/templates/academico/`)
- Usa Bootstrap 5 + Bootstrap Icons + JS vanilla inline (validación de notas y filtros) + Chart.js CDN en `profesor_panel.html` (template huérfano).
- **Errores de sintaxis / bugs en templates:**
  - `estudiante_dashboard.html:13-14,291-292`: variables `{{ ... }}` partidas en múltiples líneas (`TemplateSyntaxError`) y 2 `</div>` sobrantes (líneas 77-78).
  - `registrar_notas_curso.html:42-43`: `{% if \n asignatura.id|slugify==request.POST.asignatura %}` (`TemplateSyntaxError` por salto de línea y `==` sin espacios).
  - `anotaciones/lista_anotaciones.html:63-67,72-73`, `mis_cursos.html:45-47`, `profesor_gestionar_calificaciones.html:26-27,40-41,45-46`: etiquetas `{{ ... }}` partidas en dos líneas.
  - `mis_calificaciones.html:24,26`: `request.GET.semestre == '1'` en versiones viejas o `==` sin espacios reportado por scan (actualmente en disco línea 24 tiene espacios `==`, corregido parcialmente).
  - `gestion_cursos.html:38`: referencia inexistente `curso.inscripciones.count` (el `related_name` es `estudiantes`).
  - `editar_curso.html:28-38`: ofrece niveles `1..12` cuando el modelo solo soporta `max_length=1` (`'1'..'4'`).
  - `mis_asistencias.html:121,134,146,159`: usa conteo bruto como porcentaje de barra (`width: {{ estadisticas.presentes }}%`).
  - `profesor_mis_estudiantes.html:106` y `profesor_enviar_correos.html:58`: usan filtro `get_item` de `dict_extras`. En `profesor_enviar_correos.html:53,68` accede a `estudiante.cursos_inscrito.first` dentro del loop (N+1 por alumno).

---

### 2.2 App `administrativo` (`apps/administrativo/`)

#### Propósito Real y Archivos
Panel operativo de gestión ("LiceoOS") para administrativos y directivos: KPIs globales, Sistema de Alerta Temprana (SAT) de riesgo académico, CRUD de cursos, carga masiva Excel (`.xlsx`) de alumnos y profesores, log de auditoría (`RegistroActividad`) y monitor de recursos subidos por docentes.

- **Archivos Python:** `apps.py`, `models.py`, `forms.py`, `services.py`, `admin.py` (vacío/comentado), `urls.py`, `views.py` (555 líneas), `tests.py` (63 bytes, vacío), `templatetags/administrativo_extras.py`, `migrations/0001_initial.py`.
- **Archivos muertos:** `admin.py` sin registros; `templatetags/administrativo_extras.py` (`is_selected`) casi sin uso porque las vistas terminaron inyectando `.is_selected` manualmente en los objetos.

#### Modelo (`apps/administrativo/models.py`)
- **`RegistroActividad` (`models.py:4-33`):** `usuario` (FK `User`, `SET_NULL`, `null=True`, `related_name='actividades'`), `tipo_accion` (`login`, `nota`, `asistencia`, `recurso`, `anotacion`, `usuario`, `curso`, `otro`), `descripcion` (CharField 255), `detalles` (TextField), `fecha` (auto_now_add), `ip_address` (GenericIPAddressField). Sin índices explícitos en `fecha` o `tipo_accion`.

#### URLs, Vistas, Services y Forms
- **URLs (`apps/administrativo/urls.py`, namespace `'administrativo'`):** 11 rutas bajo `/panel-administrativo/`: `''` (dashboard), `cursos/`, `cursos/crear/`, `cursos/editar/<int:pk>/`, `cursos/eliminar/<int:pk>/`, `carga-masiva/`, `carga-masiva/profesores/`, `descargar-plantilla/`, `descargar-plantilla/<str:tipo>/`, `historial/`, `recursos/`.
- **Seguridad de acceso:** Todas las vistas usan `@login_required` + `@user_passes_test(es_administrativo_check, login_url='usuarios:login')`, que permite `user.is_staff` o `perfil.tipo_usuario in ['administrativo', 'directivo']`. *(Ojo: Si `setup_professors_permissions` marcó a los profesores con `is_staff=True`, entonces **todos los profesores tienen acceso completo al panel administrativo, carga masiva, eliminación de cursos y logs de auditoría**).*
- **Services (`apps/administrativo/services.py` — `LiceoOSService`):**
  - `get_kpis_globales()` (`líneas 8-35`): cuenta alumnos, profesores, asistencia del día y noticias del mes.
  - `detectar_riesgo_academico()` (`líneas 38-93`): **Cuello de botella severo (N+1 x 3)**. Itera todas las `InscripcionCurso` activas del año actual y por cada estudiante ejecuta 3 consultas SQL (`Calificacion.aggregate(Avg)`, `Asistencia.count()`, `Asistencia.filter(estado='presente').count()`).
  - `registrar_evento(...)` (`líneas 96-122`): toma IP de `HTTP_X_FORWARDED_FOR` (confiando en el header sin validar proxy) o `REMOTE_ADDR`, registra `RegistroActividad` y captura excepciones en logger.
- **Vistas (`apps/administrativo/views.py`):**
  - `dashboard_main` (`líneas 22-47`): ejecuta KPIs + SAT síncronamente en cada request; si falla imprime `traceback.print_exc()` a consola y muestra `dashboard_error.html`.
  - `gestion_cursos` (`líneas 53-95`): **Bug en líneas 69-74**, usa `Q(...)` para búsqueda `?q=...` sin haber importado `Q` (`NameError`).
  - `carga_masiva_estudiantes` (`líneas 240-342`) y `carga_masiva_profesores` (`líneas 346-437`):
    - Importa `validar_rut` (`línea 247`) pero **nunca lo invoca**.
    - Genera contraseña con `secrets.token_urlsafe(8)` pero **nunca la exporta ni envía** (contradiciendo las instrucciones del template que afirman usar los primeros 6 dígitos del RUT).
    - No usa `transaction.atomic()`, procesa fila por fila con queries individuales (`User.objects.filter`, `Curso.objects.filter`, `InscripcionCurso.get_or_create`) sin límite de filas ni timeout.
    - En `carga_masiva_estudiantes`, `creados += 1` se ejecuta incluso cuando el usuario ya existía o falló la asignación de curso.
  - `historial_actividad` (`líneas 442-495`) y `monitor_recursos` (`líneas 499-555`): convierten `usuario_id`/`profesor_id`/`curso_id` con `int(...)` sin `try/except ValueError` (`líneas 471, 531, 540`).

#### Templates (`apps/administrativo/templates/administrativo/`)
- **`dashboard.html`:** Chart.js CDN, incluye `admin_sidebar.html`; botones "Compartir" y "Exportar" sin funcionalidad (decorativos); etiqueta `</div>` sobrante en línea 241.
- **`historial_actividad.html:144,149-150,155`** y **`monitor_recursos.html:103-104,138,143-144,149`:**
  - Tags `{{ ... }}` partidos en dos líneas (`TemplateSyntaxError` al paginar o al existir `recurso.descripcion`).
  - Enlaces de paginación concatenan `&usuario={{ filtros.usuario }}` (imprime `None` cuando no hay filtro, provocando `ValueError` en la vista al cambiar de página).
- **`carga_masiva.html:31`** y **`carga_masiva_profesores.html:32`:** Documentación UI falsa respecto a la contraseña temporal generada.

---

### 2.3 App `api` (`apps/api/`)

#### Propósito Real y Estado Operativo
API REST pensada para la app móvil React Native ("Schoolar OS") y parcialmente referenciada por el frontend web para notificaciones. **En el estado actual del proyecto, `api` está desconectada de la configuración central (`config/settings.py`)**: ni `'api'`, ni `'rest_framework'`, ni `'rest_framework_simplejwt'`, ni `'corsheaders'` figuran en `INSTALLED_APPS`.

- **Archivos Python:** `__init__.py`, `apps.py`, `admin.py` (vacío), `models.py` (vacío), `serializers.py` (170 líneas), `urls.py` (54 líneas), `utils.py` (53 líneas), `views.py` (477 líneas), `tests.py` (63 bytes, vacío).

#### Análisis Técnico (Serializers, URLs, Vistas y Utils)
- **URLs (`apps/api/urls.py`, montadas en `/api/`):**
  - Auth: `auth/login/` (`CustomTokenObtainPairView`), `auth/refresh/` (`CustomTokenRefreshView`).
  - Alumno: `alumno/me/`, `alumno/me/notas/`, `alumno/me/asistencia/`, `alumno/me/horario/`, `alumno/me/anotaciones/`, `alumno/me/tareas/`, `alumno/me/entregas/`.
  - Notificaciones: `notificaciones/`, `notificaciones/<uuid:uuid>/leer/`.
  - Apoderado: `apoderado/pupilos/`.
  - Discovery ("Phone Home"): `colegio/discover/` (`AllowAny`).
- **Configuración faltante en `settings.py`:**
  - Sin `REST_FRAMEWORK`: no usa `JWTAuthentication`, no aplica `custom_exception_handler` (`api/utils.py:8`), no tiene `DEFAULT_PAGINATION_CLASS`, ni `DEFAULT_THROTTLE_CLASSES`/`DEFAULT_THROTTLE_RATES`.
  - Sin `SIMPLE_JWT`: no aplica los tiempos de vida documentados (15 min / 7 días).
  - Sin `CORS_ALLOWED_ORIGINS` ni `CorsMiddleware`.
- **Bugs y fallas concretas en `api/views.py` y `api/serializers.py`:**
  - **`NotificacionesListView` (`api/views.py:268-282`):** `get_queryset()` aplica slice `[:50]` y luego `list()` ejecuta `queryset.filter(leida=False).count()` en línea 277 -> **`AssertionError: Cannot filter a query once a slice has been taken`** (Error 500 garantizado).
  - **Desacople total con `templates/base.html:476-548`:** El template base web llama por `GET` a `/api/notificaciones/` esperando raíz `{no_leidas, notificaciones}` con `n.id`, llama por `GET` a `/api/notificaciones/${id}/leer/` (cuando la vista API solo acepta `POST` y exige UUID), y llama a `/api/notificaciones/leer-todas/` (endpoint inexistente).
  - **N+1 en `ApoderadoPupilosView` (`api/views.py:442-472`):** Ejecuta 4 queries por cada pupilo en un loop.
  - **Sin paginación en `ListAPIView`:** `AlumnoNotasView`, `AlumnoAsistenciaView`, `AlumnoAnotacionesView`, `AlumnoTareasView` y `AlumnoEntregasView` sobrescriben `list()` devolviendo todos los registros sin paginar.
  - **`UserSerializer` (`api/serializers.py:37`):** Expone `id` entero de `auth.User` violando el estándar UUID-only.
  - **Alcance incompleto:** La API solo cubre lectura de estudiante/apoderado (sin endpoints de profesor, sin subida de entregas, sin endpoint de notas/asistencia de un pupilo específico para el apoderado, y `PupiloResumenSerializer` en `serializers.py:164` está definido pero ni siquiera usado en `ApoderadoPupilosView`).

---

### 2.4 App `calendario` (`apps/calendario/`)

#### Propósito Real y Archivos
Calendario escolar interactivo basado en FullCalendar 6.1.10 (CDN) que unifica eventos institucionales/de curso con tareas publicadas del estudiante o profesor.

- **Archivos Python:** `apps.py`, `models.py`, `admin.py`, `urls.py`, `views.py` (178 líneas), `tests.py` (63 bytes, vacío), `migrations/0001_initial.py`.
- **Templates:** `templates/calendario/calendario.html` (182 líneas).

#### Modelo (`apps/calendario/models.py`)
- **`Evento` (`models.py:9-97`):** `titulo`, `descripcion`, `tipo` (`academico`, `festivo`, `reunion`, `evaluacion`, `feriado`, `actividad`, `otro`), `fecha_inicio`, `fecha_fin`, `todo_el_dia`, `hora_inicio`, `hora_fin`, `color`, `curso` (FK `academico.Curso`, `SET_NULL`, `null=True`), `creado_por` (FK `User`, `SET_NULL`), `visible_para_todos`, `activo`. Método `to_fullcalendar()` serializa a dict FullCalendar exponiendo `id` entero. Sin `uuid` ni índices en `fecha_inicio`.

#### URLs, Vistas y Templates (`apps/calendario/urls.py`, `views.py`)
- **URLs (namespace `'calendario'`):** `''` (`calendario_publico`), `mi-calendario/` (`calendario_usuario`), `api/eventos/` (`eventos_json`), `api/crear/` (`crear_evento`).
- **Flujos y Bugs:**
  - `eventos_json` (`views.py:31-147`): Filtra `Evento.objects.filter(activo=True, visible_para_todos=True)` por `start`/`end`. Si el usuario es estudiante, hace `eventos = eventos | eventos_curso` (`línea 83`) **sin aplicar los filtros `start`/`end` a `eventos_curso`**. Además inyecta tareas (`Tarea.objects.filter(curso=..., estado='publicada')` con `.select_related` ausente -> **N+1 en `tarea.asignatura.nombre`** en líneas 107 y 136-137). Para profesores también recorre `Tarea` sin `select_related('curso', 'asignatura')`.
  - `crear_evento` (`views.py:150-178`): Importa `csrf_exempt` en línea 157 sin usarlo; no valida ni parsea `fecha_inicio` / `fecha_fin` ni valida `titulo` obligatorio.
  - **Template `calendario.html:58`:** Para usuarios `is_staff`, muestra botón "Nuevo Evento" con `data-bs-target="#modalNuevoEvento"`, **modal inexistente en el HTML** (solo existe `#modalEvento` de lectura). Línea 74 accede a `request.user.perfil.tipo_usuario` sin validar existencia de perfil.

---

### 2.5 App `comunicacion` (`apps/comunicacion/`)

#### Propósito Real y Archivos
Portal de noticias públicas e internas del establecimiento, con búsqueda/paginación HTMX, contador de visitas y registro de confirmación de lectura.

- **Archivos Python:** `apps.py`, `models.py`, `forms.py`, `admin.py`, `services.py` (**0 bytes**, archivo vacío), `urls.py`, `views.py` (191 líneas), `tests.py` (83 líneas con 5 tests), `migrations/0001`..`0004`.
- **Templates (`apps/comunicacion/templates/comunicacion/`):**
  - `_noticias_list_partial.html`, `estadisticas.html`, `form_noticia.html`, `gestion_noticias.html`, `noticia_detalle.html`, `noticias_list.html`, `noticias_privadas.html`.
  - **Archivo corrupto:** `noticias_list_clean.html` (2311 líneas con códigos ASCII decimales uno por línea en lugar de HTML; residuo de script roto).

#### Modelos (`apps/comunicacion/models.py`)
- **`CategoriaNoticia` (`models.py:4-17`):** `nombre` (unique), `color` (hex), `activa`. **Desconectado del modelo `Noticia`**.
- **`Noticia` (`models.py:19-68`):** `titulo`, `bajada`, `cuerpo`, `portada` (`ImageField upload_to='noticias/'`), `categoria` (`CharField(choices=CATEGORIAS)`, no FK a `CategoriaNoticia`), `es_publica`, `destacado`, `urgente`, `requiere_confirmacion`, `autor` (FK `User`), `visitas` (PositiveIntegerField con `increment_visits()` atómico vía `F('visitas') + 1`).
- **`ConfirmacionLectura` (`models.py:71-92`):** FK `noticia`, FK `usuario`, `unique_together = ['noticia', 'usuario']`. *(No existe ninguna vista/URL que use `ConfirmacionLectura` ni `requiere_confirmacion`).*

#### URLs, Vistas, Forms y Templates
- **URLs (namespace `'comunicacion'`):** `''` (`noticias`), `<int:pk>/` (`noticia_detalle`), `privadas/` (`noticias_privadas`), `estadisticas/` (`estadisticas_noticias`), `gestion/` (`gestion_noticias`), `crear/` (`crear_noticia`), `editar/<int:pk>/` (`editar_noticia`), `eliminar/<int:pk>/` (`eliminar_noticia`).
- **Bugs y Fallas:**
  - `noticias_list` (`views.py:43`) y `noticias_list.html:59-63`: El filtro `<select name="categoria">` usa `CategoriaNoticia` (`cat.nombre`, ej. `'Académico'`) mientras `Noticia.categoria` almacena strings en minúsculas de `CATEGORIAS` (`'académico'`). La comparación exacta `qs.filter(categoria=categoria)` **no coincide si difieren mayúsculas/tildes**.
  - `noticias_privadas` (`views.py:81-85`): Solo exige `@login_required`; **cualquier estudiante o apoderado autenticado puede listar todas las noticias privadas/internas** (incluidos borradores o `consejo` de profesores).
  - `NoticiaForm` (`forms.py:4-20`): Omite los campos `urgente` y `requiere_confirmacion`.
  - `gestion_noticias.html:47`: Evalúa `{% if noticia.destacada %}` en vez de `noticia.destacado` (badge nunca se muestra).

---

### 2.6 App `core` (`apps/core/`)

#### Propósito Real y Archivos
Página de inicio pública, contacto, configuración global del sistema (`ConfiguracionAcademica`, `ConfiguracionSistema`), identidad institucional para la app móvil (`ColegioConfig` / Phone Home), notificaciones web, utilidades de RUT chileno y `context_processor` global.

- **Archivos Python:** `apps.py`, `models.py` (161 líneas), `context_processors.py` (57 líneas), `utils.py` (64 líneas), `admin.py` (24 líneas), `services.py` (**0 bytes**), `urls.py` (18 líneas), `views.py` (121 líneas), `tests.py` (16 líneas), `management/commands/generate_school_code.py`, `management/commands/populate_data.py`, `migrations/0001`..`0005`.
- **Templates (`apps/core/templates/core/`):** `404.html`, `configuracion_sistema.html`, `contacto.html`, `error_500.html`, `home.html`, `reglamentos.html` (**huérfano**: sin URL ni vista asociada).

#### Modelos (`apps/core/models.py`)
- **`ConfiguracionSistema` (`líneas 4-19`):** Pares `clave` (unique) / `valor` / `descripcion` / `activo`.
- **`ConfiguracionAcademica` (`líneas 21-46`):** Singleton `pk=1` (`año_actual` default `2024`, `semestre_actual` `'1'/'2'`). `get_actual()` ejecuta `get_or_create(pk=1)` en **cada request HTML** vía `context_processors.py:16`.
- **`ColegioConfig` (`líneas 49-110`):** Singleton `pk=1` con `codigo` (`COLE-XXXX`), `nombre`, `url`, `logo`, `color_primario`, `color_secundario`, `registrado_en_directorio`, `fecha_registro`. *(Nota: `admin.py` no registra `ColegioConfig` ni `Notificacion`).*
- **`Notificacion` (`líneas 112-161`):** `uuid` (unique, `db_index=True`), `usuario` (FK `User`), `tipo`, `titulo`, `mensaje`, `url`, `leida`, `created_at`.

#### Context Processor, URLs, Vistas y Utils
- **Context Processor (`core/context_processors.py:10-57` — `institucion_info`):**
  - Se ejecuta en **cada renderizado de template**: 1 query a `ConfiguracionAcademica` + 1 query `COUNT(*)` a `mensajeria.Mensaje` si el usuario está autenticado (silenciando excepciones con `except Exception: pass`).
- **Colisión crítica de URLs (`core/urls.py:15-17` vs `api/urls.py:36-37`):**
  - `core/urls.py` define `api/notificaciones/`, `api/notificaciones/<int:notificacion_id>/leer/` y `api/notificaciones/leer-todas/`.
  - Al montarse `core.urls` en raíz (`''`) antes de `api/`, **secuestra `/api/notificaciones/`** desplazando a `NotificacionesListView` de DRF. Además, `marcar_notificacion_leida` y `marcar_todas_leidas` (`core/views.py:104-121`) mutan estado por peticiones **GET** (el `fetch()` de `base.html:531,546` las llama por `GET`).
- **Vistas (`core/views.py`):**
  - `contacto` (`líneas 14-26`): Simula envío mostrando mensaje de éxito sin enviar email ni persistir datos en BD.
  - `configuracion_sistema` (`líneas 29-58`): Permite guardar `año_actual` sin validar entero/rango (`anio` puede romper `PositiveIntegerField` con 500 si viene no numérico o negativo) y muestra `ConfiguracionSistema` solo lectura.
- **Utils (`core/utils.py`):** `limpiar_rut`, `formatear_rut`, `validar_rut` (algoritmo módulo 11).
- **Management Commands:**
  - `generate_school_code.py`: Genera/actualiza `ColegioConfig`. *(Solo imprime texto; a pesar de los comentarios de "Phone Home", **no realiza ningún HTTP POST** al Directorio Central).*
  - `populate_data.py`: Comando destructivo (`limpiar_datos()` borra usuarios excepto `admin`, cursos, asignaturas y noticias sin confirmación `--force`), y contiene contraseñas hardcoded (`admin123`, `profesor123`, `estudiante123`) y prints de RUTs.

---

### 2.7 App `documentos` (`apps/documentos/`)

#### Propósito Real y Archivos
Repositorio documental institucional, material de estudio para alumnos, historial de descargas y comunicados a apoderados.

- **Archivos Python:** `apps.py`, `models.py` (122 líneas), `forms.py` (139 líneas), `admin.py` (117 líneas), `services.py` (**0 bytes**), `urls.py` (37 líneas), `views.py` (503 líneas), `tests.py` (63 bytes, vacío), `migrations/0001`..`0003` (en `0002` se eliminaron `Examen`, `TipoExamen`, `PreguntaExamen` movidos a `academico`).
- **Templates (`apps/documentos/templates/documentos/`):** `documento_detalle.html`, `documentos_list.html`, `gestion_categorias.html`, `gestion_documentos.html`, `material_estudio.html`, más **2 templates huérfanos**: `examenes_calendario.html` (vista comentada en `views.py:281-335`) y `subir_documento.html` (la vista `subir_documento` en `views.py:372-394` no tiene ruta en `urls.py`).

#### Modelos (`apps/documentos/models.py`)
- **`CategoriaDocumento` (`líneas 5-21`):** `nombre` (unique), `descripcion`, `color`, `icono`, `orden`, `activa`.
- **`Documento` (`líneas 23-79`):** `titulo`, `descripcion`, `archivo` (`upload_to='documentos/'`), `categoria` (FK), `curso` (FK `academico.Curso`, `null=True`), `tipo`, `visibilidad` (`publico`, `privado`, `solo_estudiantes`, `solo_profesores`, `solo_administrativos`), `tags`, `tamaño`, `descargar_count`, `version`, `es_oficial`, `publicado`, `creado_por` (FK `User`).
- **`HistorialDescargas` (`líneas 81-95`):** `documento`, `usuario`, `fecha_descarga`, `ip_address`, `user_agent`.
- **`ComunicadoPadres` (`líneas 97-122`):** `titulo`, `contenido`, `urgencia`, `dirigido_a`, `cursos_objetivo` (M2M `academico.Curso`), `publicado_por`, `fecha_vencimiento`, `activo`, `leido_count`.

#### URLs, Vistas, Forms y Templates (`apps/documentos/urls.py`, `views.py`, `forms.py`)
- **URLs (namespace `'documentos'`):** `''`, `<int:pk>/`, `<int:pk>/descargar/`, `mis/`, `material-estudio/`, `comunicados/`, `gestion/`, `gestion/<int:pk>/eliminar/`, `categorias/`, `categorias/<int:pk>/eliminar/`.
- **Bugs y Fallas Graves:**
  - **`DocumentoForm` (`forms.py:13-25,57-60,81`):** `Meta.fields` **no incluye `'curso'`**, pero `__init__` manipula `self.fields['curso']` -> **`KeyError: 'curso'`** cada vez que un profesor o administrativo instancia el formulario (rompe `gestion_documentos` POST y `subir_documento`).
  - **Bypass de control de acceso (`views.py:110-121`):** En `documentos_list`, si un usuario autenticado **no tiene `PerfilUsuario`**, la condición `if perfil:` es falsa y **no aplica filtro de visibilidad**, mostrando documentos `'privado'`, `'solo_profesores'` y `'solo_administrativos'`.
  - **Eliminación vía GET (`views.py:43-55,78-94`):** `eliminar_documento` y `eliminar_categoria` eliminan objetos mediante peticiones `GET`.
  - **`comunicado_padres` (`views.py:338-369`):** Usa `Q(cursos_objetivo__isnull=True)` unido con `OR` (`|`) a `dirigido_a`, permitiendo fugas entre audiencias; además renderiza `documentos/documentos_list.html` pasando `{"comunicados": qs}` cuando ese template espera `page_obj`.
  - **Validación ausente en `?categoria=` (`views.py:133`):** `qs.filter(categoria__id=categoria)` lanza `ValueError` (Error 500) con strings no numéricos.
  - **`gestion_documentos.html:68-69`:** Etiqueta `<td class="text-end">` sin cerrar y sin botones de descarga/eliminación.
  - **`material_estudio` (`views.py:396-503`):** Une manualmente en memoria `Documento` + `RecursoAcademico` sin paginación y lee `rec.archivo.size` uno a uno desde disco en cada carga.

---

### 2.8 App `mensajeria` (`apps/mensajeria/`)

#### Propósito Real y Archivos
Sistema de mensajería interna 1:1 entre estudiante y profesor con adjuntos, contadores de no leídos, rate limiting en BD y formulario de contacto institucional (`ContactoColegio`).

- **Archivos Python:** `__init__.py`, `apps.py`, `models.py` (297 líneas), `forms.py` (367 líneas), `admin.py` (206 líneas), `services.py` (**0 bytes**), `urls.py` (39 líneas), `views.py` (567 líneas), `tests.py` (589 líneas), `management/commands/setup_mensajeria.py`, `fixtures/seed_mensajeria.json`, `templatetags/mensajeria_tags.py`, `migrations/0001`..`0005`.
- **Archivos muertos / corruptos:**
  - `apps/mensajeria/models` (sin extensión `.py`, 5708 bytes): borrador antiguo e incompatible de modelos.
  - `apps/mensajeria/templates/mens` (sin extensión, 11390 bytes): archivo HTML truncado/residual.

#### Modelos (`apps/mensajeria/models.py`)
- **`Conversacion` (`líneas 13-84`):** FK `alumno`, FK `profesor`, `UniqueConstraint(['alumno', 'profesor'])`, `no_leidos_alumno`, `no_leidos_profesor`, `ultimo_mensaje_en`, método `puede_acceder(usuario)` y `marcar_como_leido(usuario)` (`@transaction.atomic`).
- **`Mensaje` (`líneas 87-237`):** FK `conversacion`, FK `autor`, FK `receptor`, `asunto`, `contenido`, `adjunto` (`FileField` con `FileExtensionValidator(['pdf', 'jpg', 'jpeg', 'png', 'doc', 'docx'])`), `leido`. Índices compuestos en `(conversacion, fecha_creacion)`, `(autor, fecha_creacion)` y `(receptor, fecha_creacion)`.
  - **`save()` (`líneas 197-207`):** Ejecuta `self.full_clean()` y actualiza atómicamente con `F()` los contadores en `Conversacion`.
  - **Bug en `_validar_archivo_adjunto()` (`líneas 193-194`):** Valida `if '/' in self.adjunto.name`. Cuando se vuelve a guardar un `Mensaje` existente con adjunto, Django ya antepuso `'mensajeria/adjuntos/...'` al `name`, por lo que `full_clean()` falla con `ValidationError("Nombre de archivo no válido")`.
- **`ConfiguracionMensajeria` (`líneas 240-252`):** `notificaciones_activas`, `limite_adjuntos_por_minuto`.
- **`RateLimit` (`líneas 255-271`):** Almacena eventos en BD (`usuario`, `timestamp`, `tipo_accion`, `ip_address`).
- **`ContactoColegio` (`líneas 277-297`):** Almacena mensajes de contacto (`user`, `nombre`, `correo`, `asunto`, `mensaje`). *(No registrado en `admin.py`).*

#### URLs, Vistas, Forms y Templates
- **URLs (`apps/mensajeria/urls.py`, namespace `'mensajeria'`):** 12 rutas bajo `/mensajeria/`: `''`, `bandeja/`, `enviados/`, `mensaje/<int:mensaje_id>/`, `profesor/enviar/`, `contacto/`, `conversacion/<int:conversacion_id>/`, `nueva/`, `conversacion/<int:conversacion_id>/enviar/`, `conversacion/<int:conversacion_id>/leido/`, `conversacion/<int:conversacion_id>/eliminar/`, `destacados/`, `gestion/`.
- **Bugs Críticos Detectados:**
  1. **`apps/mensajeria/templatetags/mensajeria_tags.py:13-18`:** La función `mensajeria_otro_participante` solo contiene su docstring y omite el `return`, por lo que aunque no rompe la carga del módulo, **retorna siempre `None` silenciosamente** cuando es invocada desde templates.
  2. **Desajuste de nombres de Grupos (`views.py:70-71` vs `populate_data.py:75`):** `conversaciones_list` comprueba `groups.filter(name="Alumno")` y `name="Profesor"` en singular, pero el resto del proyecto crea `'Estudiantes'` y `'Profesores'` en plural.
  3. **`RateLimit` con IP falsa (`forms.py:123,131,252,328,341`):** Todos los registros de `RateLimit` guardan `'127.0.0.1'` hardcodeado, y `profesor_redactar` (`views.py:216-222`) omite llamar a `form.registrar_actividad()`.
  4. **`mensajes_destacados` (`views.py:498`):** Usa `Q(adjunto__isnull=False)`, lo cual en Django siempre incluye filas con `adjunto=""` (todos los mensajes), y el template asociado usa el filtro `mensajeria_otro_participante` que retorna `None`.
  5. **`conversacion_detail.html:192,353-356`:** Enlace GET a `marcar_leido` (que exige POST y devuelve 400); y llama a `conversacion.get_contador_no_leidos` sin parámetro `usuario`.
  6. **`conversacion_detail.html:424-444`:** Polling cada 30s descargando todo el HTML completo de la conversación vía `fetch(window.location.href)`.
  7. **`gestion_mensajeria.html:59`:** Itera `recientes`, variable no enviada en el contexto de `views.gestion_mensajeria`.
  8. **Apoderados bloqueados:** `verificar_rol_mensajeria` (`views.py:22-27`) solo admite `estudiante` y `profesor`, dejando fuera a `apoderado`.


---

### 2.9 App `talleres` (`apps/talleres/`)

#### Propósito real y listado de archivos
Cascarón vacío dejado a medias. Está declarada en `INSTALLED_APPS` (`config/settings.py:90`), pero **no posee URLs, modelos, vistas, migraciones ni templates**.
- `apps/talleres/apps.py` (6 líneas): `TalleresConfig` (`name = 'talleres'`).
- `apps/talleres/models.py` (3 líneas), `admin.py` (3 líneas), `views.py` (3 líneas), `tests.py` (3 líneas): solo comentarios placeholder de `startapp`.
- `apps/talleres/services.py`: **0 bytes** (archivo vacío).
- **Migraciones:** `manage.py showmigrations` reporta `talleres (no migrations)`.
- **Conexión en UI:** En `apps/usuarios/templates/usuarios/panel.html:54`, el acceso a "Talleres" dispara `alert('Próximamente disponible')`.

---

### 2.10 App `tareas` (`apps/tareas/`)

#### Propósito real y listado de archivos
Módulo de asignación de tareas por parte de docentes y envío/revisión de entregas para estudiantes.
- `apps/tareas/__init__.py` (4 líneas), `apps.py` (5 líneas): `TareasConfig` (`name = 'tareas'`).
- `apps/tareas/models.py` (158 líneas).
- `apps/tareas/admin.py` (45 líneas).
- `apps/tareas/urls.py` (16 líneas).
- `apps/tareas/views.py` (262 líneas).
- `apps/tareas/tests.py` (3 líneas): vacío (sin tests).
- **Templates existentes (3):**
  - `apps/tareas/templates/tareas/estudiante/mis_tareas.html` (81 líneas)
  - `apps/tareas/templates/tareas/profesor/crear_tarea.html` (89 líneas)
  - `apps/tareas/templates/tareas/profesor/lista_tareas.html` (121 líneas)
- **Templates faltantes referenciados en `views.py` (3):**
  - `tareas/profesor/ver_entregas.html` (`views.py:132`)
  - `tareas/profesor/calificar_entrega.html` (`views.py:158`)
  - `tareas/estudiante/entregar_tarea.html` (`views.py:259`)

#### Modelos completos (`apps/tareas/models.py`)
1. `Tarea` (`models.py:11-84`):
   - `uuid` (`UUIDField`, `unique=True`, `db_index=True`, `editable=False`), `titulo`, `descripcion`, `tipo` (`choices` en modelo), `curso` (`FK` a `academico.Curso`), `asignatura` (`FK` a `academico.Asignatura`), `profesor` (`FK` a `User`), `fecha_asignacion`, `fecha_entrega`, `hora_limite`, `puntaje_maximo`, `archivo_adjunto`, `estado`, `permite_entrega_tardia`.
2. `Entrega` (`models.py:86-158`):
   - `uuid` (`UUIDField`, `unique=True`, `db_index=True`, `editable=False`), `tarea` (`FK` a `Tarea`), `estudiante` (`FK` a `User`), `archivo` (obligatorio), `comentario_estudiante`, `fecha_entrega`, `entrega_tardia`, `puntaje`, `comentario_profesor`, `fecha_revision`, `estado`.
   - `Meta`: `unique_together = ['tarea', 'estudiante']`.

#### URLs, Vistas y Lógica (`apps/tareas/urls.py`, `apps/tareas/views.py`)
- **Rutas profesor:**
  - `lista_tareas_profesor`: lista tareas del profesor con filtro `?estado=...` y paginación. En `lista_tareas.html:111,115`, los enlaces de paginación omiten conservar el parámetro `?estado=...`.
  - `crear_tarea` (`views.py:78-105`): lee campos directo de `request.POST` (`titulo`, `descripcion`, `tipo`, `curso`, `asignatura`, `puntaje_maximo`, etc.) **sin `ModelForm` ni validación** de tipo/rango/`choices`. Tampoco valida que `curso_id` y `asignatura_id` pertenezcan realmente al profesor autenticado, ni valida extensión, tamaño o MIME del `archivo_adjunto` subido.
  - `ver_entregas` (`views.py:132`): intenta renderizar `'tareas/profesor/ver_entregas.html'` (**no existe -> `TemplateDoesNotExist`**).
  - `calificar_entrega` (`views.py:145-158`): asigna `entrega.puntaje = request.POST.get('puntaje')` en la línea 149 **sin convertir/validar decimal ni rango respecto a `puntaje_maximo`** (riesgo de `DataError`/`IntegrityError` o puntajes negativos/fuera de escala) e intenta renderizar `'tareas/profesor/calificar_entrega.html'` (**no existe -> `TemplateDoesNotExist`**).
- **Rutas estudiante:**
  - `mis_tareas`: lista tareas y estado de entrega del alumno (`tareas/estudiante/mis_tareas.html`).
  - `entregar_tarea` (`views.py:234-259`): recibe `archivo` sin validación de extensión/tamaño/MIME; en re-entrega (`entrega_existente`, líneas 240-255) realiza read-modify-write sin transacción atómica ni `select_for_update()` (condición de carrera ante envíos simultáneos), ignora `tarea.permite_entrega_tardia` y no recalcula `entrega_tardia` al actualizar; en `GET` intenta renderizar `'tareas/estudiante/entregar_tarea.html'` (**no existe -> `TemplateDoesNotExist`**).

#### Hallazgos críticos en `tareas`
1. **3 flujos principales completamente rotos en ejecución (`TemplateDoesNotExist`):** entregar tarea como estudiante, ver entregas como profesor y calificar entregas como profesor apuntan a templates inexistentes.
2. **Inyección de datos inválidos / falta de validación (`views.py:78-105, 145-149`):** captura cruda de `request.POST` sin `Form`, sin autorización de curso/asignatura por profesor y sin validación de archivos adjuntos/entregados.
3. **Condición de carrera e inconsistencia en `entregar_tarea` (`views.py:240-255`):** sin bloqueo de fila (`select_for_update`), ignora `permite_entrega_tardia` y mantiene desactualizado `entrega_tardia` en re-envíos.

---

### 2.11 App `usuarios` (`apps/usuarios/`)

#### Propósito real y listado de archivos
Gestión de autenticación, perfiles por rol, vínculo apoderado-pupilo, matrícula rápida, importación masiva y paneles principales por rol.
- `apps/usuarios/apps.py` (6 líneas): `UsuariosConfig`.
- `apps/usuarios/models.py` (107 líneas).
- `apps/usuarios/forms.py` (224 líneas).
- `apps/usuarios/mixins.py` (106 líneas).
- `apps/usuarios/services.py` (82 líneas).
- `apps/usuarios/admin.py` (424 líneas).
- `apps/usuarios/urls.py` (52 líneas).
- `apps/usuarios/apoderado_views.py` (206 líneas).
- `apps/usuarios/views.py` (760 líneas).
- `apps/usuarios/management/commands/cleanup_students.py` (46 líneas).
- `apps/usuarios/make_staff.py` (48 líneas): script suelto dentro de la app (deuda técnica/higiene).
- **Colisión de tests:** coexisten `apps/usuarios/tests.py` (3 líneas, vacío) y la carpeta `apps/usuarios/tests/` (`test_import.py` 49 líneas, `test_login.py` 69 líneas), lo que puede interferir con el descubrimiento estándar de `unittest`/`manage.py test` si existe módulo y paquete homónimos.
- **Templates (19 archivos en `apps/usuarios/templates/`):**
  - `admin/usuarios/` (templates custom de importación/admin)
  - `usuarios/`: `cambiar_password.html`, `editar_usuario.html`, `gestion_usuarios.html`, `login.html`, `login_role.html`, `matricular_alumno.html`, `panel.html`, `panel_estudiante.html`, `panel_profesor.html`, `perfil.html`, `registrar.html`
  - `usuarios/apoderado/`: `asistencia_pupilo.html`, `notas_pupilo.html`, `panel_apoderado.html`, `resumen_pupilo.html`
  - **Template faltante:** `usuarios/apoderado/sin_pupilos.html` (`apoderado_views.py:61`).

#### Modelos completos (`apps/usuarios/models.py`)
1. `PerfilUsuario` (`models.py:6-80`):
   - `user` (`OneToOneField(User, related_name='perfil')`), `uuid` (`UUIDField`, `unique=True`, `db_index=True`), `rut` (`CharField(max_length=12, unique=True)`).
   - `tipo_usuario` (`choices`: `'estudiante'`, `'apoderado'`, `'profesor'`, `'administrativo'`, `'directivo'`).
   - Campos adicionales: `telefono`, `telefono_estudiante`, `telefono_apoderado`, `foto_perfil`, `direccion`, `fecha_nacimiento`, `promedio_general`, `activo`.
2. `Pupilo` (`models.py:82-107`):
   - `uuid`, `apoderado` (`FK` a `PerfilUsuario`), `estudiante` (`FK` a `PerfilUsuario`), `vinculo`, `es_apoderado_principal`.
   - `Meta`: `unique_together = ['apoderado', 'estudiante']`.

#### Vistas, Forms, Mixins, Admin y Templates (`usuarios/`)
- **Registro público con escalamiento de privilegios (`usuarios/forms.py:20-23`, `usuarios/views.py:91-123`):** `registrar_usuario` no exige autenticación (`@login_required`) y expone `PerfilUsuarioRegistrationForm` con `fields = ['rut', 'tipo_usuario']`. Cualquier usuario anónimo puede enviarse en el POST `tipo_usuario='directivo'`, `'administrativo'` o `'profesor'`. Además captura `Exception as e` mostrando `str(e)` en mensajes al usuario (`views.py:106-107`).
- **Rate limit de login evadible (`usuarios/views.py:33-40, 126-177`):** `get_client_ip` toma el primer valor de `HTTP_X_FORWARDED_FOR.split(',')[0]` sin validar proxies confiables. Falsificando la cabecera `X-Forwarded-For` se esquiva el bloqueo de 5 intentos / 15 min (guardado además en `LocMemCache` no compartido entre workers).
- **Operaciones destructivas/de sesión por GET (`usuarios/views.py:268-270, 721-760`):** `logout_usuario` y `eliminar_usuario` permiten mutación por `GET`; `gestion_usuarios.html:372` construye el enlace `GET` para eliminar usuarios.
- **Paneles y redirecciones (`usuarios/views.py:378-396`):** `ctx.update(...)` aparece duplicado dos veces (`líneas 378-390`), y un usuario con rol `apoderado` que entra a `panel()` (`línea 396`) renderiza el genérico `usuarios/panel.html` en vez de redirigir o mostrar `panel_apoderado`.
- **Matrícula rápida rota (`usuarios/views.py:504-540`):** crea o reutiliza cuenta de apoderado y genera contraseña temporal aleatoria con `secrets.token_urlsafe(8)`, pero **no crea el registro `Pupilo(apoderado=..., estudiante=...)`** (`línea 533` comentada `# Link no soportado`) ni muestra o envía la contraseña generada.
- **Importación masiva en Admin (`usuarios/admin.py:186-187`):** genera cuentas cuya contraseña inicial es `rut_limpio[:6]` (altamente predecible) y no valida dígito verificador del RUT.
- **Apoderados (`apoderado_views.py` y `mixins.py`):**
  - `apoderado_views.py:61`: si un apoderado no tiene pupilos asociados intenta renderizar `'usuarios/apoderado/sin_pupilos.html'` (**no existe -> `TemplateDoesNotExist`**).
  - Inconsistencia de identificador: `apoderado_views.py:79,145,179` y `mixins.py:52,96,103` usan `estudiante_id` como `PerfilUsuario.id`, mientras `academico` usa `User.id`. En `mixins.py:96`, `int(estudiante_id)` carece de manejo de `ValueError`/`TypeError`.
- **Templates rotos o con bugs en `usuarios/templates/`:**
  - `usuarios/panel.html`: **6 tags `{{ ... }}` partidos en múltiples líneas** (`líneas 20-21, 177-180, 200-202, 263-264, 289-290, 341-342` -> **`TemplateSyntaxError`**); enlace roto `{% url 'calendario:calendario_usuario' %}` en `línea 102` (el nombre real es `'calendario:mi_calendario'` -> **`NoReverseMatch`**); `alert('Próximamente disponible')` en `línea 54`.
  - `usuarios/panel_profesor.html`: `línea 89` muestra un valor hardcodeado `3` en la tarjeta "Mensajes Nuevos"; `línea 301` envía el nombre del docente a terceros (`https://ui-avatars.com/api/...`); `línea 328` tiene clase CSS rota `bi bi- megaphone-fill`.
  - `usuarios/gestion_usuarios.html`: `líneas 56-57` filtran por `?tipo=administrador` cuando la vista (`views.py:571`) filtra `'administrativo'` (pestaña siempre vacía); `líneas 139, 158` interpolan `{{ perfil.user.get_full_name }}` dentro de `onclick="..."` sin `|escapejs` (vector XSS DOM/almacenado).
  - **Templates de apoderado rotos (`TemplateSyntaxError`):**
    - `apoderado/asistencia_pupilo.html:11-12` (tag partido; además `líneas 85-92` clasifican cualquier estado distinto de `presente`/`ausente`, incluido `justificado`, como `Tardanza`).
    - `apoderado/notas_pupilo.html:11-12` (tag partido).
    - `apoderado/panel_apoderado.html:44-45` (tag partido).
    - `apoderado/resumen_pupilo.html:32-33` (tag partido) y `líneas 60, 63` (`{{ porcentaje_asistencia >= 85|yesno:'success,warning' }}`, sintaxis inválida en Django Templates -> **`TemplateSyntaxError`**).


---

### 2.12 Scripts Residuales (`scripts/`) y Documentación Existente (`docs/`)

#### Documentación en `docs/` (4 archivos revisados)
- `docs/TECHNICAL_DOC.md` (300 líneas), `docs/api_spec.md` (480 líneas), `docs/AUDITORIA_CODIGO.md` (606 líneas), `docs/PLAN_REMEDIACION.md` (56 líneas):
  - Describen la arquitectura "Schoolar OS" (*Skeleton & Fleet*, PostgreSQL 15 en producción, API REST JWT con SimpleJWT, `token_blacklist`, rate limiting en Nginx y código generado `COLE-W1D9`).
  - **Desfase real con el repositorio:** `AUDITORIA_CODIGO.md` cita líneas de `config/settings.py` que ya no existen (ej. líneas 402-425, cuando hoy `settings.py` termina en la línea 372 porque el bloque DRF/SimpleJWT/CORS fue removido o dejado fuera), mientras casi todos los hallazgos críticos documentados en `PLAN_REMEDIACION.md` (rate limit JWT, `TareaForm`, `select_for_update` en entregas, N+1 de apoderado, `random` en `ColegioConfig`) permanecen sin resolver.

#### Scripts en `scripts/` y `scripts/maintenance/`
- **Scripts destructivos / mutadores directos de BD (sin confirmación interactiva):**
  - `scripts/maintenance/wipe_database.py` (64 líneas): elimina todas las tablas académicas y todos los `User`/`PerfilUsuario` que no sean superusuarios sin confirmación previa.
  - `scripts/maintenance/reset_users.py` (82 líneas): borra todos los no-superusuarios y recrea usuarios de prueba (`profesor1`, `alumno1`) con contraseñas hardcodeadas `[ENMASCARADO]`; además tiene un bug en líneas 37 y 66 (`PerfilUsuario.objects.get_or_create(usuario=...)`, campo inexistente).
  - `scripts/maintenance/create_admin.py` (30 líneas): crea o sobreescribe el superusuario `admin` con contraseña hardcodeada (`[ENMASCARADO]`).
  - `scripts/maintenance/fix_password.py` (74 líneas), `scripts/maintenance/fix_permissions.py` (31 líneas), `scripts/maintenance/delete_target_user.py` (32 líneas), `scripts/populate_students.py` (115 líneas): manipulan usuarios, contraseñas de prueba hardcodeadas y permisos en BD directamente.
- **Exposición de PII / Hashes / RUTs:**
  - `scripts/maintenance/export_all_users.py` (56 líneas): generó `todos_los_usuarios.csv` en la raíz del proyecto volcando `user.password` (hash completo `pbkdf2_sha256`), correos y nombres.
  - `scripts/ruts_list.txt` (8 líneas) y `scripts/ruts_output.txt` (8 líneas): listados residuales en texto plano (y con mojibake Windows-1252/CP850 en `ruts_output.txt`) con nombres completos, usernames y RUTs reales/de prueba.
- **Scripts reactivos de parcheo de templates y auditorías previas (~35 archivos):**
  - `scripts/force_fix_*.py` (12+ archivos como `force_fix_anotaciones.py`, `force_fix_calificaciones.py`, `force_fix_panel_estudiante.py`, `maintenance/super_force_fix.py`, `maintenance/force_fix_panel.py`, etc.): reescriben plantillas HTML completas desde strings hardcodeados con rutas locales quemadas (`C:\Users\crist\...`).
  - `scripts/master_audit.py`, `full_project_audit.py`, `strict_audit.py`, `ultra_scan.py`, `validate_templates_strict.py`, `maintenance/check_url_names.py`, `security_audit.py`, `smoke_test.py`: herramientas ad-hoc de diagnóstico que evidencian las repetidas iteraciones de reparación manual. *(Nota: `ultra_scan.py:4` y `validate_templates_strict.py:8` tienen rutas hardcodeadas `C:\Users\crist\...` que fallan en otra máquina).*
  - `scripts/validate_critical_flows.py`, `verify_full_actions.py`, `verify_activity_log.py`, `verify_grading.py`, `maintenance/verify_annotations_feature.py`: pseudo-tests fuera de Django `TestCase` que escriben/borran datos directamente en `db.sqlite3` real al ejecutarse.


---

## 3. Mapa Real de Errores, Bugs y Contradicciones

### 3.1 Contradicciones de Arquitectura y Configuración
1. **Dos proyectos fusionados a medias ("Liceo Juan Bautista" vs "Schoolar OS"):**
   - `.cursorrules` y `backend_context.md` definen roles `superusuario`, `admin_alto`, `admin_bajo`, UUIDs obligatorios y microservicios/API REST; el código real implementa `estudiante`, `apoderado`, `profesor`, `administrativo`, `directivo` (`apps/usuarios/models.py:8-14`) y expone PKs enteras (`int:pk`) en casi todas las URLs web.
2. **PostgreSQL en Docker desconectado de Django (`config/settings.py:133-138` vs `docker-compose.prod.yml`):**
   - `dj_database_url` y `psycopg2-binary` están instalados, y `docker-compose.prod.yml` inyecta `DATABASE_URL` hacia Postgres 15, pero `config/settings.py` mantiene `sqlite3` hardcodeado sobre `db.sqlite3`.
3. **App `api` y DRF fuera de `INSTALLED_APPS` (`config/settings.py:74-96` vs `config/urls.py:19`):**
   - `config/urls.py` enruta `path('api/', include('api.urls', namespace='api'))`, pero `settings.py` no registra `'api'`, `'rest_framework'`, `'rest_framework_simplejwt'`, `'rest_framework_simplejwt.token_blacklist'` ni `'corsheaders'`, y tampoco define `REST_FRAMEWORK` ni `SIMPLE_JWT`.
4. **Colisión de `/api/notificaciones/` (`apps/core/urls.py:15-17` vs `apps/api/urls.py:36-37`):**
   - `core.urls` se incluye en `''` antes que `api.urls`, secuestrando `/api/notificaciones/`, `/api/notificaciones/<id>/leer/` y `/api/notificaciones/leer-todas/`. Además, `templates/base.html:476-548` asume el contrato viejo de `core` (IDs enteros y `GET`) en lugar del contrato de `api` (UUID y `POST`).
5. **Directiva de estáticos obsoleta (`config/settings.py:179`):**
   - Define `STATICFILES_STORAGE = "whitenoise.storage.CompressedManifestStaticFilesStorage"` (eliminado en Django 5.1+/6.0 a favor de `STORAGES`).
6. **Envío de correos inerte (`config/settings.py:270-275`):**
   - `EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'` hardcodeado sin leer variables `.env`.
7. **`Dockerfile` de desarrollo sintácticamente inválido (`Dockerfile:1`):**
   - Comienza con `67FROM python:3.11-slim` (corrupto, impide `docker build`).
8. **Redis inexistente pese a documentación (`docker-compose.prod.yml`):**
   - El encabezado declara `Stack: Django + PostgreSQL + Redis + Nginx`, pero no hay servicio Redis ni `CACHES` configurado.

### 3.2 Errores Fatales en Tiempo de Ejecución (Excepciones Garantizadas)
| Módulo | Ubicación Exacta | Tipo de Error | Causa Real |
|---|---|---|---|
| `academico` | `apps/academico/templates/academico/registrar_notas_curso.html:42-43` | `TemplateSyntaxError` | Etiqueta `{% if` partida en dos líneas y `==` sin espacios; Django lanza `Invalid block tag on line 43: 'endif'`. |
| `usuarios` | `apps/usuarios/templates/usuarios/apoderado/resumen_pupilo.html:60,63` | `TemplateSyntaxError` | Sintaxis inválida en Django Templates: `{{ porcentaje_asistencia >= 85\|yesno:'success,warning' }}`. |
| `usuarios` | `apps/usuarios/templates/usuarios/panel.html:102` | `NoReverseMatch` | Referencia `{% url 'calendario:calendario_usuario' %}`; el `name` registrado en `calendario/urls.py` es `calendario:mi_calendario`. |
| `academico` | `apps/academico/views.py:949-1029` | `NoReverseMatch` | Vistas de anotaciones redirigen a `'core:home'`, pero `core/urls.py` no usa namespace `core` (la ruta es `'home'`). |
| `academico` | `apps/academico/utils.py:112` | `FieldError` | `Asignatura.objects.filter(curso__inscripciones__estudiante=alumno)` usa relaciones inexistentes (`Asignatura` no tiene `curso` y `InscripcionCurso` usa `related_name='estudiantes'`). |
| `academico` | `apps/academico/views.py:490` | `FieldError` | `mis_asignaturas` filtra `Asignatura` por `horario__curso__in=...`, cuando el reverse real de `HorarioClases.asignatura` es `horarioclases`. |
| `academico` | `apps/academico/views.py:894` | `IntegrityError` | `gestion_asignaturas` crea `Asignatura(nombre=nombre)` sin `codigo`, repitiendo `codigo=""` sobre campo `unique=True` desde la segunda asignatura. |
| `administrativo` | `apps/administrativo/views.py:69-74` | `NameError` | `gestion_cursos` usa `Q(...)` para búsqueda `?q=...` sin haber importado `Q`. |
| `documentos` | `apps/documentos/forms.py:13-25,57-60,81` | `KeyError` | `DocumentoForm.Meta.fields` omite `'curso'`, pero `__init__` intenta configurar `self.fields['curso']`. |
| `api` | `apps/api/views.py:268-282` (línea 277) | `AssertionError` | `NotificacionesListView.get_queryset()` hace slice `[:50]` y `list()` llama `.filter(leida=False).count()` después del slice. |
| `mensajeria` | `apps/mensajeria/models.py:193-194` | `ValidationError` | `_validar_archivo_adjunto` rechaza `'/' in self.adjunto.name`; al re-guardar un mensaje ya almacenado en `'mensajeria/adjuntos/...'`, falla `full_clean()`. |
| `tareas` | `apps/tareas/views.py:132,158,259` | `TemplateDoesNotExist` | Faltan 3 templates: `tareas/profesor/ver_entregas.html`, `tareas/profesor/calificar_entrega.html` y `tareas/estudiante/entregar_tarea.html`. |
| `usuarios` | `apps/usuarios/apoderado_views.py:61` | `TemplateDoesNotExist` | Cuando un apoderado no tiene pupilos intenta cargar `'usuarios/apoderado/sin_pupilos.html'`, inexistente. |

### 3.3 Bugs Funcionales, Inconsistencias y Lógica Incompleta
- **Tags `{{ ... }}` partidos en múltiples líneas (riesgo de fallo / render roto):** Detectados en `academico/estudiante_dashboard.html:13-14,291-292` (además 2 `</div>` sobrantes en líneas 77-78), `academico/anotaciones/lista_anotaciones.html:63-67,72-73`, `academico/mis_cursos.html:45-47`, `academico/profesor_gestionar_calificaciones.html:26-27,40-41,45-46`, `academico/profesor_panel.html`, `administrativo/historial_actividad.html:144,149-150,155`, `administrativo/monitor_recursos.html:103-104,138,143-144,149`, `usuarios/panel.html:20-21,177-180,200-202,263-264,289-290,341-342` y los 4 templates de `usuarios/apoderado/`.
- **Matrícula rápida incompleta (`usuarios/views.py:504-540`):** Crea usuario del apoderado con contraseña aleatoria sin mostrarla/enviarla y **no crea el vínculo `Pupilo`** (`línea 533` comentada `# Link no soportado`).
- **Inconsistencia de IDs de alumno entre apps:** `usuarios/apoderado_views.py` y `usuarios/mixins.py` reciben `PerfilUsuario.id` como `estudiante_id`; `academico` recibe `User.id`.
- **`mensajeria_tags.py:13-18`:** `mensajeria_otro_participante` solo contiene un docstring sin `return`, devolviendo siempre `None`.
- **`mensajeria/views.py:70-71` vs `core/populate_data.py:75`:** Busca grupos `'Alumno'`/`'Profesor'` en singular cuando el sistema crea `'Estudiantes'` y `'Profesores'` en plural.
- **`mensajeria/views.py:498` (`mensajes_destacados`):** `Q(adjunto__isnull=False)` en Django retorna también filas con `adjunto=""` (prácticamente todos los mensajes).
- **`mensajeria/templates/mensajeria/conversacion_detail.html:192,353-356`:** Enlace GET a `marcar_leido` (que exige POST) e invocación de `conversacion.get_contador_no_leidos` sin pasar el argumento `usuario`.
- **`mensajeria/templates/mensajeria/gestion_mensajeria.html:59`:** Itera `recientes`, variable no enviada en el contexto de la vista.
- **Filtro roto de usuarios administrativos (`usuarios/templates/usuarios/gestion_usuarios.html:56-57` vs `usuarios/views.py:571`):** La pestaña envía `?tipo=administrador` pero el modelo/vista filtra `'administrativo'`.
- **`usuarios/templates/usuarios/panel_profesor.html:89,328`:** Muestra un `3` hardcodeado en "Mensajes Nuevos" y clase rota `bi bi- megaphone-fill`.
- **`usuarios/apoderado/asistencia_pupilo.html:85-92`:** Clasifica `justificado` dentro del `else` como `Tardanza`.
- **Incompatibilidad en `academico`:**
  - `gestion_cursos.html:38` lee `curso.inscripciones.count` (inexistente; el `related_name` es `estudiantes`).
  - `editar_curso.html:28-38` ofrece niveles `1..12`, pero `Curso.nivel` tiene `max_length=1` (`'1'..'4'`).
  - `mis_asistencias.html:121,134,146,159` usa conteos absolutos como porcentaje `width: {{ ... }}%`.
  - `Calificacion.Meta.unique_together` (`academico/models.py:134`) no incluye `semestre` ni `año`, impidiendo reutilizar `numero_evaluacion` entre semestres; `profesor_views.py:233` fuerza `'semestre': '1'`.
  - `profesor_views.py:329-332`: checkbox `incluir_apoderados` en envío de correos no hace nada (`pass`).
- **Incompatibilidad en `comunicacion`:** `noticias_list` filtra `Noticia.categoria` usando nombres de `CategoriaNoticia` (modelo desconectado que difiere en mayúsculas/tildes), `gestion_noticias.html:47` consulta `noticia.destacada` en vez de `noticia.destacado`, y `ConfirmacionLectura` no tiene vistas ni URLs.
- **Incompatibilidad en `documentos`:** `comunicado_padres` pasa `{"comunicados": qs}` al template `documentos_list.html` que espera `page_obj`; `gestion_documentos.html:68-69` deja `<td>` sin cerrar y sin acciones.
- **Incompatibilidad en `calendario`:** `calendario.html:58` abre `#modalNuevoEvento` inexistente; `eventos_json` mezcla `eventos | eventos_curso` (`views.py:83`) saltándose el filtro de fechas `start`/`end` en `eventos_curso`.
- **Incompatibilidad en `core`:** `contacto` (`views.py:14-26`) no envía correo ni guarda en BD; `generate_school_code.py` no hace ningún POST al supuesto Directorio Central; `configuracion_sistema` (`views.py:29-58`) no valida `anio` numérico.
- **Incompatibilidad en `administrativo`:** Botones "Compartir" y "Exportar" en `dashboard.html` sin handler; `carga_masiva_estudiantes` y `profesores` dicen generar clave con primeros 6 dígitos del RUT cuando en realidad crean `secrets.token_urlsafe(8)` oculta; paginación de `historial_actividad.html` y `monitor_recursos.html` pasa `?usuario=None` generando `ValueError` en `int(...)` (`views.py:471,531,540`).
- **Errores no validados en `tareas`:** `entregar_tarea` ignora `permite_entrega_tardia`, `lista_tareas.html:111,115` pierde `?estado=` al paginar, y `calificar_entrega` guarda string crudo en `puntaje` sin validar decimal ni rango.

### 3.4 Archivos Muertos, Duplicados, Vacíos o Corruptos
- **Archivos de 0 bytes:** `audit_output.txt`, `config/__init__.py`, `apps/comunicacion/services.py`, `apps/core/services.py`, `apps/documentos/services.py`, `apps/mensajeria/services.py`, `apps/talleres/services.py`.
- **Basura / backups / nombres sin extensión:**
  - `apps/academico/templates/academico/curso_inscripciones.html.bak`
  - `apps/comunicacion/templates/comunicacion/noticias_list_clean.html` (2311 líneas con códigos ASCII decimales).
  - `apps/mensajeria/models` (sin `.py`, 5708 bytes) y `apps/mensajeria/templates/mens` (sin `.html`, 11390 bytes).
  - `apps/usuarios/make_staff.py` (script manual dentro de la app).
  - Raíz contaminada con `audit_report.txt`, `audit_results.txt`, `backend_context.json`, `backend_context.md`, `test_output.txt`, `tmp_scan.log`, `validation_report.txt`, `validation_results.txt`, `todos_los_usuarios.csv`.
  - `scripts/` y `scripts/maintenance/` con ~35 scripts reactivos `force_fix_*.py`, auditorías duplicadas y `reset_users.py:37,66` roto (`usuario=`).
- **Templates huérfanos / sombreados:** `apps/academico/templates/academico/profesor_panel.html`, `apps/academico/templates/academico/pdf/informe_notas.html` (sombreado por `templates/academico/pdf/informe_notas.html`), `apps/core/templates/core/reglamentos.html`, `apps/documentos/templates/documentos/examenes_calendario.html`, `apps/documentos/templates/documentos/subir_documento.html`.
- **Código duplicado:** `templatetags/dict_extras.py` (raíz) vs `apps/academico/templatetags/dict_extras.py`; `templatetags/mensajeria_extras.py` (raíz) vs `apps/mensajeria/templatetags/mensajeria_tags.py`; `academico/views.py` duplicando lógica con `profesor_views.py`; `ctx.update(...)` repetido en `usuarios/views.py:378-390`.

---

## 4. Vulnerabilidades de Seguridad Reales

1. **Escalamiento de privilegios en auto-registro público (`apps/usuarios/forms.py:20-23`, `apps/usuarios/views.py:91-123`):**
   - La vista pública `registrar_usuario` no requiere autenticación y utiliza `PerfilUsuarioRegistrationForm`, que expone `'tipo_usuario'` en `Meta.fields`. Cualquier atacante anónimo puede enviar `tipo_usuario=directivo` o `administrativo` en el POST y obtener acceso privilegido inmediato.
2. **Profesores promovidos a administradores del panel operativo (`apps/academico/management/commands/setup_professors_permissions.py` + `apps/administrativo/views.py`):**
   - `setup_professors_permissions` asigna `is_staff=True` a todos los profesores. En `administrativo/views.py`, el check `es_administrativo_check` autoriza a cualquier usuario con `user.is_staff`, otorgando a todos los docentes acceso a gestión de cursos, logs de auditoría y carga masiva.
3. **Configuración de producción auto-saboteada ("Safety Net") y secretos débiles (`config/settings.py:214-267`, `.env:1,3,5`):**
   - `SECRET_KEY` en `.env:1` usa prefijo `django-insecure-` (37 chars), `DEBUG=True` en `.env:3` (reportado por `manage.py check --deploy`: `W004, W008, W009, W012, W016, W018, W019`).
   - En `config/settings.py:264-267`, si `'localhost'` o `'127.0.0.1'` figuran en `ALLOWED_HOSTS` (vienen por defecto en línea 31 y en `.env:5`), Django desactiva `SECURE_SSL_REDIRECT`, `SESSION_COOKIE_SECURE` y `CSRF_COOKIE_SECURE` incluso cuando `DEBUG=False`.
4. **Exposición de hashes de contraseñas, PII y credenciales hardcodeadas:**
   - `todos_los_usuarios.csv` (en raíz, no ignorado por `.gitignore`) expone hashes `pbkdf2_sha256`, RUTs y correos reales (`estudiante1` aparece listado como Super Admin).
   - `scripts/ruts_list.txt` y `scripts/ruts_output.txt` exponen RUTs y nombres reales.
   - Contraseñas por defecto hardcodeadas en `apps/core/management/commands/populate_data.py`, `scripts/maintenance/create_admin.py`, `reset_users.py`, `fix_password.py` y fallback en `docker/entrypoint.sh:74`.
   - `apps/usuarios/admin.py:186-187`: importación masiva fija contraseñas triviales con `rut_limpio[:6]`.
   - `.gitignore:1` únicamente ignora `db.sqlite3`, dejando expuestos `.env`, CSVs y logs a commits accidentales.
5. **Bypass de Rate Limiting en login (`apps/usuarios/views.py:33-40, 126-177`):**
   - `get_client_ip` confía ciegamente en el primer elemento de `HTTP_X_FORWARDED_FOR` sin lista de proxies confiables; spoofeando esta cabecera por petición se evade el bloqueo de 5 intentos / 15 min (almacenado además en `LocMemCache` por worker).
6. **Fallas de Control de Acceso / Autorización Horizontal y Vertical (IDOR):**
   - `documentos/views.py:110-121`: en `documentos_list`, usuarios autenticados sin `PerfilUsuario` evaden el filtro de visibilidad y ven documentos `'privado'`, `'solo_profesores'` y `'solo_administrativos'`.
   - `documentos/views.py:338-369` (`comunicado_padres`): `Q(cursos_objetivo__isnull=True)` unido por `OR` (`|`) a `dirigido_a` filtra comunicados destinados a otro perfil.
   - `academico/views.py:265-328` (`tomar_asistencia`), `academico/profesor_views.py:568-600` (`subir_recurso`) y `tareas/views.py:78-105` (`crear_tarea`): no validan que el `curso_id` / `asignatura_id` corresponda a un curso asignado al profesor (`subir_recurso` ni siquiera verifica el rol docente).
   - `comunicacion/views.py:81-85` (`noticias_privadas`): solo exige `@login_required`, permitiendo que estudiantes vean comunicados internos de profesores/administrativos o borradores no públicos.
   - `core/views.py:29-58` y rutas en `api` / `calendario` dependen de estados débiles o están desalineados con permisos de rol.
7. **Eliminaciones y mutaciones de estado vía `GET` (vulnerabilidad CSRF / prefetching accidental):**
   - `usuarios/views.py:268-270, 721-760` (`logout_usuario`, `eliminar_usuario`; link GET en `gestion_usuarios.html:372`).
   - `academico/profesor_views.py:603-608` (`eliminar_recurso`).
   - `documentos/views.py:43-55, 78-94` (`eliminar_documento`, `eliminar_categoria`).
   - `core/urls.py:16-17` y `core/views.py:104-121` (`marcar_notificacion_leida`, `marcar_todas_leidas`, llamados vía `GET` desde `templates/base.html:531,546`).
   - `templates/includes/modal_confirmacion.html:66` (`boton.href = url`) e `includes/navbar.html:19`.
8. **Vectores XSS y CSP inerte:**
   - `templates/base.html:494-510`: inserta `n.titulo`, `n.mensaje` y `n.url` usando `innerHTML` sin sanitización HTML ni validación de esquema `javascript:` en `n.url`.
   - `templates/includes/modal_confirmacion.html:52`: asigna `innerHTML = mensaje`.
   - `apps/usuarios/templates/usuarios/gestion_usuarios.html:139,158`: interpola `{{ perfil.user.get_full_name }}` dentro de atributos `onclick="..."` sin `|escapejs`.
   - `templates/admin/includes/fieldset.html:45`: uso de `|safe` en ayuda de campo admin.
   - `config/settings.py:229-233`: declara políticas `CSP_*` incluyendo `'unsafe-inline'`, pero ni siquiera tiene instalado ni habilitado el middleware CSP.
9. **Subida de archivos sin validación y exposición directa de `media/`:**
   - `tareas/views.py:90-105, 234-255` y `academico/profesor_views.py:568-600` guardan cualquier extensión/tamaño/MIME (permitiendo subir `.html`, `.svg`, `.exe`, scripts JS o archivos gigantes).
   - `docker/nginx.conf:80-84` sirve `/media/` directamente al público sin validación de sesión ni autorización, exponiendo adjuntos privados de mensajería, entregas de tareas y documentos internos a cualquiera que conozca o enumere la ruta.
10. **API REST desprotegida en diseño (si se reactiva sin corregir):**
    - No posee `THROTTLE_CLASSES` en `/api/auth/login/` ni `/api/colegio/discover/`, `token_blacklist` no está en `INSTALLED_APPS`, `UserSerializer` (`api/serializers.py:37`) expone `id` entero autoincremental, y `usuarios/views.py:106-107` filtra `str(e)` de excepciones internas en mensajes de error.

---

## 5. Cuellos de Botella para Escalar a Miles de Alumnos

Con una matrícula de 2.000–5.000 alumnos concurrentes (inicios de sesión simultáneos en la mañana, cierre de notas o publicación de comunicados), el sistema colapsaría por los siguientes puntos:

1. **Base de datos SQLite en producción efectiva (`config/settings.py:133-138`):**
   - Al ignorar `DATABASE_URL`, todo tráfico concurrente de escritura (asistencia, mensajería, notificaciones, calificaciones, `RegistroActividad`) bloquea la BD completa con `database is locked` en SQLite.
2. **Concurrencia HTTP limitada (`docker/entrypoint.sh:100-111`):**
   - Gunicorn corre con 4 workers `sync` y timeout de 30s sin async/ASGI ni caché de estáticos/sesiones en Redis; 4 peticiones lentas (carga Excel, SAT o PDF) bloquean toda la aplicación.
3. **N+1 severos en vistas críticas y dashboards:**
   - `administrativo/services.py:38-93` (`LiceoOSService.detectar_riesgo_academico`): ejecutado síncronamente en el dashboard administrativo; para 3.000 alumnos dispara **~9.001 queries SQL** por cada carga de página (`1` inscripciones + `3` por alumno).
   - `academico/views.py:226-230, 647-674`: N+1 en dashboard del profesor y en `detalle_estudiante` (queries por curso/inscripción dentro de bucles).
   - `api/views.py:442-472` (`ApoderadoPupilosView`): 4–5 queries por cada pupilo en bucle.
   - `calendario/views.py:107,136-137`: accede a `tarea.asignatura.nombre` y `tarea.curso` en bucle sin `select_related`.
   - `academico/templates/academico/profesor_enviar_correos.html:53,68`: consulta `estudiante.cursos_inscrito.first` por fila en plantilla.
4. **Sobrecarga en cada request HTML vía `context_processors.py:10-57`:**
   - Ejecuta 1 query singleton `ConfiguracionAcademica.get_actual()` + 1 `COUNT(*)` a `mensajeria.Mensaje` en cada renderizado HTML de cualquier vista, sin caché.
5. **Recálculo síncrono en cascada por cada calificación (`apps/academico/signals.py:7-35`):**
   - Cargar 40 notas de un curso dispara 40 veces el signal `post_save` de `Calificacion`, generando ~160+ queries extra (`Avg` + `InscripcionCurso.save()` + `PerfilUsuario.save()`), y en cargas masivas multiplica el bloqueo de filas.
6. **Endpoints sin paginación y lectura de disco en loop:**
   - `api/views.py`: `AlumnoNotasView`, `AlumnoAsistenciaView`, `AlumnoAnotacionesView`, `AlumnoTareasView`, `AlumnoEntregasView` devuelven todos los registros sin paginar.
   - `documentos/views.py:396-503` (`material_estudio`): carga todos los recursos y documentos en listas Python sin paginar y consulta `archivo.size` al sistema de archivos por cada ítem.
   - `mensajeria` y `notificaciones` con alto volumen carecen de archivado o paginación uniforme en API.
7. **Cargas masivas, correos masivos y PDFs 100% síncronos:**
   - `academico/profesor_views.py:287-383` (`enviar_correos`), `administrativo/views.py:240-437` (`carga_masiva_*`) y `academico/views.py:683-778` (`importar_estudiantes`) procesan cientos/miles de filas o correos en la petición HTTP sin `bulk_create`, sin `transaction.atomic()`, sin Celery/RQ y superando fácilmente el timeout de 30s de Gunicorn.
8. **Polling agresivo desde el frontend:**
   - `templates/base.html:549` hace polling a `/api/notificaciones/` cada 60s para **todos** los usuarios logueados (2.000 usuarios conectados = ~33 req/s constantes solo de notificaciones).
   - `mensajeria/templates/mensajeria/conversacion_detail.html:424-444` descarga la página HTML completa de la conversación cada 30s mientras esté abierta.
9. **Ausencia de caché compartida (`CACHES`) y de índices compuestos:**
   - `LocMemCache` no comparte contadores de login entre los 4 workers de Gunicorn y no cachea noticias, horarios ni KPIs.
   - Tablas de alto crecimiento (`Calificacion`, `Asistencia`, `RegistroActividad`, `Notificacion`) carecen de índices compuestos sobre las columnas de filtro más frecuentes (`(estudiante, fecha_evaluacion)`, `(curso, fecha)`, `(usuario, leida, created_at)`).
10. **Almacenamiento local de `media/` en un único volumen/disco (`docker-compose.prod.yml`):**
    - Sin Object Storage (S3/GCS/MinIO), impide escalar horizontalmente a múltiples nodos web y acopla backups e I/O de archivos al contenedor Nginx/app.

---

## 6. Estado Actual de Tests y Ejecución

### 6.1 Diagnósticos Ejecutados (Solo Lectura)
- **`python manage.py check`:** `System check identified no issues (0 silenced).` *(No detecta templates rotos, imports diferidos en vistas ni desajuste de `api` fuera de `INSTALLED_APPS`).*
- **`python manage.py check --deploy`:** `System check identified 7 issues (0 silenced)`:
  - `security.W004` (`SECURE_HSTS_SECONDS`), `security.W008` (`SECURE_SSL_REDIRECT`), `security.W009` (`SECRET_KEY` débil `django-insecure-`), `security.W012` (`SESSION_COOKIE_SECURE`), `security.W016` (`CSRF_COOKIE_SECURE`), `security.W018` (`DEBUG = True`), `security.W019` (`X_FRAME_OPTIONS != 'DENY'`).
- **Compilación y carga real de templates (`django.template.Template` / `loader.get_template` sobre 100 archivos `.html` en `apps/` y `templates/`):** **2 errores sintácticos fatales** verificados:
  - `apps/academico/templates/academico/registrar_notas_curso.html` (`TemplateSyntaxError` en línea 43).
  - `apps/usuarios/templates/usuarios/apoderado/resumen_pupilo.html` (`TemplateSyntaxError` por `>=` dentro de `{{ ... }}` en líneas 60 y 63).
- **Auditoría de URLs en templates (`scripts/maintenance/check_url_names.py`):** De 274 nombres URL registrados y 190 referencias `{% url %}` en templates de `apps/`, falla `apps/usuarios/templates/usuarios/panel.html:102` (`'calendario:calendario_usuario'` inexistente).
- **Nota sobre ejecución de test runner:** No se ejecutó `manage.py test` ni scripts de mutación para respetar la restricción estricta de solo lectura sobre la base de datos y el estado del proyecto; al intentar `pytest --collect-only -q`, la recolección quedó colgada escaneando el árbol/scripts sin configuración pytest dedicada (requiere exclusión explícita de `scripts/`).

### 6.2 Inventario Real de Pruebas por App (54 métodos `def test_` en total)
| App | Archivos de Test | Tests Reales (`def test_`) | Estado y Cobertura |
|---|---|---|---|
| `mensajeria` | `apps/mensajeria/tests.py` (589 líneas) | **26** (`MensajeriaModelTests`, `ViewTests`, `FormTests`, `IntegrationTests`) | La única suite robusta; incluye flujo de conversación y adjuntos. |
| `academico` | `apps/academico/tests/` (`test_validaciones.py`, `test_verification_suites.py`, `test_views.py`) | **16** | Validaciones de nota/RUT/rate-limit, rutas básicas y descarga PDF/asistencia. No cubre profesor_views, anotaciones, recursos ni importación. |
| `comunicacion` | `apps/comunicacion/tests.py` (83 líneas) | **5** (`ComunicacionTests`) | Lista, detalle público/privado y permisos de estadísticas. |
| `usuarios` | `apps/usuarios/tests/test_import.py`, `test_login.py` + `apps/usuarios/tests.py` (vacío) | **5** | Login básico y 1 test de importación. Colisión entre `tests.py` y paquete `tests/`. |
| `core` | `apps/core/tests.py` (16 líneas) | **2** (`CoreViewsTest`) | Solo status code de `home` y `login`. |
| `administrativo` | `apps/administrativo/tests.py` (3 líneas) | **0** | **Sin cobertura** (ni dashboards, SAT, carga masiva Excel, ni logs). |
| `api` | `apps/api/tests.py` (3 líneas) | **0** | **Sin cobertura** en ningún endpoint REST ni JWT. |
| `calendario` | `apps/calendario/tests.py` (3 líneas) | **0** | **Sin cobertura**. |
| `documentos` | `apps/documentos/tests.py` (3 líneas) | **0** | **Sin cobertura** (`DocumentoForm` rompe con `KeyError` y no hay tests que lo detecten). |
| `talleres` | `apps/talleres/tests.py` (3 líneas) | **0** | App vacía sin funcionalidad. |
| `tareas` | `apps/tareas/tests.py` (3 líneas) | **0** | **Sin cobertura** (3 templates faltantes pasan inadvertidos). |

### 6.3 Flujos Críticos Sin Ninguna Red de Seguridad
1. **Registro público y control de acceso por rol (`usuarios/registrar_usuario` y permisos de `apoderado`/`directivo`/`administrativo`/`profesor`).**
2. **Módulo completo de `tareas`** (creación, listado, entrega, calificación y control de entregas tardías).
3. **Módulo completo de `documentos`** (subida, visibilidad por rol/sin perfil y descarga).
4. **Módulo completo de `administrativo`** (carga masiva Excel de estudiantes y profesores, cálculo SAT, edición/eliminación de cursos y filtros de historial/monitor).
5. **Módulo de `api`** (login/refresh JWT, endpoints de alumno/apoderado/notificaciones y `colegio/discover/`).
6. **Flujos de docente en `academico`** (`profesor_views.py`, `gestion_asignaturas`, `importar_estudiantes`, generación de `informe_notas` y `certificado_regular`, anotaciones) y `calendario` (JSON con tareas y creación de eventos).
