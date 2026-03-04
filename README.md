
# AOA Dashboard (Streamlit)

Dashboard multipágina en **Streamlit** conectado a **SQL Server (AOAMS03)** con capas profesionales: `app/`, `services/`, `repositories/`, `config/`.

## Requisitos
- Python 3.11+ (recomendado)
- ODBC Driver 18 (o 17) para SQL Server

## Arranque rápido
```bash
# 1) Clonar y entrar
# git clone <tu-repo>.git
cd aoa_dashboard

# 2) Crear y activar entorno
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1

# 3) Instalar dependencias
pip install -r requirements.txt

# 4) Configurar variables (copiar .env.example → .env y editar)
#    Coloca tu servidor/credenciales/cifrado

# 5) Ejecutar
python -m streamlit run app/main.py
```

## Estructura
```
aoa_dashboard/
├─ app/
│  ├─ main.py
│  └─ pages/
│     ├─ 1_Produccion.py
│     ├─ 2_Scrap.py
│     └─ 3_Minimos.py
├─ services/
├─ repositories/
├─ config/
├─ utils/
├─ tests/
├─ .streamlit/config.toml
├─ .env.example
├─ requirements.txt
└─ README.md
```

## Notas
- Variables de entorno leídas con **pydantic-settings** desde `.env`.
- Conexión a SQL via **pyodbc** y helpers cacheados.
- Sustituye el SQL de *Scrap* por tu fuente/columnas reales.
- Estilos de Streamlit en `.streamlit/config.toml`.
