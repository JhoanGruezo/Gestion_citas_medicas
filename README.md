# Sistema de Gestión de Citas Médicas

Proyecto universitario — Materia: Electiva Específica  
Universidad Cooperativa de Colombia

## Tecnologías

| Componente | Tecnología | Versión |
|---|---|---|
| Base de Datos | Oracle XE | 18c / 21c |
| Backend | Python / Django | 4.2 LTS |
| Frontend | HTML / Bootstrap | 5.3 |
| ORM | Django ORM | 4.2 |
| Conector Oracle | cx_Oracle / oracledb | 8.3 / 1.4 |

## Arquitectura

```
BROWSER ──► Django (MVT) ──► Oracle XE (XEPDB1)

┌─────────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│  TEMPLATES  │  │  VIEWS   │  │  MODELS  │  │  ORACLE  │
│   (HTML)    │◄─│ (Python) │◄─│ (Python) │◄─│  Tables  │
└─────────────┘  └──────────┘  └──────────┘  └──────────┘
```

## Estructura del Proyecto

```
gestion_citas/
├── sql/                          ← Scripts SQL Oracle XE
│   ├── 01_crear_tablespace_usuarios.sql
│   ├── 02_crear_tablas.sql
│   ├── 03_asignar_privilegios.sql
│   ├── 04_datos_iniciales.sql
│   └── 05_triggers_auditoria.sql
│
├── csv/                          ← Datos semilla
│   ├── departamentos.csv
│   ├── municipios.csv
│   ├── sedes.csv
│   └── consultorios.csv
│
└── django_app/                   ← Aplicación Django
    ├── requirements.txt
    ├── manage.py
    ├── gestion_citas/            ← Configuración del proyecto
    │   ├── settings.py
    │   └── urls.py
    ├── citas/                    ← App de gestión de citas
    └── usuarios/                 ← App de autenticación por rol
```

## Modelo de Datos (Oracle XEPDB1)

Tablas principales en el esquema `APP_CITAS`:

- `DEPARTAMENTOS` — Maestro de departamentos (Colombia)
- `MUNICIPIOS` — Municipios por departamento
- `SEDES` — Instalaciones de la institución médica
- `CONSULTORIOS` — Consultorios por sede
- `ESPECIALIDADES` — Especialidades médicas
- `PERSONAS` — Base para médicos y pacientes
- `MEDICOS` — Registro de médicos
- `PACIENTES` — Registro de pacientes
- `CITAS_MEDICAS` — Gestión de citas
- `AUDITORIA_ACCIONES` — Log de auditoría por rol

## Roles del Sistema

| Rol | Descripción |
|---|---|
| `rol_medico` | Consulta y actualiza citas/pacientes |
| `rol_paciente` | Solo consulta su información |
| `rol_administrativo` | Gestión completa |
| `rol_auxiliar_medico` | Consulta y registro limitado |

## Instalación

### Prerrequisitos
- Oracle XE 18c o 21c instalado
- Python 3.10+
- Oracle Instant Client

### Base de Datos
```sql
-- Conectar como SYSDBA a XEPDB1
sqlplus sys/password@localhost:1521/XEPDB1 as sysdba

-- Ejecutar scripts en orden
@sql/01_crear_tablespace_usuarios.sql
@sql/02_crear_tablas.sql
@sql/03_asignar_privilegios.sql
@sql/04_datos_iniciales.sql
@sql/05_triggers_auditoria.sql
```

### Aplicación Django
```bash
cd django_app
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Ramas del Repositorio

| Rama | Descripción |
|---|---|
| `main` | Código estable de producción |
| `develop` | Integración de desarrollo |
| `develop_jlcastrog_sprint1` | Sprint 1 — Docente |

## Integrantes del Equipo

- **Jhoan Gruezo Gutiérrez** — Estudiante  
- **Lina Marcela** — Estudiante  
- **José Lizardo Castro G.** — Docente (jlcastrog@campusucc.edu.co)
